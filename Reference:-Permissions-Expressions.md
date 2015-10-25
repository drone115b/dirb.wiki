# Overview

Permission expressions are used as part of the directory structure schema to specify the permissions for a directory level.  You'll find that they remind you of the line returned by an "ls -l" in most shells, so they should be familiar to developers reading the schema document.

The expression consists of three parts, one for the user, one for the group and one for others.  Each of the three sections again consist of three characters, one for the read flag status, one for the write flag status and one for the executable permissions.

For example, "rwx------" is an expression that assigns read, write and executable permissions to the user.  Everyone else has all permissions restricted.

Another example: "rwxr-x---" again assigns read, write and executable permissions to the user owning the directory.  In this case, members of the group under which the directory is listed have the ability to read from the directory and execute from the directory.  Users that don't own the directory and are not in the group of the directory cannot read, write or execute from the directory.
