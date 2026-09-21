Command to disable ssh root login: sudo echo "PermitRootLogin no #disabled" >> sshd_config
Should be run in the etc\ssh directory. Then type "sudo service sshd restart" in order to restart ssh service and apply the changes

Check ssh login attempts with "last -f /var/log/btmp" and/or "journalctl -u sshd". option to add on "grep -i "failed"" to the second command in order to pull just failed login attempts.