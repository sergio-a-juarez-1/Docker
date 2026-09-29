# Self-Hosted WireGuard VPN Setup Guide with wg-easy

A step-by-step guide to deploying a personal, secure **WireGuard VPN** server inside Docker using the **wg-easy** Web UI. This setup routes your administration traffic safely over an SSH tunnel so that your VPN management dashboard is never exposed to the public internet.

## Prerequisites

Before starting, make sure you have the following installed on your remote server:
* **Docker** and the **Docker Compose** plugin.
* **UFW** (Uncomplicated Firewall) or your provider's network firewall manager.

---

## Step 1: Create the Project Directory

1. SSH into your remote server.
2. Create a dedicated folder for your WireGuard setup and navigate into it:

```bash
mkdir -p ~/wg-easy
cd ~/wg-easy
```

---

## Step 2: Configure Docker Compose

Create a configuration file to define the `wg-easy` container environment. 

1. Open a new file named `docker-compose.yml` using a text editor:
   ```bash
   nano docker-compose.yml
   ```
2. Copy and paste the configuration block below into the file. Make sure to replace `<YOUR_SERVER_PUBLIC_IP>` with your actual remote server IP address:

```yaml
services:
  wg-easy:
    image: ghcr.io/wg-easy/wg-easy:15
    container_name: wg-easy
    restart: unless-stopped
    environment:
      # Explicitly set your server's public IP address or domain
      - WG_HOST=<YOUR_SERVER_PUBLIC_IP>
      
      # Serves the Web UI over HTTP safely because it will only listen on localhost
      - INSECURE=true
    volumes:
      - ./etc_wireguard:/etc/wireguard
      - /lib/modules:/lib/modules:ro
    ports:
      # The public WireGuard VPN tunnel port
      - "51820:51820/udp"
      # The administration page — bound strictly to localhost (127.0.0.1) for security
      - "127.0.0.1:51821:51821/tcp"
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv4.conf.all.src_valid_mark=1
      - net.ipv6.conf.all.forwarding=1
```
3. Save and close the editor (In nano, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

---

## Step 3: Launch the VPN Server & Adjust Firewall Rules

1. Start the container in detached mode to pull the image and spin up the network:
   ```bash
   docker compose up -d
   ```
2. Verify that the container is running properly:
   ```bash
   docker ps
   ```
3. Allow incoming WireGuard VPN traffic through your server's firewall:
   ```bash
   sudo ufw allow 51820/udp
   ```

---

## Step 4: Access the Web UI via Secure SSH Tunnel

Because the Web dashboard port (`51821`) is bound strictly to `127.0.0.1`, it cannot be accessed directly over the public internet. You must open an encrypted SSH tunnel from your **local machine** to log in.

1. Open a terminal on your **local machine** (computer) and run the following command (replace `<USER>` and `<YOUR_SERVER_PUBLIC_IP>` with your server credentials):
   ```bash
   ssh -L 51821:localhost:51821 <USER>@<YOUR_SERVER_PUBLIC_IP>
   ```
2. Keep this terminal window open. Open your web browser and navigate to:
   ```text
   http://localhost:51821
   ```

---

## Step 5: Create VPN Client Profiles

Once inside the **wg-easy** Web UI dashboard:

1. Click the **+ New Client** button.
2. Enter a recognizable profile name (e.g., `MainPC` or `iPhone`).
3. Click **Create Client**.
4. Download the generated `.conf` configuration file to your computer, or scan the provided QR code if you are setting up a mobile device.

---

## Step 6: Connect Your Client Device

### For Linux Desktops (NetworkManager)
1. Open your system's **Network Settings**.
2. Navigate to **Wi-Fi & Internet** or network connections sections.
3. Click the **+** (Add connection) icon and choose to **Import a VPN configuration**.
4. Select the `.conf` profile file downloaded from the Web UI.
5. Toggle the connection switch to **Connected**.

### Verification
Once connected, open a browser window and visit an IP tracking website (like `icanhazip.com` or `whatismyip.com`). Your visible IPv4 address should now match `<YOUR_SERVER_PUBLIC_IP>`, confirming that your network traffic is successfully routing through your private VPN.
