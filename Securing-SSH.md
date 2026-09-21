Command to disable ssh root login: sudo echo "PermitRootLogin no #disabled" >> sshd_config
Should be run in the etc\ssh directory. Then type "sudo service sshd restart" in order to restart ssh service and apply the changes

Check ssh login attempts with "last -f /var/log/btmp" and/or "journalctl -u sshd". option to add on "grep -i "failed"" to the second command in order to pull just failed login attempts.

/var/log/btmp is a list of what accounts have been signed into, whether the sign in was on the device or remote, if it was remote what was the ip address, The day of the week, month, day of the month and time frame the user was logged in, and how long they were logged in for.

journalctl -u sshd is a log of ssh operations such as login attempts, password successes and failures, ssh server stops and starts, and time stamps for all activities that includes month, day of the month, and time.