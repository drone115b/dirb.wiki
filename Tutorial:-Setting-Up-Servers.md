# Overview

If the LocalClient class performs all the operations you require, then you do not need to set up any servers.  However, if you require services offered by the RemoteClient class, then you will need to set up servers in your environment.

At the current time, the server has been tested on linux, using python 2.7 and python 3.4.  Other operating systems are not recommended for the server.  You may have success running the servers on linux while the clients execute on hosts running other operating systems.

The server is an XML-RPC server; however, this is served through the WSGI interface.

# What You Need to Do

First, collect one or more linux servers and decide upon a port over which you want to serve.  I recommend port 8084.  The load on these servers is probably not going to be very high, so the best reason for setting up more than one server is for redundancy, not for load balancing.

Second, introduce an environment variable which points to these servers, DIRB_SERVERS.  This will need to be in the environment for both, servers and clients.

For example, the following line of bash correctly points to two servers, server01 and server02, serving over port 8084:

    % export DIRB_SERVERS="http://server01:8084,http://server02:8084"

Depending on your network environment, you might need to specify the full domain name of the server.  In some cases, you might choose to use the IP address instead of the hostname.

Next, you need to download and install a WSGI server over which the application will run.  I recommend the [CherryPy WSGI server](http://docs.cherrypy.org/en/latest/advanced.html#host-a-foreign-wsgi-application-in-cherrypy).  Here is [download](http://svn.cherrypy.org/trunk/cherrypy/wsgiserver/) link.  It is a multi-threaded WSGI server written entirely in python.  It is very easy to use and to install.

Next, you will need to create a startup script.  Some administrators might choose to run this script from the init.d so the server will begin when the machine boots up.  The server should run as root user.

Here is an example of a startup script:

    #!/usr/bin/env python2.7
    # > python2.7 required for recent additions to module os

    import dirb.server
    import dirb.conf

    import os
    import socket

    import wsgiserver # CherryPy WSGI server
    import wsgi_xmlrpc # xmlrpc to wsgi adapter included in the dirb distribution

    config = dirb.conf.get_default_server_config()
    config['DIRB_AUTHPATH'] = '/tmp' # you would never actually do this, this is just an example.

    if __name__ == "__main__" :
        url = "http://%s:8084" % socket.getfqdn()
        server, port = url.rsplit(':',1)
        if server.startswith('http://'):
            server = server[7:]
        if server.startswith('https://'):
            server = server[8:]

        xmlrpc_app = dirb.server.ServerApp(url, config)
        wsgi_app = wsgi_xmlrpc.WSGIXMLRPCApplication(instance=xmlrpc_app)
        wsgi_server = wsgiserver.CherryPyWSGIServer( (server, int(port)), wsgi_app, server_name=server)

        print('Starting server (%s:%s)' % (server,port))

        xmlrpc_app.set_shutdown_callable(wsgi_server.stop)
        wsgi_server.start()

You may configure the server, either using environment variables, or by setting arguments in the configuration dictionary in the startup script.  For a full list of options, it is best to check the dirb.conf module.

All the servers can be shut down by a single call to the shutdown_servers() function through the RemoteClient class.  You might wish to write a convenience script for doing this that is only executable by root or system administrators.   There are other security considerations: please read the tutorial on setting up security for your server.

