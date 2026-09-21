useradd username - adds user

groupadd groupname - adds a new group to the system

usermod -aG groupname username - adds a user to a group

chgrp groupname /directory - changes the group applied to a directory

chmod g[operator][options] /directory - add permissions that a group assigned to a directory has. Operators: + adds specified options, - removes specified options. Options: r for read, w for write, and x for execute.

chmod o[operator][options] /directory - remove permissions from the other category for a specified directory. Operators: + adds specified options, - removes specified options. Options: r for read, w for write, and x for execute.

chown username filename - changes the own of the file to the specified user.