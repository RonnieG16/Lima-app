QUESTION ONE: Ansible Playbook (20 Marks)
Task: Create an Ansible playbook that installs Apache and MariaDB, starts and enables both services, copies a custom HTML file, uses variables and organizes the playbook using roles.
1. Create the project directory
mkdir -p ansible-project/roles/{apache,mariadb}/tasks
mkdir -p ansible-project/roles/apache/vars
mkdir -p ansible-project/roles/apache/files
cd ansible-project


2. Create the inventory file
File: inventory.ini
[webservers]
localhost ansible_connection=local


3. Create the variables file
File: roles/apache/vars/main.yml
---
apache_package: apache2
apache_service: apache2
web_root: /var/www/html
html_file: index.html


4. Create Apache tasks
File: roles/apache/tasks/main.yml
---
- name: Install Apache web server
  apt:
    name: "{{ apache_package }}"
    state: present
    update_cache: yes

- name: Start and enable Apache
  service:
    name: "{{ apache_service }}"
    state: started
    enabled: yes

- name: Copy custom HTML file
  copy:
    src: index.html
    dest: "{{ web_root }}/index.html"
    owner: root
    group: root
    mode: '0644'


5. Create the custom HTML file
File: roles/apache/files/index.html
<!DOCTYPE html>
<html>
<head>
    <title>My Web Server</title>
</head>
<body>
    <h1>Welcome to My Apache Web Server</h1>
    <p>Apache installed successfully using Ansible.</p>
</body>
</html>


6. Create MariaDB tasks
File: roles/mariadb/tasks/main.yml
---
- name: Install MariaDB server
  apt:
    name: mariadb-server
    state: present
    update_cache: yes

- name: Start and enable MariaDB
  service:
    name: mariadb
    state: started
    enabled: yes


7. Create the main playbook
File: site.yml
---
- name: Configure Web and Database Server
  hosts: webservers
  become: yes

  roles:
    - apache
    - mariadb


8. Run the playbook
Install Ansible:
sudo apt update
sudo apt install ansible -y


Run the playbook:
ansible-playbook -i inventory.ini site.yml


Perform a dry run:
ansible-playbook -i inventory.ini site.yml --check


Expected results:
- Apache is installed.
- MariaDB is installed.
- Both services are started and enabled.
- The custom HTML file is copied to /var/www/html/index.html.
- The playbook uses variables and roles.

QUESTION TWO: Bash Scripting (20 Marks)
Task: Write a Bash script that scans a directory for world-writable files, checks Apache status, logs CPU and RAM usage, and runs automatically every 10 minutes using cron.
1. Create the Bash script
File: system_monitor.sh
#!/bin/bash

# Define directories and log file
DIRECTORY="/var/www/html"
LOGFILE="/var/log/system_monitor.log"

# Display date and time
echo "==================================" >> "$LOGFILE"
echo "System Monitoring Report" >> "$LOGFILE"
echo "Date: $(date)" >> "$LOGFILE"

# 1. Scan for world-writable files
echo "Checking world-writable files..." >> "$LOGFILE"

find "$DIRECTORY" -type f -perm -0002 2>/dev/null |
while read -r file
do
    permissions=$(stat -c "%a" "$file")

    echo "File: $file | Permissions: $permissions" >> "$LOGFILE"
done

# 2. Check Apache service status
echo "Checking Apache service..." >> "$LOGFILE"

if systemctl is-active --quiet apache2
then
    echo "Apache is running." >> "$LOGFILE"
else
    echo "Apache is not running. Restarting..." >> "$LOGFILE"

    systemctl restart apache2

    if systemctl is-active --quiet apache2
    then
        echo "Apache restarted successfully." >> "$LOGFILE"
    else
        echo "Apache restart failed." >> "$LOGFILE"
    fi
fi

# 3. Log CPU usage
echo "CPU Usage:" >> "$LOGFILE"
top -bn1 | grep "Cpu(s)" >> "$LOGFILE"

# 4. Log RAM usage
echo "RAM Usage:" >> "$LOGFILE"
free -h >> "$LOGFILE"

# End report
echo "Monitoring completed at $(date)" >> "$LOGFILE"
echo "==================================" >> "$LOGFILE"


2. Give the script execution permissions
sudo chmod +x system_monitor.sh


3. Run the script
sudo ./system_monitor.sh


4. View the log file
sudo cat /var/log/system_monitor.log


5. Schedule the script using a cron job
Open the root crontab:
sudo crontab -e


Add this line:
*/10 * * * * /path/to/system_monitor.sh


Replace /path/to/ with the actual location of your script.

This runs the script automatically every 10 minutes.
6. Sample output/logs
File: /var/log/system_monitor.log
==================================
System Monitoring Report
Date: Mon Nov 30 21:30:00 EAT 2026

Checking world-writable files...
File: /var/www/html/test.txt | Permissions: 777

Checking Apache service...
Apache is running.

CPU Usage:
%Cpu(s): 5.2 us, 2.1 sy, 92.7 id

RAM Usage:
              total    used    free
Mem:           7.7G    2.1G    4.5G

Monitoring completed.
==================================


Note: The sample output is illustrative; actual CPU, RAM and file results depend on your server.

Important commands to remember for the practical exam
Command	Purpose
sudo apt update	Update package lists
sudo apt install ansible -y	Install Ansible
ansible-playbook site.yml	Run Ansible playbook
--check	Perform a dry run
chmod +x script.sh	Make script executable
systemctl status apache2	Check Apache status
systemctl restart apache2	Restart Apache
free -h	Display RAM usage
top -bn1	Display CPU information
crontab -e	Edit scheduled jobs

Exam tip: Question One tests Ansible automation, variables and roles. Question Two tests Linux administration, Bash scripting, monitoring,
