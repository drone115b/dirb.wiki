# Overview

Creation expressions are used by the client methods create_paths() and depict_paths().  They are s-expressions which are used to specify new areas of the directory structure to be represented.

Note that it's necessary to separate creation expressions from search expressions because there is some logic that makes sense in the context of search expressions that do not make sense in the context of creation expressions.  For example, the "not" function doesn't make sense for creation expressions.  As a result, the creation expression operations are a subset of the search expression operations.

# Operations

### (and {expr1} {expr2} ... )
The "and" operation takes two or more argument and returns "true" if all of them are true.

### (attributes ({key1} {value1}) ({key2} {value2}) ... )
The "attributes" operations takes one or more arguments, which are 2-tuples of key-value pairs.
A subtree of the directory structure will be navigated if all of the attributes listed have the corresponding values listed.

### (bookmark {value})
The "bookmark" operations takes one argument, the name of a bookmark.  A subtree of the directory structure will be navigated if it leads toward the bookmark named by the argument.

### (or {expr1} {expr2} ... )
The "or" operation takes two or more arguments and returns "true" if any of them are true.

### (parameters ({key1} {value1}) ({key2} {value2}) ... )
The "parameters" operation takes one or more arguments, which are 2-tuples of key-value pairs.
The parameters' values will be used for the keys specified.

# Examples

### (and (bookmark workarea) (parameters (show diehard)(sequence elevator)(shot dh_503_779)))

This will give the directory, and all ancestor directories, which is bookmarked as a "workarea" and where the parameter "show" has the value "diehard", the parameter "sequence" has the value "elevator" and the parameter "shot" has the value "dh_503_779".

### (parameters (show diehard)(sequence elevator)(shot dh_503_779))

This is similar to the last example, but the difference might be surprising to some.  This will match all the directories which are parameterized by any of the keys: show, sequence, shot.  So, for example, if there is a directory level that is parameterized only by the key "show", it will be matched.  An expression like this can be used to build large sub-trees at the root of the directory structure.  Use bookmarks or attributes to be more surgical about what gets built.