🛡️ AWS Ubuntu Server Hardening Lab

A hands-on cloud security project demonstrating how to secure a freshly provisioned Ubuntu Linux EC2 instance on AWS using 10 foundational industry best practices.

Why Server Hardening Matters (Business & Security Context)

When a Linux virtual machine is first launched in the cloud, its default configuration is designed for broad usability rather than strict defense. Automated bots continuously scan public cloud IP ranges for unpatched software, weak passwords, and exposed network ports.
Under the AWS Shared Responsibility Model, AWS secures the underlying cloud hardware, while the customer is responsible for securing the operating system, network rules, and data inside the VM.
Hardening reduces business risk by:
• Shrinking the attack surface: Closing unused ports and services gives attackers fewer entry points.
• Preventing unauthorized access: Eliminating password logins and direct root access stops automated brute-force attacks.
• Ensuring audit readiness & resilience: Active logging and tested backups enable rapid incident investigation and disaster recovery.

Lab Environment

• Cloud Provider: Amazon Web Services (AWS EC2)
• Operating System: Ubuntu Server LTS
• Perimeter Security: AWS Security Groups (Inbound SSH restricted to specific IP)
• Host Security Tools: ufw, OpenSSH, AppArmor, auditd, Fail2Ban, tar

The 10 Hardening Steps Implemented


1. Patch the Operating System

Applied all available security updates to eliminate known vulnerabilities in default packages.
bash
sudo apt update && sudo apt upgrade -y
Use code with caution.

2. Disable Direct Root SSH Login

Prevented direct login to the root superuser account inside /etc/ssh/sshd_config, requiring administrative tasks to go through a standard user with sudo accountability.
text
PermitRootLogin no
Use code with caution.

3. Enforce SSH Key-Based Authentication

Disabled password-based logins in /etc/ssh/sshd_config so authentication relies solely on cryptographic key pairs, then validated the configuration syntax before reloading SSH.
text
PubkeyAuthentication yes
PasswordAuthentication no
Use code with caution.
bash
sudo sshd -t && sudo systemctl reload ssh
Use code with caution.

4. Configure a Host-Based Firewall (ufw)

Enabled Ubuntu's Uncomplicated Firewall to block all unsolicited incoming traffic by default while explicitly permitting SSH and HTTPS.
bash
sudo ufw allow OpenSSH
sudo ufw allow https
sudo ufw enable
sudo ufw status
Use code with caution.

5. Verify Mandatory Access Control (AppArmor)

Confirmed that Ubuntu's AppArmor security module is active and enforcing confinement profiles on system daemons.
bash
sudo aa-status
Use code with caution.

6. Audit Open Ports & Running Services

Inspected active network sockets to verify that only required services (such as sshd on port 22) are listening on public interfaces.
bash
sudo ss -tulnp
Use code with caution.

7. Enable System Auditing & Warning Logs

Installed and enabled auditd to track security-relevant system events and reviewed warning-level logs via journald.
bash
sudo apt install auditd -y
sudo systemctl enable --now auditd
sudo journalctl -p warning -n 10
Use code with caution.

8. Verify Sensitive File Permissions

Confirmed that /etc/shadow enforces strict least-privilege permissions (-rw-r----- root shadow), preventing standard users from reading password hashes.
bash
ls -l /etc/shadow
Use code with caution.

9. Deploy Brute-Force Intrusion Prevention (Fail2Ban)

Installed Fail2Ban to monitor authentication logs and automatically ban IP addresses exhibiting repeated failed SSH login attempts.
bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
Use code with caution.

10. Create & Verify Configuration Backups

Archived the /etc configuration directory and executed a restoration verification test using diff to guarantee recovery integrity.
bash
sudo mkdir -p /backup /tmp/restore
sudo tar -czf /backup/etc-$(date +%F).tar.gz /etc
sudo tar -xzf /backup/etc-$(date +%F).tar.gz -C /tmp/restore etc/ssh/sshd_config
diff /etc/ssh/sshd_config /tmp/restore/etc/ssh/sshd_config && echo "RESTORE TEST: OK"
sudo rm -rf /tmp/restore
Use code with caution.

Key Lessons Learned

• Test before locking down: Always allow SSH in ufw before enabling the firewall, and run sudo sshd -t before reloading SSH to avoid locking yourself out of a remote cloud server.
• Defense in depth: Combining AWS Security Groups (network perimeter) with ufw and Fail2Ban (host level) ensures multiple layers of protection.
• Unverified backups are a liability: Regularly testing file restoration confirms backups are intact before an actual emergency occurs.
