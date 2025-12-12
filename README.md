
# EC2 Instance Control Script

A command-line tool to **start, stop, reboot, and check the status** of EC2 instances using AWS CLI.
Designed for cloud engineers to automate routine EC2 operations with logging and multi-instance support.

---

## Features

* Start, stop, reboot, and check status of EC2 instances
* Supports multiple instance IDs at once
* Default instance ID for quick commands
* Logs all actions to `ec2-actions.log`
* Waits for start/stop operations to complete
* Color-coded terminal feedback for easy readability
* Help menu for quick usage reference

---

## **Requirements**

* AWS CLI installed and configured (`aws configure`)
* IAM user with EC2 permissions
* Git Bash, Linux, or macOS terminal

---

## **Setup**

1. Clone the repository or download the script.
2. Make the script executable:

```bash
chmod +x ec2-control.sh
```

3. Edit the script to set your default instance ID:

```bash
DEFAULT_INSTANCE_ID="i-02a479ec51c3bfb81"
```

---

## **Usage Examples**

* **Start default instance:**

```bash
./ec2-control.sh start
```

* **Stop a specific instance:**

```bash
./ec2-control.sh stop i-02a479ec51c3bfb81
```

* **Reboot multiple instances:**

```bash
./ec2-control.sh reboot i-02a479ec51c3bfb81 i-0abcdef1234567890
```

* **Check status of an instance:**

```bash
./ec2-control.sh status
```

* **Display help menu:**

```bash
./ec2-control.sh
```

---

## **Logging**

All actions are saved in `ec2-actions.log`:

```
2025-12-12_20-14-03 - START i-02a479ec51c3bfb81 - SUCCESS
2025-12-12_20-16-22 - STATUS i-02a479ec51c3bfb81 - running - Exit Code: 0
```

---

## **Full Script: `ec2-control.sh`**

```bash
#!/bin/bash
# ec2-control.sh
# Professional EC2 Instance Control Script
# Author: Haneef Olajobi

# === CONFIG ===
DEFAULT_INSTANCE_ID="i-02a479ec51c3bfb81"
LOG_FILE="./ec2-actions.log"

# === COLORS FOR TERMINAL OUTPUT ===
GREEN='\033[0;32m'
RED='\033[0;31m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# === HELP MENU ===
show_help() {
    echo "Usage: $0 {start|stop|reboot|status} [instance-id1 instance-id2 ...]"
    echo ""
    echo "Example:"
    echo "  $0 start" 
    echo "  $0 stop i-02a479ec51c3bfb81"
    echo "  $0 status"
}

# === ARGUMENT CHECK ===
if [ $# -lt 1 ]; then
    show_help
    exit 1
fi

ACTION=$1
shift   # Move arguments left so $@ contains only instance IDs

# Use default instance if none provided
if [ $# -eq 0 ]; then
    INSTANCES=($DEFAULT_INSTANCE_ID)
else
    INSTANCES=("$@")
fi

TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")

# === PERFORM ACTION ON EACH INSTANCE ===
for INSTANCE_ID in "${INSTANCES[@]}"; do

    case $ACTION in

        start)
            echo -e "${YELLOW}Starting instance $INSTANCE_ID...${NC}"
            aws ec2 start-instances --instance-ids $INSTANCE_ID
            aws ec2 wait instance-running --instance-ids $INSTANCE_ID
            STATUS=$?
            if [ $STATUS -eq 0 ]; then
                echo "$TIMESTAMP - START $INSTANCE_ID - SUCCESS" >> $LOG_FILE
                echo -e "${GREEN}✓ Instance $INSTANCE_ID started successfully${NC}"
            else
                echo "$TIMESTAMP - START $INSTANCE_ID - FAILURE" >> $LOG_FILE
                echo -e "${RED}✗ Failed to start instance $INSTANCE_ID${NC}"
            fi
            ;;

        stop)
            echo -e "${YELLOW}Stopping instance $INSTANCE_ID...${NC}"
            aws ec2 stop-instances --instance-ids $INSTANCE_ID
            aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID
            STATUS=$?
            if [ $STATUS -eq 0 ]; then
                echo "$TIMESTAMP - STOP $INSTANCE_ID - SUCCESS" >> $LOG_FILE
                echo -e "${GREEN}✓ Instance $INSTANCE_ID stopped successfully${NC}"
            else
                echo "$TIMESTAMP - STOP $INSTANCE_ID - FAILURE" >> $LOG_FILE
                echo -e "${RED}✗ Failed to stop instance $INSTANCE_ID${NC}"
            fi
            ;;

        reboot)
            echo -e "${YELLOW}Rebooting instance $INSTANCE_ID...${NC}"
            aws ec2 reboot-instances --instance-ids $INSTANCE_ID
            STATUS=$?
            if [ $STATUS -eq 0 ]; then
                echo "$TIMESTAMP - REBOOT $INSTANCE_ID - SUCCESS" >> $LOG_FILE
                echo -e "${GREEN}✓ Instance $INSTANCE_ID rebooted successfully${NC}"
            else
                echo "$TIMESTAMP - REBOOT $INSTANCE_ID - FAILURE" >> $LOG_FILE
                echo -e "${RED}✗ Failed to reboot instance $INSTANCE_ID${NC}"
            fi
            ;;

        status)
            echo -e "${YELLOW}Checking status of $INSTANCE_ID...${NC}"
            STATE=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
                --query "Reservations[*].Instances[*].State.Name" \
                --output text)
            STATUS=$?
            echo "$TIMESTAMP - STATUS $INSTANCE_ID - $STATE - Exit Code: $STATUS" >> $LOG_FILE
            echo -e "${GREEN}Instance $INSTANCE_ID is currently: $STATE${NC}"
            ;;

        *)
            echo -e "${RED}Unknown action: $ACTION${NC}"
            show_help
            exit 1
            ;;
    esac
