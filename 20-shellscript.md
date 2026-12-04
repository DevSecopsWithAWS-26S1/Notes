* 18-backend.sh:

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
        exit 1 
    fi
}



if [ $(id -u) -ne 0 ]; then
    echo -e "${RED} Please run the script as root user ${NOCOLOR}"
    exit 1
fi


dnf module disable nodejs -y
errorcheck $? "nodejs module disable" >> $logfile

dnf module enable nodejs:20 -y
errorcheck $? "nodejs module enable" >> $logfile

dnf install nodejs -y >> $logfile
errorcheck $? "nodejs Installation" >> $logfile


dnf update -y openssh openssh-server openssh-clients
errorcheck $? "openssh update" >> $logfile 



useradd expense
errorcheck $? "expense user creation" >> $logfile 

mkdir /app
errorcheck $? "app directory creation" >> $logfile

echo "downloading backend zip file from github"
curl -fL -o /tmp/backend.zip https://github.com/DevSecopsWithAWS-26S1/ExpenseTracker/blob/main/expense-backend-v2.zip?raw=true
>> $logfile
errorcheck $? "backend download" >> $logfile

echo "unzipping backend zip file to /app"
unzip /tmp/backend.zip -d /app/ >> $logfile

cd /app
npm install
errorcheck $? "npm install" >> $logfile


echo "Backend service configuration for expense tracker application" 
cat << 'EOF' | sudo tee /etc/systemd/system/backend.service > $logfile

[Unit]
Description=Expense Backend Service

[Service]
User=expense
Environment=DB_HOST="<MYSQL-SERVER-IPADDRESS>"
Environment=DB_PWD="ExpenseApp@1"
ExecStart=/bin/node /app/index.js
SyslogIdentifier=backend

[Install]
WantedBy=multi-user.target

EOF

errorcheck $? "backend service configuration" >> $logfile 

systemctl daemon-reload
systemctl enable backend
systemctl start backend

if systemctl is-active --quiet backend; then
    echo -e  "${GREEN} Backend is running ${NOCOLOR}"
else
    echo -e "${RED} Backend is NOT running ${NOCOLOR} "
    # Optional: Automatically restart the backend
    # sudo systemctl start backend
fi


```

* 19-database.sh :

```
#! /bin/bash

# Shell script to automate the database for our expense tracker application :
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
        exit 1 
    fi
}

if [ $(id -u) -ne 0 ]; then
    echo -e "${RED} Please run the script as root user ${NOCOLOR}"
    exit 1
fi

echo "***********************Installing mysql-server for expense tracker application******************"
dnf install mysql-server -y >> $logfile
errorcheck $? "mysql-server Installation" >> $logfile 

echo "***********************Enabling and starting mysqld service******************"
systemctl enable mysqld
errorcheck $? "mysqld enable" >> $logfile

echo "***********************Starting mysqld service******************"
systemctl start mysqld
errorcheck $? "mysqld start" >> $logfile

echo "***********************Installing expect *****************"
dnf install -y expect >> $logfile
errorcheck $? "expect Installation" >> $logfile                     

DB_ROOT_PASS="ExpenseApp@1"

# Ensure expect is installed (uncomment the line matching your OS if needed)
# apt-get update && apt-get install -y expect   # Ubuntu/Debian
# yum install -y expect                         # RHEL/CentOS/Amazon Linux

echo "***********************Running mysql_secure_installation******************"
expect <<EOF
set timeout 10
spawn mysql_secure_installation

expect "Would you like to setup VALIDATE PASSWORD component?"
send "n\r"

expect "New password:"
send "${DB_ROOT_PASS}\r"

expect "Re-enter new password:"
send "${DB_ROOT_PASS}\r"

expect "Remove anonymous users?"
send "y\r"

expect "Disallow root login remotely?"
send "y\r"

expect "Remove test database and access to it?"
send "Y\r"

expect "Reload privilege tables now?"
send "y\r"

expect eof
EOF

errorcheck $? "mysql_secure_installation" >> $logfile

echo "***********************checking login into mysql******************"
mysql  -u root -pExpenseApp@1 -e "exit"
errorcheck $? "mysql login" >> $logfile


echo "***********************Creating database and user for expense tracker application******************"
mysql -u root -p'ExpenseApp@1' <<'EOF'
CREATE DATABASE IF NOT EXISTS transactions;
USE transactions;
CREATE TABLE IF NOT EXISTS transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    amount INT,
    description VARCHAR(255)
);
CREATE USER IF NOT EXISTS 'expense'@'%' IDENTIFIED BY 'ExpenseApp@1';
GRANT ALL ON transactions.* TO 'expense'@'%';
FLUSH PRIVILEGES;
EOF

echo "***********************Checking the created database******************"
mysql  -u root -pExpenseApp@1 -e "show databases;" 
errorcheck $? "show databases" >> $logfile

echo "***********************Checking the created tables******************"
mysql -u root -p'ExpenseApp@1' -e "USE transactions; SHOW TABLES;"
errorcheck $? "show tables" >> $logfile
```