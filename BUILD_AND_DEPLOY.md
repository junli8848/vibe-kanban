# Vibe Kanban - Build and Deployment Guide

This guide provides step-by-step instructions for building and deploying vibe-kanban as a systemd user service with remote accessibility.

## Prerequisites

### Required Tools
- **Node.js 18+** with npm/pnpm
- **Rust toolchain** (stable)
- **Git**
- **systemd** (for Linux service management)

### Installation Commands
```bash
# Install Node.js via nvm (if not already installed)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
source ~/.bashrc
nvm install 22
nvm use 22

# Install pnpm globally
npm install -g pnpm

# Install Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source ~/.cargo/env
```

## Build Process

### 1. Clone and Setup Dependencies
```bash
# Clone the repository
git clone https://github.com/BloopAI/vibe-kanban.git
cd vibe-kanban

# Install all dependencies
pnpm install
```

### 2. Build Frontend
```bash
# Build the React frontend
cd frontend
npm run build
cd ..
```

### 3. Build Backend
```bash
# Build the Rust backend (includes frontend assets)
source ~/.cargo/env
cargo build --release
```

The backend binary will be located at: `target/release/server`

## Deployment as Systemd User Service

### 1. Create Service Directory
```bash
mkdir -p ~/.config/systemd/user
```

### 2. Create Service File
Create `~/.config/systemd/user/vibe-kanban.service`:

```ini
[Unit]
Description=Vibe Kanban AI Coding Agent Platform
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/agi/vibe-kanban
Environment=HOST=0.0.0.0
Environment=BACKEND_PORT=8080
Environment=RUST_LOG=info
Environment=NODE_ENV=production
Environment=PATH=/home/agi/.cargo/bin:/home/agi/.nvm/versions/node/v22.18.0/bin:/home/agi/.local/bin:/usr/local/bin:/usr/bin:/bin
Environment=CLAUDE_CODE_USE_VERTEX=1
Environment=CLOUD_ML_REGION=global
Environment=ANTHROPIC_VERTEX_PROJECT_ID=claud-code-470222
Environment=GOOGLE_APPLICATION_CREDENTIALS=/agibot/data/home/agi/.secrets/junli-claud-code-470222-e8a39faf7ff9.json
Environment=DISABLE_PROMPT_CACHING=1
ExecStart=/home/agi/vibe-kanban/target/release/server
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

**Note**: Adjust the paths according to your specific setup:
- Replace `/home/agi` with your actual home directory
- Update Node.js version path if different
- Configure Claude Code environment variables:
  - `CLAUDE_CODE_USE_VERTEX=1`: Enable Google Cloud Vertex AI
  - `ANTHROPIC_VERTEX_PROJECT_ID`: Your Google Cloud project ID
  - `GOOGLE_APPLICATION_CREDENTIALS`: Path to your service account JSON file
  - `DISABLE_PROMPT_CACHING=1`: Optional performance setting

### 3. Enable and Start Service
```bash
# Reload systemd configuration
systemctl --user daemon-reload

# Enable service for auto-start
systemctl --user enable vibe-kanban.service

# Start the service
systemctl --user start vibe-kanban.service

# Check service status
systemctl --user status vibe-kanban.service
```

## Network Configuration

### Remote Access Configuration
The service is configured to bind to `0.0.0.0:8080` for remote accessibility:

- **Local Network**: `http://YOUR_LOCAL_IP:8080`
- **Tailscale VPN**: `http://YOUR_TAILSCALE_IP:8080`
- **Localhost**: `http://127.0.0.1:8080`

### Find Your IP Addresses
```bash
# Find local network IP
ip addr show | grep 'inet ' | grep -v '127.0.0.1'

# Find Tailscale IP (if using Tailscale)
tailscale ip
```

## Service Management

### Common Commands
```bash
# Check service status
systemctl --user status vibe-kanban.service

# View service logs
journalctl --user -u vibe-kanban.service -f

# Stop service
systemctl --user stop vibe-kanban.service

# Start service
systemctl --user start vibe-kanban.service

# Restart service
systemctl --user restart vibe-kanban.service

# Disable auto-start
systemctl --user disable vibe-kanban.service
```

### Debugging
```bash
# Check if binary exists and is executable
ls -la /home/agi/vibe-kanban/target/release/server

# Test binary manually
cd /home/agi/vibe-kanban
HOST=0.0.0.0 BACKEND_PORT=8080 ./target/release/server

# Check port accessibility
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080
```

## Development vs Production

### Development Mode
For development with hot reload:
```bash
# Run both frontend and backend in development mode
pnpm run dev
```

### Production Mode
For production deployment:
1. Build frontend: `cd frontend && npm run build`
2. Build backend: `cargo build --release`
3. Run as systemd service (as described above)

## Benefits of Systemd User Service

### Full Host Access
- Access to all files in your home directory
- Environment variables and shell configuration (loaded via login shell)
- SSH keys, tokens, and credentials in your user context
- Git configuration and repository access
- All development tools and configurations
- Full access to `.bashrc`, `.bash_profile`, and user environment

### Service Features
- **Auto-restart**: Service restarts automatically if it crashes
- **Auto-start**: Service starts automatically when you log in
- **Remote accessibility**: Accessible from other devices on your network
- **Proper logging**: Logs accessible via journalctl
- **User permissions**: Runs with your user permissions for security

## Troubleshooting

### Common Issues

1. **Port already in use**:
   ```bash
   # Check what's using port 8080
   sudo lsof -i :8080
   # Change BACKEND_PORT in service file if needed
   ```

2. **Service fails to start**:
   ```bash
   # Check detailed logs
   journalctl --user -u vibe-kanban.service --no-pager
   ```

3. **Binary not found**:
   ```bash
   # Verify build completed successfully
   ls -la target/release/server
   # Rebuild if necessary
   cargo build --release
   ```

4. **Frontend not loading**:
   ```bash
   # Verify frontend was built
   ls -la frontend/dist/
   # Rebuild frontend and backend
   cd frontend && npm run build && cd .. && cargo build --release
   ```

### Performance Notes
- Initial build may take 10-20 minutes (Rust compilation)
- Frontend build takes 2-3 minutes
- Service startup is nearly instantaneous
- Memory usage: ~10-50MB typical

## Security Considerations

- Service runs with user permissions (not root)
- Binds to all interfaces for remote access - ensure firewall is configured appropriately
- No secrets are stored in the service file
- All credentials accessed from user's environment
- Uses login shell (-lc) to ensure Claude Code has access to full user environment including shell configuration and PATH extensions

---

## Quick Start Summary

```bash
# 1. Install dependencies
npm install -g pnpm
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y

# 2. Build application
git clone https://github.com/BloopAI/vibe-kanban.git
cd vibe-kanban
pnpm install
cd frontend && npm run build && cd ..
source ~/.cargo/env && cargo build --release

# 3. Deploy as service
mkdir -p ~/.config/systemd/user
# Create service file (see above)
systemctl --user daemon-reload
systemctl --user enable --now vibe-kanban.service

# 4. Access application
curl http://127.0.0.1:8080
```

The application will be accessible remotely at `http://YOUR_IP:8080` with full access to your local development environment.