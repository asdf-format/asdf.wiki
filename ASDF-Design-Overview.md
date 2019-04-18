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
