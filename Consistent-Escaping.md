Different methods for escaping can be used in different contexts, that can be confusing ...

### Types of escaping

**Backslash-escaped punctuation:**

Works nearly everywhere, except in code spans and ...?

Should it work in link titles?

Should it work in link destinations?

**Entity references and numeric character references:**

Work nearly everywhere, except ...

**pointy brackets around link destinations:**

Pointy brackets allow spaces in link destinations

**URL encoding in link destinations:**

This is probably not a Markdown/CommonMark feature, but it can be used in practice.

### Areas where some types of escaping works

**Code blocks and code spans:**

No escaping is possible within.
The opening backtick of a code span can be backslash-escaped.
An empty line cannot occur in a code span.

**Info strings of fenced code blocks:**

...

**Link destinations:**

...

**Link titles:**

Single or double quotes or parentheses are is required for link titles, but within them most characters are allowed.