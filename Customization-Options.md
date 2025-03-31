Whitelist Configuration:
Add trusted IP addresses to VIP_IPS.txt, one per line.
Example: 
192.168.1.1  
61.246.2.99
61.246.2.101
192.168.1.10


Log Retention Settings:
Adjust the script to retain logs for a specific period by modifying the log cleanup section:

:: Retain logs for 7 days
forfiles /p "C:\MailEnable-Security-Script\logs" /m *.log /d -7 /c "cmd /c del @file"


