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

**Using Chocolatey:**
```powershell
choco install ngrok
```

**Using Scoop:**
```powershell
scoop install ngrok
```

**Manual:**
1. Download from [ngrok.com/download](https://ngrok.com/download)
2. Extract the ZIP file
3. Add to PATH or run from extraction directory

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

## Quick Setup

### 1. Connect Your Account

Sign up at [ngrok.com](https://ngrok.com) and get your authtoken from the Dashboard > Your Authtoken.

```bash
ngrok config add-authtoken <YOUR_AUTHTOKEN>
```

### 2. Start a Tunnel

**HTTP Tunnel (port 80):**
```bash
ngrok http 80
```

**HTTP Tunnel (custom port):**
```bash
ngrok http 3000
```

**TCP Tunnel:**
```bash
ngrok tcp 5432
```

**TLS Tunnel:**
```bash
ngrok tls 443
```

### 3. Access Your Tunnel

After starting, ngrok displays:
```
Session Status                online
Account                       your@email.com
Forwarding                    https://xxxx-xx-xx.ngrok-free.app -> http://localhost:80
```

Open the `Forwarding` URL in your browser.

---

## Configuration

### Config File Location

- **Windows:** `%USERPROFILE%\.ngrok2\ngrok.yml`
- **macOS/Linux:** `~/.ngrok2/ngrok.yml`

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

## Troubleshooting

### Connection Issues

| Problem | Solution |
|---------|----------|
| `Failed to reconnect` | Check internet connection; restart ngrok |
| `Your account is limited` | Free accounts allow 1 tunnel; upgrade or use config file |
| `Authtoken invalid` | Run `ngrok config add-authtoken <TOKEN>` again |

### Status Offline

```bash
# Check authtoken is set
ngrok config check

# Update authtoken
ngrok config add-authtoken <YOUR_AUTHTOKEN>
```

### Port Already in Use

```bash
# Find what's using the port
netstat -ano | findstr :8080   # Windows
lsof -i :8080                  # macOS/Linux

# Use a different port
ngrok http 8081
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

## Useful Commands

```bash
ngrok http 80              # HTTP tunnel to port 80
ngrok tcp 22               # TCP tunnel (e.g., for SSH)
ngrok tls 443              # TLS tunnel
ngrok start web api        # Start named tunnels from config
ngrok start --all          # Start all tunnels in config
ngrok status               # Check tunnel status
ngrok tunnels              # List active tunnels
ngrok config check         # Validate config file
ngrok update               # Update ngrok
ngrok version              # Show version
ngrok help                 # Show help
```

---

## Resources

- [Official Documentation](https://ngrok.com/docs)
- [Dashboard](https://dashboard.ngrok.com)
- [Status Page](https://status.ngrok.com)
- [Community Discord](https://discord.gg/ngrok)
