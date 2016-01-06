#iLocatorBridge 

***
iLocatorBridge means to bridge iCloud to OpenHAB for users of iOS devices, which want/need to have an item in OpenHAB, for user presence. 

It needs the [Geopy](https://pypi.python.org/pypi/geopy) library for calculating when the user enters in a specific geofence, and the awesome [pyiCloud](https://github.com/picklepete/pyicloud) library for connecting to iCloud and pulling a current iOS device's location.

***
## ToDo:
1. Implement a mechanism for multiple users

***
## Known Issues:
1. pyiCloud has an issue with persisting cookies for the iCloud connection, so each time the script connects to iCloud, the user receives an email from Apple. iLocatorBridge uses some clever programming to connect only once, then persists the connection, so the user only receives the said email only when he/she starts iLocator.py

***
## Creating a script to start/stop/view status:

* Create a .sh script somewhere on your machine
`nano iLocator.sh`

* Paste the script bellow in it 

```#!/bin/sh
### BEGIN INIT INFO
# Provides:          iLocator
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Start daemon at boot time
# Description:       Enable service provided by daemon.
### END INIT INFO

dir="/home/pi/iLocator"
cmd="python iLocator.py"
user="sudo"

name=`basename $0`
pid_file="/var/run/$name.pid"
stdout_log="/var/log/$name.log"
stderr_log="/var/log/$name.err"

get_pid() {
    cat "$pid_file"
}

is_running() {
    [ -f "$pid_file" ] && ps `get_pid` > /dev/null 2>&1
}

case "$1" in
    start)
    if is_running; then
        echo "Already started"
    else
        echo "Starting $name"
        cd "$dir"
        if [ -z "$user" ]; then
            sudo $cmd >> "$stdout_log" 2>> "$stderr_log" &
        else
            sudo -u "$user" $cmd >> "$stdout_log" 2>> "$stderr_log" &
        fi
        echo $! > "$pid_file"
        if ! is_running; then
            echo "Unable to start, see $stdout_log and $stderr_log"
            exit 1
        fi
    fi
    ;;
    stop)
    if is_running; then
        echo -n "Stopping $name.."
        kill `get_pid`
        for i in {1..10}
        do
            if ! is_running; then
                break
            fi

            echo -n "."
            sleep 1
        done
        echo

        if is_running; then
            echo "Not stopped; may still be shutting down or shutdown may have failed"
            exit 1
        else
            echo "Stopped"
            if [ -f "$pid_file" ]; then
                rm "$pid_file"
            fi
        fi
    else
        echo "Not running"
    fi
    ;;
    restart)
    $0 stop
    if is_running; then
        echo "Unable to stop, will not attempt to start"
        exit 1
    fi
    $0 start
    ;;
    status)
    if is_running; then
        echo "Running"
    else
        echo "Stopped"
        exit 1
    fi
    ;;
    *)
    echo "Usage: $0 {start|stop|restart|status}"
    exit 1
    ;;
esac

exit 0
```

* Edit 'dir=' to reflect the location in which you have iLocatorBridge installed

* Make it executable 
`chmod a+x iLocator.sh`

* 
a. Start it `./iLocator.sh start`
b. Stop it `./iLocator.sh stop`
c. Restart it `./iLocator.sh restart`
d. Check if it's running `./iLocator.sh status`