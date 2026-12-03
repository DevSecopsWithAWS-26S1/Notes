## Assignment2 discussion :

```
17-assignment2.sh
# Shell script to automate the frontend for our expense tracker application :
# Spend some time on crontab syntax and how to schedule a job to run at a specific time and date.
```
* 17-assignment2.sh
```
#! /bin/bash

# Shell script to automate the frontend for our expense tracker application :
# Spend some time on crontab syntax and how to schedule a job to run at a specific time and date.

DATE=$(date +%F)
filename=$(basename $0 | cut -d. -f1)
logfile="/tmp/"$filename"-$DATE.log"

RED='\e[31m'
GREEN='\e[32m'
NOCOLOR='\e[0m'

errorcheck(){
    if [ $1 -eq 0 ]; then
        echo -e "${GREEN} $2 successfull ${NOCOLOR}"
    else
        echo -e "${RED} $2 failed ${NOCOLOR}"
    fi
}



if [ $(id -u) -ne 0 ]; then
    echo -e "${RED} Please run the script as root user ${NOCOLOR}"
    exit 1
fi


dnf install nginx -y >> $logfile
errorcheck $? "nginx Installation" >> $logfile

systemctl enable nginx
errorcheck $? "nginx enable" >> $logfile 

systemctl start nginx 
errorcheck $? "nginx start" >> $logfile 


if systemctl is-active --quiet nginx; then
    echo -e  "${GREEN} Nginx is running ${NOCOLOR}"
else
    echo -e "${RED} Nginx is NOT running ${NOCOLOR} "
    # Optional: Automatically restart Nginx
    # sudo systemctl start nginx
fi

echo "removing existing files from /usr/share/nginx/html" 
rm -rf /usr/share/nginx/html/*
errorcheck $? "nginx html cleanup" >> $logfile

echo "downloading frontend zip file from github"
curl -fL -o /tmp/frontend.zip https://github.com/DevSecopsWithAWS-26S1/ExpenseTracker/blob/main/expense-frontend-v2.zip?raw=true >> $logfile
errorcheck $? "frontend download" >> $logfile

echo "unzipping frontend zip file to /usr/share/nginx/html"
unzip /tmp/frontend.zip -d /usr/share/nginx/html/ >> $logfile

echo "nginx configuration for expense tracker application" 
cat << 'EOF' | sudo tee /etc/nginx/default.d/expense.conf >> $logfile

location /api/ { proxy_pass http://localhost:8080/; }

location /health {
  stub_status on;
  access_log off;
}
EOF
errorcheck $? "nginx configuration" >> $logfile 

nginx -t
errorcheck $? "nginx configuration test" >> $logfile
systemctl reload nginx
errorcheck $? "nginx reload" >> $logfile 

echo "enabling httpd_can_network_connect boolean for nginx to connect to backend"
sudo setsebool -P httpd_can_network_connect 1 >> $logfile
errorcheck $? "setsebool httpd_can_network_connect" >> $logfile

```



## colors in shell scripting :



| Color | Foreground | Background | Bright Foreground |
| :--- | :--- | :--- | :--- |
| **Black** | `30` | `40` | `90` |
| **Red** | `31` | `41` | `91` |
| **Green** | `32` | `42` | `92` |
| **Yellow** | `33` | `43` | `93` |
| **Blue** | `34` | `44` | `94` |
| **Magenta** | `35` | `45` | `95` |
| **Cyan** | `36` | `46` | `96` |
| **White** | `37` | `47` | `97` |
| **NoColor** | `0` | `0` | `0` |


## Crontab syntax 
* setup crontab for frontend.sh
```
crontab -e 
* * * * *  /home/devops/frontend.sh >> /tmp/cron.log
```
* crontab -l  - list crontab entries 


```
[devops@ip-172-31-36-84 etc]$ cat crontab
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

# For details see man 4 crontabs

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name  command to be executed

```
