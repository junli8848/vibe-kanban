# Remote Robot Diagnostic Framework Proposal

## Executive Summary

This proposal outlines a lightweight framework for remote robot diagnosis using Claude Code and Gemini CLI agents. The framework is derived from the vibe-kanban codebase, stripping away complex web interfaces and task management while preserving the core agent communication and execution capabilities.

## Problem Statement

Remote robots deployed in production environments require diagnostic capabilities when issues arise. Currently, accessing robots for troubleshooting requires:
- Physical access or complex remote desktop solutions
- Manual command execution and log analysis
- Expertise in multiple subsystems and debugging tools

**Proposed Solution**: A lightweight framework that enables remote AI agent interaction for automated diagnosis, leveraging Claude Code and Gemini CLI's diagnostic capabilities through a simple API.

## Architecture Overview

### Core Components (Leveraged from vibe-kanban)

#### 1. Executor System (`crates/executors/`)
**Reuse**: Complete executor trait and Claude/Gemini implementations
- `ExecutorTrait` interface for agent abstraction
- `Claude` executor with NPX command integration
- `Gemini` executor for Google's CLI tools
- Real-time streaming with JSON patch updates
- Environment variable and authentication handling

#### 2. Real-time Communication (Server-Sent Events)
**Reuse**: Exact SSE pattern from vibe-kanban
- **Backend**: `crates/server/src/routes/events.rs` - Axum SSE implementation
- **Frontend Pattern**: `useJsonPatchStream` hook for JSON patch streaming
- **Stream Processing**: `PlainTextLogProcessor` for real-time log processing
- **Data Format**: JSON patches with `rfc6902` for incremental updates

#### 3. Configuration Management (`crates/utils/`)
**Reuse**: Environment handling and shell execution
- Environment variable loading patterns
- Shell command execution utilities
- Cross-platform compatibility layer

### Components to Remove/Simplify

#### 1. Web Infrastructure
**Simplify**: Keep Axum HTTP server and SSE streaming, remove React frontend
**Result**: HTTP REST API + SSE for real-time streaming (proven pattern)

#### 2. Task Management System
**Remove**: Complex task orchestration, GitHub integration, persistence
**Replace**: Single-shot diagnostic sessions with optional result persistence

#### 3. Database Layer
**Remove**: SQLite migrations, complex state management
**Replace**: In-memory session state with optional JSON export

## Proposed Minimal Framework

### 1. Core Library Structure

```
robot-diagnostic-framework/
├── src/
│   ├── lib.rs                    # Main library interface
│   ├── executors/                # Agent executors (from vibe-kanban)
│   │   ├── claude.rs
│   │   ├── gemini.rs
│   │   └── trait.rs
│   ├── communication/            # Real-time streaming (simplified)
│   │   ├── processor.rs
│   │   └── types.rs
│   ├── config/                   # Configuration management
│   │   ├── agent_config.rs
│   │   └── environment.rs
│   └── api/                      # Simple API interface
│       ├── http.rs               # Optional HTTP server
│       └── direct.rs             # Direct library interface
├── examples/
│   ├── simple_diagnosis.rs       # Basic usage example
│   └── http_server.rs            # HTTP API example
└── README.md
```

### 2. API Design

#### Direct Library Interface
```rust
use robot_diagnostic_framework::{DiagnosticSession, AgentType, DiagnosticRequest};

// Create diagnostic session
let session = DiagnosticSession::new(AgentType::Claude)
    .with_environment_from_system()
    .build()?;

// Send diagnostic request
let request = DiagnosticRequest::new("Check system status")
    .with_context("Robot ID: robot-001, Last error: motor timeout");

// Stream results in real-time
let mut results = session.execute(request).await?;
while let Some(update) = results.next().await {
    match update {
        DiagnosticUpdate::Progress(msg) => println!("Progress: {}", msg),
        DiagnosticUpdate::Result(result) => println!("Result: {}", result),
        DiagnosticUpdate::Error(err) => eprintln!("Error: {}", err),
    }
}
```

#### HTTP API Interface (Using vibe-kanban's proven SSE pattern)
```http
POST /api/v1/diagnose
{
  "agent": "claude",
  "prompt": "Check system status", 
  "context": "Robot ID: robot-001, Last error: motor timeout"
}

Response: JSON with session ID
{
  "session_id": "diag_123",
  "stream_endpoint": "/api/v1/sessions/diag_123/stream"
}

GET /api/v1/sessions/diag_123/stream
Response: Server-Sent Events (exactly like vibe-kanban)
data: [{"op": "add", "path": "/entries/0", "value": {"content": "Analyzing system logs...", "type": "progress"}}]
data: [{"op": "add", "path": "/entries/1", "value": {"content": "Motor driver temperature critical", "type": "result"}}]
data: [{"op": "add", "path": "/status", "value": "complete"}]
```

### 3. Configuration System

#### Agent Configuration (`agent_config.yaml`)
```yaml
agents:
  claude:
    executor_type: "claude_code"
    npx_package: "@anthropic-ai/claude-code@latest"
    environment:
      CLAUDE_CODE_USE_VERTEX: "1"
      ANTHROPIC_VERTEX_PROJECT_ID: "project-id"
      GOOGLE_APPLICATION_CREDENTIALS: "/path/to/credentials.json"
  
  gemini:
    executor_type: "gemini_cli"
    binary_path: "gemini"
    environment:
      GOOGLE_APPLICATION_CREDENTIALS: "/path/to/credentials.json"

communication:
  message_size_threshold: 8192
  time_gap_ms: 1000
  stream_updates: true

security:
  allowed_commands: ["diagnostic", "status", "logs"]
  timeout_seconds: 300
```

### 4. Integration Patterns (Using vibe-kanban's communication model)

#### Robot System Integration
```rust
// Direct library usage (no NATS needed)
use robot_diagnostic_framework::DiagnosticSession;

async fn handle_diagnostic_request(request: DiagnosticRequest) -> Result<()> {
    let session = DiagnosticSession::new(AgentType::Claude)
        .with_robot_context(&get_robot_status())
        .build()?;
    
    // Stream directly via HTTP/SSE like vibe-kanban
    let stream = session.create_sse_stream(request).await?;
    Ok(stream) // Returns SSE stream for HTTP response
}
```

#### Remote Access Pattern (Replicating vibe-kanban frontend pattern)
```javascript
// JavaScript/TypeScript client (like vibe-kanban frontend)
class DiagnosticClient {
  async startDiagnosis(robotEndpoint, prompt) {
    // Start diagnostic session
    const response = await fetch(`${robotEndpoint}/api/v1/diagnose`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ agent: 'claude', prompt })
    });
    
    const { session_id, stream_endpoint } = await response.json();
    
    // Connect to SSE stream (exactly like vibe-kanban)
    const eventSource = new EventSource(`${robotEndpoint}${stream_endpoint}`);
    const diagnosticData = {};
    
    eventSource.onmessage = (event) => {
      const patches = JSON.parse(event.data);
      applyPatch(diagnosticData, patches); // rfc6902 patches like vibe-kanban
      this.onUpdate(diagnosticData);
    };
    
    return { session_id, eventSource };
  }
}
```

## Implementation Phases

### Phase 1: Core Library (2-3 days)
- Extract executor system from vibe-kanban
- Implement simplified configuration management
- Create basic direct library interface
- Add real-time streaming support

**Deliverables**:
- Rust library crate with basic diagnostic capabilities
- Configuration system for agent authentication
- Direct API for programmatic access
- Unit tests for core functionality

### Phase 2: HTTP API Layer (1-2 days)
- Implement lightweight HTTP server
- Add Server-Sent Events for real-time streaming
- Create API documentation and examples
- Add basic authentication and security

**Deliverables**:
- HTTP API server for remote access
- REST endpoints for diagnostic operations
- Real-time streaming via SSE
- API documentation and usage examples

### Phase 3: Robot Integration (2-3 days)
- Create IntBot SDK integration patterns
- Implement NATS messaging support
- Add robot context injection
- Develop deployment packaging

**Deliverables**:
- IntBot robot integration examples
- NATS messaging integration
- Deployment scripts and documentation
- Robot-specific configuration templates

### Phase 4: Advanced Features (3-4 days)
- Add session persistence and history
- Implement diagnostic result analysis
- Create monitoring and alerting hooks
- Add multi-robot coordination support

**Deliverables**:
- Session management and history
- Result analysis and pattern detection
- Monitoring integration hooks
- Multi-robot diagnostic coordination

## Key Reusable Components from vibe-kanban

### 1. Executor Infrastructure
- **File**: `crates/executors/src/executors/claude.rs:42-117`
- **Reuse**: Complete `Claude` struct with NPX command generation and environment handling
- **Value**: Proven Claude Code integration with authentication

### 2. Real-time Processing
- **File**: `crates/executors/src/logs/plain_text_processor.rs:178-360`
- **Reuse**: `PlainTextLogProcessor` with streaming JSON patches
- **Value**: Real-time log processing with configurable clustering

### 3. Environment Management
- **File**: `crates/utils/src/shell.rs:7-23`
- **Reuse**: Shell command execution with environment inheritance
- **Value**: Cross-platform command execution patterns

### 4. Configuration Patterns
- **File**: Service configuration from systemd analysis
- **Reuse**: Environment variable loading and agent authentication
- **Value**: Production-ready authentication and configuration management

## Usage Examples

### Basic Diagnostic Session (Direct Library)
```rust
// Check robot system health
let session = DiagnosticSession::new(AgentType::Claude).build()?;
let result = session.diagnose("Check system logs for errors in the last hour").await?;
println!("Diagnostic result: {}", result);
```

### Remote Robot Health Check (HTTP + SSE like vibe-kanban)
```bash
# Start diagnostic session
curl -X POST http://robot-001:8080/api/v1/diagnose \
  -H "Content-Type: application/json" \
  -d '{
    "agent": "claude",
    "prompt": "Analyze robot motion logs and identify any anomalies"
  }'

# Response: {"session_id": "diag_123", "stream_endpoint": "/api/v1/sessions/diag_123/stream"}

# Connect to SSE stream (same as vibe-kanban pattern)
curl -N http://robot-001:8080/api/v1/sessions/diag_123/stream
```

### Integration with Robot System (HTTP Server)
```rust
// Axum HTTP server like vibe-kanban
async fn start_diagnostic(
    Json(request): Json<DiagnosticRequest>
) -> Result<Json<SessionResponse>, StatusCode> {
    let session_id = generate_session_id();
    let session = DiagnosticSession::new(AgentType::Claude)
        .with_robot_id(&get_robot_id())
        .with_system_context(&collect_system_info())
        .build()?;
    
    // Store session for SSE streaming
    SESSIONS.insert(session_id.clone(), session).await;
    
    Ok(Json(SessionResponse {
        session_id: session_id.clone(),
        stream_endpoint: format!("/api/v1/sessions/{}/stream", session_id)
    }))
}

// SSE endpoint (exactly like vibe-kanban's events.rs)
async fn stream_diagnostic(
    Path(session_id): Path<String>
) -> Result<Sse<impl Stream<Item = Result<Event, BoxError>>>, StatusCode> {
    let session = SESSIONS.get(&session_id).ok_or(StatusCode::NOT_FOUND)?;
    let stream = session.create_json_patch_stream().await;
    Ok(Sse::new(stream.map_err(|e| -> BoxError { e.into() })).keep_alive(KeepAlive::default()))
}
```

## Benefits and Value Proposition

### 1. Rapid Deployment
- **Simplified**: No complex web infrastructure or database setup
- **Lightweight**: Minimal resource footprint suitable for embedded robot systems
- **Portable**: Single binary deployment with minimal dependencies

### 2. Proven Technology Stack
- **Battle-tested**: Based on working vibe-kanban executor system
- **Real-time**: Streaming updates for immediate feedback
- **Cross-platform**: Works on Linux, macOS, and Windows robot platforms

### 3. Flexible Integration
- **Multiple Interfaces**: Direct library, HTTP API, or messaging integration
- **Agent Agnostic**: Support for both Claude Code and Gemini CLI
- **Extensible**: Easy to add new agent types or diagnostic capabilities

### 4. Production Ready
- **Authentication**: Proven environment variable and credential management
- **Error Handling**: Robust error handling from vibe-kanban codebase
- **Logging**: Structured logging and diagnostic output

## Security Considerations

### 1. Agent Access Control
- Restrict allowed commands and operations
- Implement timeout limits for diagnostic sessions
- Validate and sanitize all input prompts

### 2. Network Security
- Optional HTTPS/TLS for HTTP API
- Authentication tokens for remote access
- Network isolation for robot communications

### 3. Resource Management
- Memory and CPU limits for agent execution
- Concurrent session limits
- Automatic cleanup of stale sessions

## Comparison with vibe-kanban

| Component | vibe-kanban | Diagnostic Framework |
|-----------|-------------|---------------------|
| **Frontend** | React/TypeScript SPA | None (HTTP API only) |
| **Backend** | Axum web server | ✅ Same Axum + SSE pattern |
| **Database** | SQLite with migrations | In-memory (optional persistence) |
| **Task Management** | Complex orchestration | Single-shot diagnostics |
| **GitHub Integration** | Full repository management | None |
| **Executor System** | ✅ Full system | ✅ Reused completely |
| **Real-time Streaming** | ✅ SSE with JSON patches | ✅ Exact same SSE pattern |
| **Configuration** | ✅ File-based | ✅ Simplified |
| **Agent Support** | ✅ Claude/Gemini | ✅ Claude/Gemini |
| **Authentication** | ✅ Environment variables | ✅ Same pattern |

## Next Steps

1. **Proof of Concept** (1 week): Extract core executors and create minimal working example
2. **Integration Testing** (1 week): Test with IntBot robot systems
3. **Production Deployment** (1 week): Package and deploy to development robots
4. **Documentation** (ongoing): Create comprehensive usage and integration guides

## Conclusion

This framework leverages the proven agent communication infrastructure from vibe-kanban while providing a focused, lightweight solution for remote robot diagnosis. By removing unnecessary complexity and focusing on core diagnostic capabilities, we can deploy a robust solution quickly while maintaining the reliability and real-time performance of the original system.

The modular design allows for incremental adoption, starting with basic diagnostic capabilities and expanding to more sophisticated multi-robot coordination as needs evolve.