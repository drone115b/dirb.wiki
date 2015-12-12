# Overview

Search expressions are used by the client method search_paths(), and are likely to be frequently used. They are s-expressions which are used to specify which parts of the directory structure should be returned.

Note that it's necessary to separate creation expressions from search expressions because there is some logic that makes sense in the context of search expressions that do not make sense in the context of creation expressions. For example, the "not" function doesn't make sense for creation expressions. As a result, the creation expression operations are a subset of the search expression operations.

# Operations

### (and {expr1} {expr2} ... )
The "and" operation takes two or more argument and returns "true" if all of them are true.

### (attributes ({key1} {value1}) ({key2} {value2}) ... )
The "attributes" operations takes one or more arguments, which are 2-tuples of key-value pairs.
A subtree of the directory structure will be navigated if all of the attributes listed have the corresponding values listed.

### (-attributes ({key1} {value1}) ({key2} {value2}) ... )
The "not attributes" operations takes one or more arguments, which are 2-tuples of key-value pairs.
A subtree of the directory structure will be navigated if the directory either does not have the attribute key specified, or if the value associated with that key does not match the value specified.

### (bookmark {value})
The "bookmark" operations takes one argument, the name of a bookmark.  A subtree of the directory structure will be navigated if it leads toward the bookmark named by the argument.

### (-bookmark {value})
The "not bookmark" operations takes one argument, the name of a bookmark.  A directory level will be rejected if it has a bookmark with the value specified.

### (or {expr1} {expr2} ... )
The "or" operation takes two or more arguments and returns "true" if any of them are true.

### (parameters ({key1} {value1}) ({key2} {value2}) ... )
The "parameters" operation takes one or more arguments, which are 2-tuples of key-value pairs.
The parameters' values will be used for the keys specified.  If a path does not have a particular key, then it will still pass.  If the path has extra parameters beyond those given in the "parameters" operation, it will also pass.  In this way, this operation is very permissive.

### (-parameters ({key1} {value1}) ({key2} {value2}) ... )
The "not parameters" operation takes one or more arguments, which are 2-tuples of key-value pairs.
The parameters' values will be used for the keys specified; if the directory has a key-value pair that matches the specification for the not-parameters operation, then it will be rejected.  If a path does not have a particular key, then it will still pass.  If the path has extra parameters beyond those given in the "parameters" operation, it will also pass.  In this way, this operation is very permissive.

# Glob Syntax

The value arguments for attributes, not-attributes, parameters, not-parameters, bookmark and not-bookmark use a "glob" syntax.  For example, the characters "*" and "?" can be used to specify wildcards.   For example, the expression:

### (parameters (show s*))

Will match any directory that either does not have a "show" parameter, or that has a "show" parameter who's value starts with an 's' character.

You can still give explicit strings to match by not using these wildcard characters.

# Example

### (and (bookmark workarea) (parameters (show diehard)(sequence elevator)(shot dh_503_779)))

This will give the directory which is bookmarked as a "workarea" and where the parameter "show" has the value "diehard", the parameter "sequence" has the value "elevator" and the parameter "shot" has the value "dh_503_779".  Unlike creation expressions, only the leaf directory is returned by this search expression.  If the bookmark had not been specified, then an entire sub-tree will probably be listed.
