# Special variables: 
* $0 - scritpname
* $1 , $2 ... - positional arguments
* $0 - All arguments
* $# - Number of arguments
* $? - Exit status of last command

* 8-special-variables.sh
```
#! /bin/bash
person1=$1
person2=$2
echo "$person1 : Hi $person2 , How are you ?"
echo "$person2 : Hi $person1 , I'm good . How about you ? "
echo "$person1 : Thanks for aksing . I'm good too."
echo "status of last command: $?"
echo "all arguments: $@"
echo "script name: $0"
echo "no of arguments: $#"

# DRY - Do not repeat yourself 
# arguments  
# syntax : person1=$1 , person2=$2
# Pass the value to the argument while running script : ./4-arguments.sh Elonmusk trumph 
```

# Operators :

### Arthimetic operators:
* "+"  : adding two numbers
* "-"  : subtracting two numbers
* "*"  : multipling two numbers
* /  : divide two numbers
* %  : raminder of two numbers when divided

### Numeric Operations:
* -eq  : Equal
* -ne  : Not equal
* -lt  : Lessthan 
* -le  : Less than or equal 
* -gt  : greater than 
* -ge  : greaterthan or equal 

### String comparisons:
* = or ==   # eqaul
* !=        # not equal
* -z        # empty string
* -n        # nonempty string

### File operators:
* -e   # file exists
* -f   # regular file 
* -d   # Directory exists 
* -r   # Redable
* -w   # Writable
* -x   # Excutable


# conditions:

* checking whether a number is greater than 100

```
number=50
condition: check whether it is > 100 = 50 > 100
condition true : the number is greater than hundred 
condition false : the number is less than hundred
```

* if 
```
if [condition]; then
    echo "it is true block"
else
    echo "it is false block"
fi

```
* 9-conditions.sh

```
#! /bin/bash
echo "This check whether a number greater than 100"
echo "Enter your number: "
read Number
if [ $Number > 100 ]; then
    echo "$Number is greater than 100"
else 
    echo "$Number is less than 100"
fi
```

* 10-conditions.sh 
    * file exists:
```

#! /bin/bash
path="/d/Devops/Devops/DevSecopsWithAWS-26S1/shell-script-files/1-helloworld1.sh"
# abosulte path  = full path - D:\Devops\Devops\DevSecopsWithAWS-26S1\shell-script-files\1-helloworld.sh
# relative path  = from your position what is your filepath - 1-helloworld.sh

if [ -e $path ]; then
    echo "$path exists" 
else 
    echo "$path doesnot found"
fi
```

## Error checking :
* 11-error_checking.sh
```
#! /bin/bash
path="/d/Devops/Devops/DevSecopsWithAWS-26S1/shell-script-files/1-helloworld.sh"
# abosulte path  = full path - D:\Devops\Devops\DevSecopsWithAWS-26S1\shell-script-files\1-helloworld.sh
# relative path  = from your position what is your filepath - 1-helloworld.sh

if [ -e $path ]; then
    echo "$path exists" 
    if [ $? = 0 ]; then
        echo "The previous step is successfull"
    else 
        echo "The previous step is not sucessfull"
    fi
else 
    echo "$path doesnot found"
    if [ $? = 0 ]; then
        echo "The previous step is successfull"
    else 
        echo "The previous step is not sucessfull"
    fi
fi
```

## Redirects 
* echo "Testing redirect" >/>> filename

```
> - overwrite the content in the file 
>> - append the content to the file 
```

## Error_checking and logging :
* 12-error_logging.sh
```
#! /bin/bash
DATE=$(date +%F)
logfile="/tmp/"$0"-$DATE.log"

userid=$(id -u)
if [ $userid -eq 197609 ]; then
#    apt-get install git -y >> logfile
    winget install git -y >> logfile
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
* NOTE : The above script wont , need to run it on RHEL server in AWS