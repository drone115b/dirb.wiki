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

Once you have a client object, you might conduct a search operation, using the search_paths() function.  There are a couple interesting things to note.  

First, search_paths() takes as an argument a search expression. This is a specialized s-expression which implements the predicates you need to filter paths and return the ones that you're interested in.  Please refer to the reference wiki page on search expressions for more information.

Second, search_paths() returns a PathTraversalContext object.  This object has fields such as "path" and "bookmarks" which further help to describe the location you've found.  The PathTraversalContext class is defined in the dirb.ds module, and you can look there for more information.  PathTraversalContext objects are used elsewhere as well, because they are a nice way to communicate all the various details of a path in the directory structure.

Please see the reference wiki pages for more detail about the operations exposed through client methods.

