This page tries to formulate the basic rules of CommonMark without going into the details of individual block and inline elements.

* the input is a sequence of Unicode code points, which are called "characters" (en/decoding is not part of the spec, but "a conforming parser may be limited to a certain encoding")

* the input is split into "lines" (the spec isn't too explicit about that)

* awkward handling of tabs (http://spec.commonmark.org/0.27/#tabs), should be removed

* `U+0000` must be replaced by `U+FFFD` (but when exactly? before parsing any blocks?)

* a document is a sequence of blocks (http://spec.commonmark.org/0.27/#blocks-and-inlines)

  * "container" and "leaf" blocks (probably unnecessary definitions until an AST is formalized)

  * (this is currently not specified) The lines are processed top to bottom
    * For each "unclaimed" line it is checked (in order of block precedence) if it can start a block
    * The following lines cannot be "peeked"
    * If successful, the end of the block is determined, if not, the yet unclaimed line is checked for the next type of block (in order of block precedence).
    * If successful, a new sequence of lines can appear for nested parsing (same rules as top-level block parsing)

  * precedence between blocks is not clearly specified
    * all rules that mention "0-3 spaces of indentation", imply that they have lower priority than "indented code" blocks

  * *every* block can be indented by any number of spaces
    * the "indented code" block just happens to have a high priority

  * important features "can interrupt a paragraph" and "allows lazy continuation"

  * unmatched lines are collected
    * they can be "claimed" after the fact (e.g. setext headings)
    * if a blank line is reached, all leftover lines form a "paragraph"
      * except there's yet another detail: link definitions