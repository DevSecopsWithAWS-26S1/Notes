# Continuation

## Error checking and logging

The script below checks whether the user is `root` before installing `tree`.

It also creates a dated log file in `/tmp` and redirects the package-manager output to that file.

```bash
#!/bin/bash

DATE=$(date +%F)
LOG_FILE="/tmp/$0-$DATE.log"

USER_ID=$(id -u)

if [ "$USER_ID" -eq 0 ]; then
    dnf install tree -y >> "$LOG_FILE"

    if [ $? -eq 0 ]; then
        echo "Tree is installed successfully"
    else
        echo "Tree is not installed"
    fi
else
    echo "You are not the root user. Run the script as the root user."
    echo "Tree is not installed"
fi
```

`$?` contains the exit status of the previous command:

- `0` means success.
- Any non-zero value means failure.

## Multiple conditions

Use `elif` when a script needs to check more than two conditions.

```bash
if [ condition_1 ]; then
    # Runs when condition_1 is true
elif [ condition_2 ]; then
    # Runs when condition_1 is false and condition_2 is true
elif [ condition_3 ]; then
    # Runs when condition_1 and condition_2 are false and condition_3 is true
else
    # Runs when all conditions are false
fi
```

The conditions are checked from top to bottom. Bash runs only the first matching block.

## Loops

A loop repeats a block of code.

For example, without a loop we would need to write every `echo` command separately:

```bash
#!/bin/bash

echo "1"
echo "2"
echo "3"
# ...
echo "10"
```

That repetition is not practical. A `for` loop performs the same work with less code.

### `for` loop syntax

```bash
for variable in value1 value2 value3; do
    echo "$variable"
done
```

Print the numbers from `1` to `10`:

```bash
#!/bin/bash

for i in {1..10}; do
    echo "$i"
done
```

In this example:

- `i` is the loop variable.
- `{1..10}` creates the sequence `1 2 3 ... 10`.
- `echo "$i"` runs once for each value.

## Assignment

Create a shell script that:

1. Searches for files older than 10 days.
2. Deletes those files.
3. Checks for errors.
4. Writes timestamped log information.

Hint: use the `find` command.

Example of a timestamp:

```bash
DATE=$(date +%F)
TIME=$(date +%T)

echo "Started at $DATE $TIME"
```

## Functions

A function stores reusable code so it does not need to be repeated.

### Function syntax

```bash
function_name() {
    # Commands
}
```

Call the function by writing its name:

```bash
function_name
```

### Error-checking function

This function receives two values:

- `$1` is the exit status of the previous command.
- `$2` is the software name.

```bash
error_check() {
    if [ "$1" -eq 0 ]; then
        echo "$2 is installed successfully"
    else
        echo "$2 is not installed"
    fi
}
```

### Complete example

`16-functions.sh`:

```bash
#!/bin/bash

DATE=$(date +%F)
LOG_FILE="/tmp/$0-$DATE.log"

error_check() {
    if [ "$1" -eq 0 ]; then
        echo "$2 is installed successfully"
    else
        echo "$2 is not installed"
    fi
}

USER_ID=$(id -u)

if [ "$USER_ID" -eq 0 ]; then
    dnf install tree -y >> "$LOG_FILE"
    error_check $? tree >> "$LOG_FILE"
else
    echo "You are not the root user. Run the script as the root user."
    echo "Tree is not installed"
fi
```

When `error_check $? tree` runs:

- `$1` receives the exit status from `dnf install`.
- `$2` receives `tree`.

## AMI: Amazon Machine Image

An Amazon Machine Image (AMI) is a template used to create EC2 instances. It can contain the operating system, software, configuration, and applications.

EC2 instances created from the same AMI get the same initial setup.

### User data

User data runs commands when an EC2 instance is being created.

It is commonly used to:

- Install software.
- Configure services.
- Download application files.
- Start applications.
