# Overview

Perhaps the single most important component of the dirb system is the schema document.  This defines the directory structure and characteristics of its operation.  You should not rush into implementing the schema document.  Just as with designing the schema for a relational database, designing your dirb schema will have a long-lasting impact on the flexibility of the system you set up.

It should be noted that the schema document is not a facility-global configuration.  You will notice that the document is fed into each client (in a compiled form) upon instantiation.  In this way, you can have very many different schemas in your environment -- perhaps a different schema for each project.  However, you should try to design the schemas to be compatible so that your tools operate successfully across different directory structures in your facility.


# What is in a Schema

# More on Bookmarks

# Examples & Best Practices

This document is a work in progress.
