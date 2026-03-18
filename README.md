DevOps Environment Setup Report
Project Title: Development Environment Setup, Monitoring & Backup Automation
Prepared By: Nitesh Shetty
________________________________________
Task 1: System Monitoring Setup
Objective : To monitor system performance (CPU, memory, disk, processes) and log metrics for troubleshooting and capacity planning.
________________________________________
Installation of Monitoring Tools
Install htop
sudo apt update
sudo apt install htop -y
 
 
________________________________________
Usage
Launch htop
htop
•	View CPU usage
•	Monitor memory consumption
•	Identify high resource processes
 
________________________________________
Disk Monitoring
Check disk space
df -h
 
Check directory size
du -sh 
 
________________________________________
Process Monitoring
Find top processes
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
 
 
________________________________________
Logging System Metrics
Create a script:
/home/itesh/system_monitor.sh
Script Content:
#!/bin/bash

LOGFILE="/var/log/system_monitor.log"

echo "===== $(date) =====" >> $LOGFILE
echo "CPU & Memory Usage:" >> $LOGFILE
top -b -n1 | head -n 10 >> $LOGFILE

echo "Disk Usage:" >> $LOGFILE
df -h >> $LOGFILE

echo "Top Processes:" >> $LOGFILE
ps aux --sort=-%cpu | head -n 5 >> $LOGFILE

echo "-------------------------" >> $LOGFILE
Make executable:
chmod +x /home/itesh/system_monitor.sh
Schedule logging (every 10 mins):
crontab -e
*/10 * * * * /home/crontest.sh 
  ________________________________________
Challenges Faced
•	Permission issues for log file → solved using sudo
•	Understanding cron syntax
________________________________________
Task 2: User Management and Access Control
Objective : Create secure user accounts with restricted access and enforce password policies.
________________________________________
Create Users
 
Set Passwords
  ________________________________________
Create Workspaces
  
 
________________________________________
Set Ownership
sudo chown Sarah:Sarah /home/Sarah/workspace
sudo chown mike:mike /home/mike/workspace
________________________________________
Set Permissions
chmod 700 /home/Sarah/workspace
chmod 700 /home/mike/workspace
Only the owner can access their directory.
________________________________________
Password Policy
Set password expiry (30 days):
sudo chage -M 30 Sarah
sudo chage -M 30 mike
________________________________________
Enforce password complexity
Edit:
sudo nano /etc/pam.d/common-password
Add/modify:
password requisite pam_pwquality.so retry=3 minlen=8 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1
Requires:
•	Uppercase
•	Lowercase
•	Digit
•	Special character
________________________________________Challenges Faced
•	PAM configuration complexity
•	Understanding permission levels (700 vs 755)
________________________________________
Task 3: Backup Configuration for Web Servers
Objective: Automate backups for Apache and Nginx servers.
________________________________________
Create Backup Directory
sudo mkdir /backups
sudo chmod 755 /backups
 
________________________________________
Backup Script
Create script:
nano /usr/local/bin/backup.sh
________________________________________
Script Content:
 ________________________________________
Make executable:
chmod +x /home/itesh/backup.sh
________________________________________
Schedule Cron Job
crontab -e
Add: Runs every Tuesday at 12:00 AM
 
________________________________________
Verification
Check backup files:
ls -lh /backups
Check logs:
cat /var/log/backup.log
________________________________________
Expected Output
•	Files like:
/backups/apache_backup_2026-03-18.tar.gz
/backups/nginx_backup_2026-03-18.tar.gz
•	Log contains:
Verifying Apache Backup:
(list of files)

Verifying Nginx Backup:
(list of files)
________________________________________
Challenges Faced
•	Path differences between Apache & Nginx
•	Ensuring cron runs correctly
•	Permission issues for /backups
________________________________________

GitHub Submission Steps
git init
git add .
git commit -m "DevOps Assignment"
git branch -M main
git remote add origin <your-repo-link>
git push -u origin main


