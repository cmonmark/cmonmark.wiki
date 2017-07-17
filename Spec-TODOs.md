Are breaking changes allowed?

https://talk.commonmark.org/t/how-is-it-decided-if-a-breaking-change-with-existing-markdown-implementations-is-acceptable/2179

https://talk.commonmark.org/t/tables-in-pure-markdown/81/42

## Simplify

The *normative* part should be as short as possible.

One should be able to implement a conforming parser during reading the normative part *in a single pass*.

https://talk.commonmark.org/t/is-the-spec-too-big/1967

## Separate Normative From Non-Normative Text

Normative text should use links the formal definitions like "character" and "space".

The normative part should be as short as possible.

## "Readers Perspective" vs "Writers Perspective"

https://github.com/jgm/CommonMark/issues/460#issuecomment-293720107

https://talk.commonmark.org/t/consider-rewriting-the-spec-in-a-non-declarative-style/571

## Allow Extensions

https://github.com/jgm/cmark/issues/100

https://github.com/jgm/cmark/pull/123

## Move Stuff From Core to Extensions

... and probably the other way round, too?

https://talk.commonmark.org/t/what-changed-in-commonmark/

### Core Stuff That Should/Could Be An Extension

* fenced code blocks
  * https://talk.commonmark.org/t/tables-vs-fenced-code-blocks-when-is-something-common/411
* HTML (block and inline)
  * https://talk.commonmark.org/t/make-commonmark-safe-by-default/1265
* alternative hard break syntax (`\` before line break)
  * https://talk.commonmark.org/t/get-rid-of-two-spaces-to-indicate-explicit-linebreak-in-favor-of-backslash/

### Extensions that should be Core

* strike-through
  * https://talk.commonmark.org/t/strikeout-threw-out-strikethrough-strikes-out-throughout/820

* sub/super script? https://talk.commonmark.org/t/why-there-is-no-syntax-for-subscript-and-supscript/586

## Handling of Tabs

http://spec.commonmark.org/0.27/#tabs

Tabs should not be allowed for indentation.

Compatibility with old Markdown documents might require a separate conversion step that converts tabs to spaces.

https://talk.commonmark.org/t/a-handful-of-small-spec-issues/109

https://github.com/jgm/CommonMark/issues/464

https://talk.commonmark.org/t/tab-expansion-with-indented-code/2442

https://talk.commonmark.org/t/tab-related-issues/1831

https://github.com/jgm/CommonMark/issues/386

https://github.com/jgm/CommonMark/issues/476#issuecomment-304476887

https://talk.commonmark.org/t/atx-heading-issue-with-tabs/2448

https://talk.commonmark.org/t/proposed-change-in-tab-handling/1219

Pug (just like Python) doesn't allow mixing tabs and spaces: https://github.com/pugjs/pug/issues/280  
but CommonMark cannot produce errors, so this isn't an option

## Precedence Rules

Should be simplified and clarified.

https://github.com/cmonmark/cmonmark/wiki/Strange-Behavior#different-parts-of-an-inline-link-have-different-precedence-rules

Backtick inside "(...)" part of an inline link: https://github.com/jgm/CommonMark/issues/439

Precedence of link within link: https://github.com/jgm/CommonMark/issues/193

Precedence rules of inline marks: https://github.com/jgm/CommonMark/issues/438

## Generalize HTML block start and end conditions

HTML blocks (http://spec.commonmark.org/0.27/#html-blocks) start with a line that meets a "start condition" and end with a line that meets a matching "end condition" (or at the end of the container).

Start and end conditions may be on the same line.

All block elements should work like this.

The end condition may also be defined in a way to match the line *after* the last line in the block (most commonly, a blank line will be an end condition but it will not be part of the block but discarded instead).

In fact, that's already used in HTML block rules 6 and 7:

> End condition: line is followed by a blank line.

## Block indentation

The zero-to-three spaces rule should be removed (or rather made non-normative).
There is no need to restrict the indentation of *closing* fences!

````
<-- the line starts here
   ```
   code
    ```
^^^^ 4 spaces indentation
````

Sticking to this rule just obscures the reason why it is there (because indented code has higher precedence).

http://johnmacfarlane.net/babelmark2/?normalize=1&text=%60%60%60%0Acode%0A++++%60%60%60

Example 105 would have to be changed: http://spec.commonmark.org/0.27/#example-105

Embracing precedence and allowing arbitrary indentation would mean that constructs that may interrupt paragraphs can now be actually indented arbitrarily, but only when they actually interrupt a paragraph, e.g.

```
some text
    > quote
    > quote
```

http://johnmacfarlane.net/babelmark2/?normalize=1&text=some+text%0A++++%3E+quote%0A++++%3E+quote

This is actually closer to `Markdown.pl`!

Same example with fenced code block:

````
some text
    ```
    code
    ```
````

http://johnmacfarlane.net/babelmark2/?normalize=1&text=some+text%0A++++%60%60%60%0A++++code%0A++++%60%60%60

For comparison, the same situation with 3 spaces for indentation:

http://johnmacfarlane.net/babelmark2/?normalize=1&text=some+text%0A+++%60%60%60%0A+++code%0A+++%60%60%60

Most implementation currently consider this an *inline code span* instead of a *code block*!

Link reference definitions already do it right!

```
[a]: x
        [b]: y
[a] and [b]
```

http://spec.commonmark.org/dingus/?text=%5Ba%5D%3A%20x%0A%20%20%20%20%20%20%20%20%5Bb%5D%3A%20y%0A%0A%5Ba%5D%20and%20%5Bb%5D%0A

# CJK support

https://talk.commonmark.org/t/support-for-full-width-formatting-characters/2517/1