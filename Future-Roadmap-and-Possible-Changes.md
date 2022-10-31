The changes described in this document do no not yet reflect on any agreed upon changes or plans for future ASDF versions. Instead, it documents possible changes that the ASDF developers have been discussing making in the future to improve ASDF.

Possible file format changes
----
- Store block index as binary object (to speed up parsing of files with a large number of blocks)
- Use block offsets relative to start of blocks (instead of start of file)
- Store asdf metadata (history, extensions, etc) in a separate yaml document to free up namespace for user tree keys
- Change all http uris to asdf to avoid user confusion