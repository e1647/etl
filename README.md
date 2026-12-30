etl
===

'E' Template Library (etl) is a collection of data structures and iterators.
It is written using e templates, and can be parametrized by most data types.

One of the goals of etl is to overcome existing limitations of regular/keyed list.
That's why the API is similar to list API, however is not 100% plug and play:
- access by index uses method syntax, not []
- many iterative pseudo-methods are not implemented, TBD for SN 14.2 using new syntax

For details look open etl_edoc/index.html in a web browser.

Changes in this fork
--------------------

- Added `PACKAGE_README.txt`.
- The files in `e/` import each other relative to their own folder, so `etl`
  works when the folder above it is in `SPECMAN_PATH`.
