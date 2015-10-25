# Overview

Directory levels in dirb schemas can have permissions and ownership specified.  When specifying the group or user-owner of a particular level, you can optionally use attribute expressions to reference other data structures to set those values.

There are three functions supported, 


    (attribute <key>)
    Returns the attribute value associated with the key for this directory level.

    (env <key>)
    Returns the environment variable value associated with the environment variable listed.

    (parameter <key>)
    Returns the parameter value associated with the key for this directory level.

For example, here is a line of JSON from a dirb schema:

    ['ParameterizedLevel', { "key":'user', 'bookmarks':['workarea'], 'user':'(parameter user)', 'group':'shotdept', 'permissions':'rwxr-x---' }]
                
The directory is parameterized by the key, "user".  It could have a value such as "stevejobs".

The permissions on the directory are set, so that the the user-owner of the directory is the same as the value for the parameter "user".  So, in this case, dirb will attempt to set the permissions on the directory so that user "stevejobs" has read and write permissions. Members of the "shotdept" group will be able to read from the directory, but all others will have no access privileges.

Of course, you do not need to use an attribute expression to set the user or group.  You can use a plain string instead.
