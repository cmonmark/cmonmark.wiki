## Different parts of an inline link have different precedence rules

Backticks normally trump all other inline markup:

`` `[`a](b) ``

http://johnmacfarlane.net/babelmark2/?normalize=1&text=%60%5B%60a%5D(b)

Same for `` [a`](`b) `` and `` [a`](b)` ``. More or less all implementations agree on that.

However, if only the parenthesized part of the inline link is affected, the link wins!

`` [a](b`)` ``

http://johnmacfarlane.net/babelmark2/?normalize=1&text=%5Ba%5D(b%60)%60

`Markdown.pl` is obviously broken, most other implementations make the link win, only those seem to let the backtick win:

    PHP Markdown 1.0.2
    Python-Markdown 2.6.5
    MD4C 0.2.2
    s9e\TextFormatter (Fatdown/PHP)
