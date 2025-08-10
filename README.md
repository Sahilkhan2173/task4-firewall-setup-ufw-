/////  Task 4 – Configure and Test Firewall Rules in Kali Linux

## 📖 Objective
The goal of this task is to configure a firewall in 'Kali Linux' using 'UFW (Uncomplicated Firewall)' to:
1. 'Allow' inbound SSH traffic on 'port 22'.
2. 'Block' inbound Telnet traffic on 'port 23'.
3. Verify the configuration using `nmap` from another system.

This demonstrates how firewall rules can be set up to control network access, improving system security.

## 🛠 Environment Details
- Operating System: Kali Linux (Debian-based)
- Firewall Tool: UFW (Uncomplicated Firewall)
- Testing Tool: Nmap (run from a separate system)
- Network Mode: VMware/VirtualBox (Bridged/NAT)
- Role: Administrator (sudo/root access)

---

## 📂 Steps Performed

### 1️⃣ Check Firewall Status (Before Enabling)
bash
sudo ufw status verbose
Purpose: See if UFW is active and check any existing rules.
Expected Result: Initially shows Status: inactive.


2️⃣ Enable the Firewall
bash
Copy
Edit
sudo ufw enable
Purpose: Activates UFW and applies rules automatically at system startup.
Output:

pgsql
Copy
Edit
Firewall is active and enabled on system startup
3️⃣ Allow SSH Traffic (Port 22)
bash
Copy
Edit
sudo ufw allow 22/tcp
Purpose: Ensures remote management via SSH remains possible after enabling the firewall.
Why Important: Without this rule, enabling the firewall could block SSH access (if the system is remote).

4️⃣ Deny Telnet Traffic (Port 23)
bash
Copy
Edit
sudo ufw deny 23/tcp
Purpose: Blocks insecure Telnet connections.
Reason: Telnet transmits credentials in plain text, making it vulnerable to interception.

5️⃣ View Configured Rules
bash
Copy
Edit
sudo ufw status numbered
Expected Output:

bash
Copy
Edit
[ 1] 22/tcp ALLOW IN Anywhere
[ 2] 23/tcp DENY IN Anywhere
[ 3] 22/tcp (v6) ALLOW IN Anywhere (v6)
[ 4] 23/tcp (v6) DENY IN Anywhere (v6)

6️⃣ Start SSH Service
Install (if not already installed):

bash
Copy
Edit
sudo apt update
sudo apt install openssh-server -y
Start and Enable:

bash
Copy
Edit
sudo systemctl start ssh
sudo systemctl enable ssh
Check Status:

bash
Copy
Edit
sudo systemctl status ssh
Expected:

active (running)

Listening on 0.0.0.0 port 22 and :: port 22


7️⃣ Find Kali's IP Address
bash
Copy
Edit
ip a
Example Output:

nginx
Copy
Edit
inet 192.168.242.132/24
Purpose: Needed for testing from another system.

8️⃣ Test Firewall Rules with Nmap (From Another System)
Test Telnet Block (Port 23)
powershell
Copy
Edit
nmap -p 23 192.168.242.132
Expected Result:

bash
Copy
Edit
PORT   STATE  SERVICE
23/tcp closed telnet
Reason: No Telnet service is running, and firewall rule denies the connection.


Test SSH Allow (Port 22)
powershell
Copy
Edit
nmap -p 22 192.168.242.132
Expected Result:

arduino
Copy
Edit
PORT   STATE SERVICE
22/tcp open  ssh
Reason: SSH service is running, and firewall rule allows the connection.


✅ Final Verification
Port	Rule	Service	Nmap Result	Status
22/tcp	ALLOW	SSH	Open	✅ Working
23/tcp	DENY	Telnet	Closed	✅ Working