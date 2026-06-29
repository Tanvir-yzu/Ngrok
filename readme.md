# ngrok Documentation

ngrok creates secure tunnels to localhost, allowing you to expose local services to the internet through NAT and firewalls.

---

## Prerequisites

- A local service running on your machine (HTTP, TCP, or TLS)
- An ngrok account (free at [ngrok.com](https://ngrok.com))
- For persistent tunnels: an authtoken from your ngrok dashboard

---

## Installation

### Windows

#### Option 1: Package Managers

**Using Chocolatey (recommended):**
```powershell
# Open PowerShell as Administrator
Set-ExecutionPolicy Bypass -Scope Process -Force
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
choco install ngrok -y
```

**Using Scoop:**
```powershell
# Install Scoop first if not installed
irm get.scoop.sh | iex
scoop install ngrok
```

**Using Winget (Windows 10/11):**
```powershell
winget install ngrok
```

#### Option 2: Manual Installation

1. Download ngrok from [ngrok.com/download](https://ngrok.com/download)
2. Extract the ZIP file (right-click > Extract All)
3. Move `ngrok.exe` to a permanent location:
   ```powershell
   # Example: Move to Program Files
   Move-Item -Path "C:\Users\YourUser\Downloads\ngrok.exe" -Destination "C:\Program Files\ngrok\ngrok.exe"
   ```
4. Add to PATH (Method 1 - PowerShell):
   ```powershell
   # For current session only
   $env:Path += ";C:\Program Files\ngrok"
   
   # Permanent (System-wide, requires admin):
   [Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\ngrok", [System.EnvironmentVariableTarget]::Machine)
   
   # Permanent (User-level):
   [Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\ngrok", [System.EnvironmentVariableTarget]::User)
   ```
5. Verify installation:
   ```powershell
   ngrok version
   ```

#### Option 3: Portable (No Install)

1. Download and extract ZIP to any folder
2. Navigate to folder in CMD or PowerShell:
   ```cmd
   cd C:\path\to\ngrok
   ngrok http 80
   ```

#### Windows Firewall

When running ngrok for the first time, Windows Firewall may prompt:
- Click **Allow access** for both private and public networks
- Or manually create a rule:
  ```powershell
  New-NetFirewallRule -DisplayName "ngrok" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 4040
  ```

#### Windows-Specific Commands

```powershell
ngrok http 80                    # HTTP tunnel (IIS/Apache)
ngrok http 3000                   # Node.js / Python / Ruby
ngrok http 5000                   # ASP.NET Core / Flask
ngrok tcp 3389                    # Remote Desktop (RDP)
ngrok tcp 3306                    # MySQL / MariaDB
ngrok tcp 5432                    # PostgreSQL
ngrok tcp 27017                   # MongoDB
ngrok tls 443                     # HTTPS with custom TLS
ngrok config add-authtoken <TOKEN>   # Save authtoken
ngrok config check                # Verify configuration
ngrok update                      # Update ngrok
```

#### CMD vs PowerShell

Both work with ngrok. Use **PowerShell** for better scripting support:
```powershell
# PowerShell - Recommended
ngrok http 8080 -host-header="localhost:8080"

# CMD
ngrok http 8080 -host-header="localhost:8080"
```

#### Common Windows Issues

| Issue | Solution |
|-------|----------|
| "ngrok is not recognized" | Add to PATH or use full path to ngrok.exe |
| Firewall blocked | Allow ngrok through Windows Firewall |
| Execution policy error | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` |
| Permission denied | Run PowerShell as Administrator |
| Downloading blocked | Use browser to download, then extract manually |

### macOS

**Using Homebrew:**
```bash
brew install ngrok
```

**Manual:** Same as Windows - download and extract

### Linux

**Using Snap:**
```bash
sudo snap install ngrok
```

**Using apt (Debian/Ubuntu):**
```bash
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update && sudo apt install ngrok
```

**Using yum (RHEL/Fedora):**
```bash
sudo dnf install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.ngrok-agent.com/ngrok.repo
sudo rpm --import https://rpm.ngrok-agent.com/keysigning.key
sudo yum install ngrok
```

**Manual:** Download the Linux binary from ngrok.com and extract:
```bash
tar -xvf ngrok-linux-amd64.tar.gz
sudo mv ngrok /usr/local/bin/
```

---

## Prerequisites (Windows)

- **Windows 10/11** or Windows Server 2016+
- **Local service** running on your machine (HTTP, TCP, or TLS)
- **Admin rights** recommended for PATH configuration
- **An ngrok account** (free at [ngrok.com](https://ngrok.com))
- **Authtoken** from your ngrok Dashboard > Your Authtoken

---

## Quick Setup (Windows)

### Step 1: Install ngrok

Choose one installation method from the [Windows Installation](#windows) section above.

### Step 2: Connect Your Account

Open **PowerShell** or **CMD** and run:

```powershell
ngrok config add-authtoken <YOUR_AUTHTOKEN>
```

Get your authtoken from [dashboard.ngrok.com](https://dashboard.ngrok.com) > Getting Started > Your Authtoken

### Step 3: Start a Tunnel

**In PowerShell or CMD:**

```powershell
# HTTP tunnel (most common for web development)
ngrok http 80

# Custom port (e.g., for Node.js on port 3000)
ngrok http 3000

# TCP tunnel (for databases, SSH, RDP)
ngrok tcp 3389

# TLS tunnel
ngrok tls 443
```

### Step 4: Access Your Tunnel

ngrok displays forward URLs in the terminal:

```
Session Status                online
Account                       your@email.com
Forwarding                    https://xxxx-xx-xx.ngrok-free.app -> http://localhost:80
Forwarding                    http://xxxx-xx-xx.ngrok-free.app -> http://localhost:80
```

- Open the **HTTPS** URL in your browser for secure access
- Access the **web interface** at **http://localhost:4040** to inspect requests

---

## Configuration (Windows)

### Config File Location

- **Windows:** `C:\Users\<YourUser>\.ngrok2\ngrok.yml`
- Or type in PowerShell: `ngrok config edit`

### Basic Configuration Example

```yaml
authtoken: <YOUR_AUTHTOKEN>
region: us
inspect_db_size: 300000
http_proxy: ""
update: true
update_channel: stable
log_level: info
log: ""
```

### Multiple Tunnels

```yaml
authtoken: <YOUR_AUTHTOKEN>

tunnels:
  web:
    addr: 3000
    proto: http
    host_header: localhost:3000
  
  api:
    addr: 8080
    proto: http
    subdomain: my-api
  
  database:
    addr: 5432
    proto: tcp
  
  secure:
    addr: 443
    proto: tls
    tls_crt: /path/to/crt.pem
    tls_key: /path/to/key.pem
```

Start all tunnels:
```bash
ngrok start --all
```

Start specific tunnel:
```bash
ngrok start web
```

---

## Common Use Cases

### Web Development with Live Reload

```bash
ngrok http 3000
```

### Expose SSH

```bash
ngrok tcp 22
```

### Expose Database (PostgreSQL)

```bash
ngrok tcp 5432
```

### Custom Subdomain

```bash
ngrok http -subdomain=my-app 8080
```

### Password-Protected Tunnel

```bash
ngrok http -auth="user:password" 8080
```

### Multiple Ports at Once

```bash
ngrok http 3000 8080 4200
```

---

## Web Interface

ngrok provides a local web interface at **http://localhost:4040** for:

- Request inspection and replay
- Replay any request to your local server
- View HTTP request/response history
- Generate cURL commands

---

## Troubleshooting (Windows)

### Connection Issues

| Problem | Solution |
|---------|----------|
| `Failed to reconnect` | Check internet connection; restart ngrok |
| `Your account is limited` | Free accounts allow 1 tunnel; upgrade or use config |
| `Authtoken invalid` | Run `ngrok config add-authtoken <TOKEN>` again |
| `online` but not accessible | Check Windows Firewall settings |

### Status Offline

```powershell
# Check authtoken is set
ngrok config check

# Update authtoken
ngrok config add-authtoken <YOUR_AUTHTOKEN>

# Open config file for editing
ngrok config edit
```

### Port Already in Use

```powershell
# Find what's using the port (PowerShell)
Get-NetTCPConnection -LocalPort 8080

# Alternative using netstat
netstat -ano | findstr :8080

# Find process name by PID
tasklist /FI "PID eq <PID>"

# Kill the process if needed
taskkill /PID <PID> /F

# Or use a different port
ngrok http 8081
```

### ngrok Not Recognized

```powershell
# Method 1: Add to PATH temporarily (PowerShell)
$env:Path += ";C:\Program Files\ngrok"

# Method 2: Use full path
C:\Program Files\ngrok\ngrok.exe http 80

# Method 3: Permanent PATH (PowerShell as Admin)
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\ngrok", [System.EnvironmentVariableTarget]::Machine)
```

### Windows Defender / Firewall Blocking

```powershell
# Check if ngrok is allowed
Get-WindowsFirewallRule -DisplayName "ngrok" 2>$null

# Allow ngrok through firewall manually
New-NetFirewallRule -DisplayName "ngrok" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 4040

# Or allow all ngrok traffic
New-NetFirewallRule -DisplayName "ngrok" -Direction Inbound -Action Allow -Program "C:\Program Files\ngrok\ngrok.exe"
```

### Execution Policy Error

If you see execution policy errors:
```powershell
# Bypass for current session (PowerShell as Admin)
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# Or run without changing policy
powershell -ExecutionPolicy Bypass -File install-ngrok.ps1
```

### Request Timeout

- Ensure your local server is running
- Check firewall settings
- Verify the port your app is actually listening on

---

## Best Practices

1. **Secure Your Tunnels**
   - Use authentication for public tunnels: `-auth="user:pass"`
   - Prefer HTTPS for sensitive data
   - Never expose databases publicly without protection

2. **Keep Your Authtoken Private**
   - Never commit authtokens to version control
   - Use environment variables in CI/CD:
     ```bash
     export NGROK_AUTHTOKEN=<YOUR_TOKEN>
     ```

3. **Use Named Tunnels for Complex Setups**
   - Define tunnels in config file for reproducibility
   - Easier to manage multiple services

4. **Monitor Usage**
   - Check dashboard.ngrok.com for usage stats
   - Free tier: 40 connections/min, 3 tunnels simultaneously

5. **Update Regularly**
   ```bash
   ngrok update
   ```

---

## Useful Commands (Windows)

Run these in **PowerShell** or **CMD**:

```powershell
ngrok http 80                    # HTTP tunnel (IIS/Apache on port 80)
ngrok http 3000                   # HTTP tunnel (Node.js, Python, etc.)
ngrok http 5000                   # HTTP tunnel (ASP.NET Core, Flask)
ngrok tcp 3389                    # TCP tunnel (Remote Desktop)
ngrok tcp 3306                    # TCP tunnel (MySQL)
ngrok tcp 5432                    # TCP tunnel (PostgreSQL)
ngrok tls 443                     # TLS tunnel
ngrok start web                   # Start named tunnel from config
ngrok start --all                 # Start all tunnels in config
ngrok status                      # Check tunnel status
ngrok tunnels                     # List active tunnels
ngrok config check                # Validate config file
ngrok config edit                  # Open config in editor
ngrok update                       # Update ngrok
ngrok version                      # Show version
ngrok help                         # Show help
```

---

## Resources

- [Official Documentation](https://ngrok.com/docs)
- [Dashboard](https://dashboard.ngrok.com)
- [Status Page](https://status.ngrok.com)
- [Community Discord](https://discord.gg/ngrok)
