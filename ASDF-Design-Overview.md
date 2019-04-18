This page provides a high-level summary of the current design of the `asdf` package. It is intended to serve as a guide for future maintainers.

Any ASDF implementation must be responsible for many aspects of parsing and creating ASDF files. When reading files, the following high-level actions must occur:

* Find and verify ASDF-specific header information
* Parse YAML tree
* Find and load core schema
* Validate the YAML content using available schemas
* Resolve schema references
* Find and parse the block index if it exists
* Find block segment if it exists
* Parse block headers and load blocks on request
* Properly handle and close all IO resources (including memory maps) when no longer needed

## File Parsing

`asdf` uses the `generic_io` submodule to provide an abstraction layer for various IO resources (e.g. file on disk, network resource, IO stream, etc.). Files are opened using the `generic_io.get_file` method, from which is returned a `GenericFile` instance. This object can then be used to read the contents of the file, which is returned as a `bytes` object.

`asdf` checks for the presence of the header magic value at the beginning of the file. If this can't be found, then parsing is aborted. It also attempts to determine the file format version based on the header comment lines. It then looks for the beginning of the YAML content. It parses this content and creates the tree (more details on this in the next section). After parsing the YAML content, `asdf` looks to see whether any binary data blocks are present, and whether a block index is present. It does not load the data blocks yet, however.

## YAML Parsing


