# continuition ....

* 12-error_logging.sh
```
#! /bin/bash
DATE=$(date +%F)
logfile="/tmp/"$0"-$DATE.log"

userid=$(id -u)
if [ $userid -eq 0 ]; then
    dnf install tree -y >> logfile
    if [ $? = 0 ]; then
        echo "git is installeed successfully"
    else
       echo "git is not installed"
    fi
else
    echo "you are not root user, run the script with root user"
    echo "git is not installed"
fi
```