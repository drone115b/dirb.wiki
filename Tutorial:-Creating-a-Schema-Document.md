# Overview

Perhaps the single most important component of the dirb system is the schema document.  This defines the directory structure and characteristics of its operation.  You should not rush into implementing the schema document.  Just as with designing the schema for a relational database, designing your dirb schema will have a long-lasting impact on the flexibility of the system you set up.

It should be noted that the schema document is not a facility-global configuration.  You will notice that the document is fed into each client (in a compiled form) upon instantiation.  In this way, you can have very many different schemas in your environment -- perhaps a different schema for each project.  However, you should try to design the schemas to be compatible so that your tools operate successfully across different directory structures in your facility.  In this document, you will learn how to do this.

# Important Concepts

Let's look at a simple path:

    /projects/jaws15/asset/vehicle/biggerboat

We might be able to abstract the path a little bit:

    /projects/{show}/asset/{assettype}/{assetname}

where

    show = jaws15
    assettype = vehicle
    assetname = biggerboat

Looking at this, there are parts of the path that don't change.  The "projects" and "asset" parts are _fixed_ because they do not vary.

However, we have identified parts that might change between projects or even within the same project. These are said to be _parameterized._  In our example, there are three parameters: show, assettype and assetname.  These have the values, jaws15, vehicle and biggerboat, respectively.

If it is useful to you to think about your directory structures in this way, then it is very likely that dirb can help you manage those directory structures.

# The Components of the Schema

Let's revisit our example of a simple abstracted path:

    /projects/{show}/asset/{assettype}/{assetname}

A _level_ is defined as one part of the path.  The given path consists of five levels: projects, {show}, asset, {assettype} and {assetname}.  Three of the levels are _parameterized_ because they can vary in value.  These are {show}, {assettype} and {assetname}.

A parameterized level might be constrained to be a member of a limited set.  For example, the assettype parameter might only be allowed to be one of the following values: vehicle, prop, stage, character.  We use the term _collection_ to refer to a strictly-defined set of possible values.  In this case, let's say that we'll define a collection named assettypes, with the values, vehicle, prop, stage, and character.   We'll define the parameterized level, assettype as being constrained to the collection, assettypes.

So far so good.

Now let's think about how this simple path might be used.  As you will see in other tutorials, dirb allows you to search the directory structure to find locations of interest.  Let's say that there's a particular level that we believe will be frequently sought.  We might consider tagging this level with a _bookmark._  The bookmark will make it easier to find the level later.

Be careful about dropping bookmarks everywhere.  A good analogy with relational databases is: you don't want to index every field in the table.  With dirb, you don't want to bookmark every level in the directory structure.  You really need to think about your work flow.  What levels in the directory structure are really important to be able to find quickly?

In our case, let's say that we want the lowest level to have a bookmark.  It's important because we will store all the information for the asset in that directory.  (That information might, in fact, consist of subdirectories that dirb doesn't really need to know about.)  Let's define a bookmark "assetroot" at the assetname level.

Now, think about this: what if the directory structure changes?

Let's say we have an alternative path:

    /assets/{assettype}/{assetname}/{show}

It's still a valid directory structure for storing the kind of information that our earlier directory structure could store.  In this case, if we put an "assetroot" bookmark at the "show" level, then we can still find the directory that contains the information for the asset.

This is the important message: when you're dropping bookmarks into your directory structure, make sure to design for change.  Imagine alternative directory structures to the one your are implementing.  If the bookmark still makes sense in the alternative directory structure, then it's probably good.  If the bookmark does not make sense in an alternative directory structure, then the bookmark might not be appropriate.

Now, let's discuss _attributes._   A level can have one or more attributes, each of which is a key-value piece of data.  Attributes can be specific to a level, or they can be inherited as we travel to lower levels in the structure.  Attributes that stay only at one level are called _local attributes._  Attributes that are passed to lower levels are called _tree attributes._   If a local attribute conflicts with a tree attribute, the local attribute wins.

Bookmarks are good for finding specific levels, but tree attributes are useful for marking entire subtrees for easy identification.   Because attributes can be associated with individual levels, they can do everything that bookmarks can do.  Bookmarks are made available as a convenience, but a "best practice" is to use attributes instead of bookmarks as much as possible.

A dirb schema also has _globals_.  Globals are key-value pairs, like attributes; but globals are not associated with any particular level.  Globals are associated with the directory structure itself.  For example, you might choose to have a "version" global which allows you to track the chronology of your directory structure.  After all, directory structures change over time.  One of the intents of dirb is to allow directory structures to change, within reason, without difficulty.

Dirb also manages permissions and ownership for directories.  As a result, each level can have an optional user, group and permissions specified.  If these are not specified for a level, they are inherited from the parent level.

The last concept to understand is that a dirb directory structure is organized into _rules._  A rule is an ordered sequence of levels.  Again, here is a simple example we keep referring to:

    /projects/{show}/asset/{assettype}/{assetname}

This sequence of five levels can be expressed as one rule.  The dead give-away that only one rule is necessary is that the example can be easily communicated on one line, with three parameterizations.

Rules allow you to think about your directory structures almost as if they were grammars in a computer language.  Rules can defer to other rules to form rich and complex trees of directories.

# Putting It All Together

In your environment, you will probably want your schema documents to live on disk.  You'll likely write a site-specific function to load a schema document from disk and instantiate a client object for your developers to use.  To facilitate flexibility in how you manage schemas in your environment, dirb does not impose a particular file format or convention upon how a schema document is stored.

Technically the schema is a regular python directory structure. When you load the serialized data structure from disk, you'll need to use the dirb.ds.compile_dir_structure() function to prepare it before you pass it to a dirb client constructor.  When you store it, you'll probably want to write it to a common serialization such as YAML or JSON, whichever is best for your environment.

Even though the schema is an ordinary data structure, it still has a strongly defined format.  In this section, we'll take the concepts from the last section and use them to implement a schema document.

Once again, here is a directory structure that we want to encode into a schema document:

    /projects/{show}/asset/{assettype}/{assetname}

For the sake of example, we'll present the schema document in JSON format.

We already established that our schema does not have any globals:

    {
        "globals" : {} 
    }

We needed an assettype collection to define our asset types:

    
    {
        "globals" : {} ,
        "collections" : { "assettype" : ["vehicle", "prop", "stage", "character"] }
    }

And we know that we have one rule with five levels:

    {
        "globals" : {} ,
        "collections" : { "assettypes" : ["vehicle", "prop", "stage", "character"] },
        "rules" : {  
            "ROOT" : [
                [ "FixedLevel", {"name":"projects"} ],
                [ "ParameterizedLevel", {"key":"show"}],
                [ "FixedLevel", {"name":"asset"} ],
                [ "ParameterizedLevel", {"key":"assettype", "collection":"assettypes"}],
                [ "ParameterizedLevel", {"key":"assetname", "bookmarks":["assetroot"]}]
            ]
        }
     }

# More Advanced Features

None of our levels have attributes and we did not discuss specialized permissions, but these can be added to the appropriate dictionaries for the levels in question. Here is an example:

    ['ParameterizedLevel', { "key":'user', 'bookmarks':['workarea'], 'user':'(parameter user)', 'group':'shotdept', 'permissions':'rwxr-x---' }]
                
When this level is created, a user-owner, group-owner and permissions will be set for the directory.  See the wiki page on permissions expressions for more information.

If we had more than one rule, they would be chained together using "BranchLevel" levels.  A FormattedLevel can be used in situations where more than one parameter is used to create a directory name, or in situations where the directory name is some kind of reformatting of the base parameter name.  Here is an example:

    { 
      'collections' : {"department":["animation","lighting"], 'assettype':['veh','chr','set','prp']},
      'rules' : {
        'ROOT' : [
                ['ParameterizedLevel', { "bookmarks":["showroot"], "key":'show'}],
                ['BranchLevel', {"rules":["sequence","asset"]}],
            ],
        'sequence' :[
                ['FormattedLevel', { 'format': "{}x{}", "keys":['sequence','shot'] , 'treeattributes':{'areatype':'shots'}}],
                ['ParameterizedLevel', { "key":'dept', "collection":"department", 'bookmarks':['workarea']}]
            ],
        'asset' : [
                ['FormattedLevel', { 'format': "{}_{}", "keys":['assettype','assetname'] , 'collections':{'assettype':'assettype'}, 'bookmarks':['assetroot'], 'treeattributes':{'areatype':'assets'}}],
                ['ParameterizedLevel', { "key":'dept', "collection":"department", 'bookmarks':['workarea']}]
            ]
        }
    }

In this case, a formatted level is used to create a directory name like 999x010 from parameters with the keys "sequence" and "shot", and with the corresponding values "999" and "010".  Another formatted level is used with the asset subtree, so you could have a directory named "character_bob" with parameters giving "character" as the "assettype" and "bob" as the "assetname".  The format string of this level type uses a syntax that is similar to the syntax used by the python language string-format method.

The branch level at the bottom of the root rule allows for the separate asset subtree and sequence subtree.

For more information about how to do these things, you might look at the dirb.ds module, or you can also refer to examples in the unit tests that are included with the dirb distribution.


