# VPS Health Check and Configuration Guide (Ubuntu)

## 1. **Check System Resources**
   - **CPU Usage:**
     ```bash
     top
     ```
     Or for a more concise summary:
     ```bash
     htop
     ```

   - **Memory Usage:**
     ```bash
     free -h
     ```

   - **Disk Usage:**
     ```bash
     df -h
     ```

   - **Disk Health:**
     Install `smartmontools` (if not already installed) and check disk health:
     ```bash
     sudo apt-get install smartmontools
     sudo smartctl -a /dev/sda
     ```

## 2. **Check System Logs**
   - View system logs for errors or warnings:
     ```bash
     sudo journalctl -xe
     ```
     Filter logs based on date or specific services.

   - Check the most recent system boot logs:
     ```bash
     sudo journalctl -b
     ```

## 3. **Check for Running Processes**
   - Look for processes using too many resources:
     ```bash
     ps aux --sort=-%mem | head -n 10
     ```

## 4. **Network Configuration**
   - **Check IP Address and Interfaces:**
     ```bash
     ip a
     ```

   - **Check Listening Ports:**
     ```bash
     sudo netstat -tuln
     ```

   - **Check the Firewall (UFW or nftables):**
     - If using `ufw`:
       ```bash
       sudo ufw status
       ```

     - If using `nftables`:
       ```bash
       sudo nft list ruleset
       ```

   - **Test connectivity to DNS, internet, and local network:**
     ```bash
     ping 8.8.8.8  # test internet
     ping google.com  # test DNS resolution
     ping <your-vps-local-network-ip>  # test local network
     ```

## 5. **Check for Software Updates**
   - Update package lists:
     ```bash
     sudo apt-get update
     ```

   - Upgrade packages:
     ```bash
     sudo apt-get upgrade
     ```

   - Optionally, upgrade to the latest distribution:
     ```bash
     sudo do-release-upgrade
     ```

## 6. **Check for Active Services**
   - Check which services are running:
     ```bash
     sudo systemctl list-units --type=service
     ```

   - Check the status of a specific service:
     ```bash
     sudo systemctl status <service_name>
     ```
     For example, check SSH status:
     ```bash
     sudo systemctl status ssh
     ```

## 7. **Security Check**
   - **Check for Open Ports:**
     ```bash
     sudo netstat -tuln
     ```

   - **Check for Security Updates:**
     Ensure your system is up to date:
     ```bash
     sudo apt-get update
     sudo apt-get upgrade
     sudo apt-get dist-upgrade
     ```

   - **Run an Antivirus Scan:**
     Install and run ClamAV (Clam Antivirus):
     ```bash
     sudo apt-get install clamav
     sudo freshclam  # update virus database
     sudo clamscan -r /
     ```

   - **Check Failed Login Attempts:**
     Look for suspicious login attempts:
     ```bash
     sudo cat /var/log/auth.log | grep "Failed password"
     ```

## 8. **Check VPN (If Configured)**
   - Ensure VPN is running properly:
     ```bash
     sudo systemctl status wg-quick@wg0  # if using WireGuard
     sudo systemctl status openvpn@server  # if using OpenVPN
     ```

## 9. **Check System Health with `sysctl`**
   - Review system configuration and parameters:
     ```bash
     sudo sysctl -a
     ```