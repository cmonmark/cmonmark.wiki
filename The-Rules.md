This page tries to formulate the basic rules of CommonMark without going into the details of individual block and inline elements.

* the input is a sequence of Unicode code points, which are called "characters" (en/decoding is not part of the spec, but "a conforming parser may be limited to a certain encoding")

* the input is split into "lines" (but is this normative)?

* awkward handling of tabs (http://spec.commonmark.org/0.27/#tabs), should be removed

* `U+0000` must be replaced by `U+FFFD` (but when exactly?)

* a document is a sequence of blocks (http://spec.commonmark.org/0.27/#blocks-and-inlines)

  * "container" and "leaf" blocks (probably unnecessary until a AST is formalized)