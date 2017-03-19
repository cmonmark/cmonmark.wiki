Are breaking changes allowed?
https://talk.commonmark.org/t/how-is-it-decided-if-a-breaking-change-with-existing-markdown-implementations-is-acceptable/2179

## Simplify

The *normative* part should be as short as possible.

One should be able to implement a conforming parser during reading the normative part *in a single pass*.

## Separate Normative From Non-Normative Text

Normative text should use links the formal definitions like "character" and "space".

The normative part should be as short as possible.

## Handling of Tabs

http://spec.commonmark.org/0.27/#tabs

Tabs should not be allowed for indentation.

Compatibility with old Markdown documents might require a separate conversion step that converts tabs to spaces.

## Precedence Rules

Should be simplified and clarified.

https://github.com/cmonmark/cmonmark/wiki/Strange-Behavior#different-parts-of-an-inline-link-have-different-precedence-rules

Backtick inside "(...)" part of an inline link: https://github.com/jgm/CommonMark/issues/439

Precedence of link within link: https://github.com/jgm/CommonMark/issues/193

Precedence rules of inline marks: https://github.com/jgm/CommonMark/issues/438