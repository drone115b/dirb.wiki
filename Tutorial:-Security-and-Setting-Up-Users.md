# Overview

There are some services that dirb's LocalClient class can provide.  If, however, you need the more advanced capabilities of the RemoteClient; then you will need to set up a server and consider what access privileges you wish to grant to users. Security is important because there may be server functions that you do not want everyone to be able to perform.

This tutorial will describe how user authentication works and will enable you to set this up correctly for your operating environment.

If you have not read the tutorial on setting up the server, you should probably read that first.

# How It Works

For each user, there is a shared secret between the user and the server.  In implementation, this shared secret is a file of random bits that have read permissions only for the user.  The file needs to be in a directory accessible by both, the server and all machines upon which clients might run.

When the client makes a call to the server, the server first issues a nonce.  This is used to hash the shared secret when it is passed to the server.  The server uses the nonce and the hashed secret to verify the identity of the user.  If anything goes wrong, then the request for the function call is denied.

Also, during this process, a file is accessed which contains instructions limiting certain server methods to certain users.  If the authenticated user is not allowed to run the function requested, then the call is denied.

As a result, the security of the system is as good as the security on the files that store the access permissions and the shared secrets.

# What You Need to Do

You need to create a directory on a shared file system visible to the servers and the clients.  In your environment, point the environment variable DIRB_AUTHPATH to that directory.

In that directory, create a json file: _dirb_methods.json. 

The file should be in the form:

    {
      <method> : { "groups" : [<group0>, <group1>], "users" : [<user0>, <user1>] },
      <method> : { "groups" : [<group0>, <group1>], "users" : [<user0>, <user1>] }
    }

For example, the _dirb_methods.json file containing:

    { "shutdown_server" : { "groups" : ["sys","root"], "users" : ["mpatel"] }}

will only allow callers to shut down the server cluster (with the "shutdown_server" function on the servers) if they are a member of the sys or root groups, or if their username is mpatel.  If the _dirb_methods.json file were empty then any user would be allowed to run any function.

Change permissions on the _dirb_methods.json file, so that it is only writeable by root.  If you change this file in the future, while the system is live; it might take as long as 15 minutes for the changes to be reread by all the clients and servers.  See the DIRBSERVER_PERMISSIONS_EXPIRY configuration variable from the dirb.conf module.

Shared secrets are also stored in the directory pointed to by DIRB_AUTHPATH.  For each user, there will be a {username}.bin file containing random bits.  If you wish to create these files for your users, you may; otherwise the directory will be populated automatically as users attempt to access the server for the first time.  Because of this, the directory pointed to by DIRB_AUTHPATH needs to be writeable.

If you do choose to create or manipulate any {username}.bin file, be sure to leave it such that it is only readable and writeable by the user it represents.
