# Overview

Programmers will most frequently use dirb services through one of the client objects.  For your convenience, you can import the dirb.client module to put the client classes into the scope of your python script.  To specialize dirb for your environment, it might be most convenient for you to write a module which implements a function to instance a client class with the correct settings for your environment.  This will make it more convenient for developers working in your environment to instance clients with the correct settings.

If you never need dirb to create directories in your environment, then you can exclusively use the LocalClient class.  However, if you need to create directories, then you will need to set up a server and use the RemoteClient class to access it.  The RemoteClient objects will not access the server unless necessary, so it is perfectly safe to use the RemoteClient class even for read-only operations.  It is a strict superset of the LocalClient class.

The LocalClient constructor needs the schema document in its compiled form, and the starting path under which the directory structure that you want to manage is rooted.

    import dirb.client
    import dirb.ds
    import mydirbwrappers # this is something you write to specialize to your own environment
    lclient = dirb.client.LocalClient( 
        dirb.ds.compile_dir_structure( mydirbwrappers.get_schema() ),
        mydirbwrappers.get_dirb_root() 
    )

The RemoteClient class constructor also requires a configuration dictionary.  You can look in the dirb.conf module to get an idea of what options you should set.

    import dirb.client
    import dirb.ds
    import mydirbwrappers # this is something you write to specialize to your own environment
    rclient = dirb.client.RemoteClient( 
        mydirbwrappers.get_config(),
        dirb.ds.compile_dir_structure( mydirbwrappers.get_schema() ),
        mydirbwrappers.get_dirb_root()
    )


This document is a work in progress.

