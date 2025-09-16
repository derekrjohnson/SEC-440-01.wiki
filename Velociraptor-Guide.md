## Velociraptor Server Configuration Commands
### Download and install velociraptor
```
# Download the latest release (check GitHub for newest version)
wget https://github.com/Velocidex/velociraptor/releases/download/v0.72/velociraptor-v0.72.0-linux-amd64

# Make it executable and move to system path
chmod +x velociraptor-v0.72.0-linux-amd64
sudo mv velociraptor-v0.72.0-linux-amd64 /usr/local/bin/velociraptor
```
### Create proper directory structure
```
# Create configuration directory
sudo mkdir -p /etc/velociraptor

# Create data and log directories
sudo mkdir -p /var/lib/velociraptor
sudo mkdir -p /var/log/velociraptor
```
### Find your server's IP address
```
# Get your server's IP address
hostname -I
# or
ip addr show
```
### Generate Configuration File
```
# Generate config with your server's IP (replace with your actual IP)
sudo velociraptor config generate --hostname 192.168.1.100 > /etc/velociraptor/server.config.yaml

# Set proper permissions
sudo chmod 600 /etc/velociraptor/server.config.yaml
```
### Modify configuration file
```
sudo nano /etc/velociraptor/server.config.yaml
```
### Configuration changes
```
Frontend:
  hostname: 192.168.1.100                    # ✅ Your server's IP (not localhost)
  bind_address: 0.0.0.0                      # ✅ Listen on all interfaces (not 127.0.0.1)
  bind_port: 8000
  public_url: "https://192.168.1.100:8000/"  # ✅ Your server's IP

GUI:
  bind_address: 0.0.0.0                      # ✅ Listen on all interfaces (not 127.0.0.1)
  bind_port: 8889
  public_url: "https://192.168.1.100:8889/"  # ✅ Your server's IP

Client:
  bind_address: 0.0.0.0                      # ✅ Listen on all interfaces
  server_urls:
    - "https://192.168.1.100:8000/"          # ✅ Your server's IP

# Update data storage paths
datastore_location: /var/lib/velociraptor
logs_path: /var/log/velociraptor
```
### Create admin user
```
sudo velociraptor --config /etc/velociraptor/server.config.yaml user add admin --role administrator
```
### Configure firewall
```
# Enable UFW if not already enabled
sudo ufw enable

# Allow Velociraptor ports (adjust IP range to match your network)
sudo ufw allow 8000
sudo ufw allow 8889

# Check firewall status
sudo ufw status verbose
```
### Create systemd service
```
sudo nano /etc/systemd/system/velociraptor.service
```
### Add this content
```
[Unit]
Description=Velociraptor Server
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/velociraptor --config /etc/velociraptor/server.config.yaml frontend
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
### Enable and start service
```
# Reload systemd
sudo systemctl daemon-reload

# Enable service to start on boot
sudo systemctl enable velociraptor

# Start the service
sudo systemctl start velociraptor

# Check service status
sudo systemctl status velociraptor
```
### Verify installation
```
# Check if service is running
sudo systemctl status velociraptor

# Check logs
sudo journalctl -u velociraptor -f

# Test web interface from another machine
# Navigate to: https://YOUR_SERVER_IP:8889/
```
## Making the client package 
<img width="662" height="503" alt="image" src="https://github.com/user-attachments/assets/0a38c5f5-0377-4283-a5f3-f578ca6bff7a" />

Navigate to server --> "+" button --> search "msi" --> select Server.Utils.CreateMSI
<img width="507" height="222" alt="image" src="https://github.com/user-attachments/assets/746ef9ce-4a53-4896-bc0d-b56fdc74921a" />

Click the Launch button on the bottom. Next click on the newly created row and navigate to the Uploaded Files tab. Finally, click the msi file under the vfs_path column to download the msi installer.
<img width="953" height="487" alt="image" src="https://github.com/user-attachments/assets/fe000f68-2e20-4047-8786-a5dacb18cc6c" />
