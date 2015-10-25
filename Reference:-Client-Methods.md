# Overview

Clients are the main interface to dirb services.  There are two client classes, LocalClient and RemoteClient.  RemoteClient is a strict superset of LocalClient functionality.  These are both available from the dirb.client module.

The RemoteClient requires that a server be up and running for services beyond those offered by the LocalClient.

# PathTraversalContext

PathTraveralContext objects are frequently used to store information about paths.  A number of client methods return objects of this type.

If pathctx is a PathTraversalContext object, its fields can be accessed as properties, such as pathctx.path.

Here is a description of PathTraversalContext fields:

* attribute : a dictionary giving the attributes associated with this directory level
* bookmarks : a list of bookmarks associated with this directory level
* collections : a dictionary indicating which parameters have values constrained to collections.
* group : permissions, the group of the directory (as indicated by the schema, not by what is on disk.)
* parameters : a dictionary giving the names and values of the parameterization to this path.
* path : a file system path to this directory
* permissions : the access permissions (as indicated by the schema, not by what is on disk.)
* user : permissions, the owner of the directory (as indicated by the schema, not by the actual ownership on disk.)

# LocalClient

### LocalClient( compileddoc, startingpath )
Constructor for the LocalClient object.
* compileddoc: a dirb schema, which has been compiled with a call to dirb.ds.compile_dir_structure().
* startingpath: the root directory under which the managed directory structure is located.

### depict_paths( createexpr )
Returns a list of PathTraveralContext objects that match the given creation expression.
Paths don't necessarily exist on the file system, the file system is not referenced.
This is useful in simulating creation operations.
See also search_paths().
See also reference wiki page on creation expressions.

### get_bookmark_names()
Returns all the names of bookmarks in the schema document

### get_bookmark_parameters( bookmark )
Returns the parameters required to find the bookmark, a list of dictionaries.  
Each dictionary is an alternative set of parameters required to find the bookmark.
The key is the parameter name and the value determines which, if any, collection the parameter is associated with.

### get_collection( collectionname )
Given a collection name, returns the set of possible values

### get_collection_names()
Returns all the names of collections in the schema document

### get_frontier_contexts( targetpath )
Given an existing path, returns the 'next' parameter to be defined, 
as well as the paths to which that parameter leads.
This method is most useful for for UI development, where you 
might depict the directory structure as a tree and only expose
the next level in the tree as the user unfolds it in a widget.
Returns a dictionary where the key is the parameter name, 
and the value is the list of directories associated with that parameter.

### get_global( attrname )
Returns a value from the globals dictionary, given a key

### get_global_names()
Returns the globals dictionary

### get_path_context( targetpath )
Returns the path traversal context for the given path. 
Path may be real or depicted.  Will reject invalid paths. 
Will accept paths deeper than what the structure knows about,
giving the deepest context it can.

### get_rule_names()
Returns all the names of rules in the schema document

### search_paths( searchexpr )
Primary interface for searching directory structures.
Returns a list of PathTraveralContext objects that match
the given search expression.
Returns only paths that exist on the file system.
See also depict_paths().
See also reference wiki page on search expressions.


# RemoteClient

RemoteClients have all the methods of the LocalClient, but add additional methods that require the services of the server.  The permissions on the server are strict, so if a user does not have permissions to run a particular function, then it their requests to execute the function will be denied.

### create_paths( createexpr )
Returns a list of PathTraveralContext objects, one for each path that was created from the given creation expression.
See also depict_paths().
See also reference wiki page on creation expressions.

### shutdown_server()
Shuts down all the dirb servers in the cluster.



      