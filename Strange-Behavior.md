## List items allow different number of leading spaces

http://spec.commonmark.org/0.27/#example-271 allows at least 4 spaces, the reference implementation seems to allow arbitrary many in a similar case.

However, http://spec.commonmark.org/0.27/#example-199 doesn't allow 4 spaces.

The difference may be that one is in the beginning of a list and the other one not, but the spec could be clearer about that.

The whole problem goes away if arbitrary spaces are always allowed (as they should be).

## Different parts of an inline link have different precedence rules

### Regarding backticks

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

See also: Backtick inside "(...)" part of an inline link: https://github.com/jgm/CommonMark/issues/439

```
a`bc`de`fg`h

[text](a`b)c`de`fg`h
```

http://spec.commonmark.org/dingus/?text=a%60bc%60de%60fg%60h%0A%0A%5Btext%5D(a%60b)c%60de%60fg%60h

http://johnmacfarlane.net/babelmark2/?normalize=1&text=a%60bc%60de%60fg%60h%0A%0A%5Btext%5D(a%60b)c%60de%60fg%60h

### Regarding autolinks

https://github.com/jgm/CommonMark/issues/472

```
[autolink wins: <http://auto](link).com>

[autolink wins](<http://autolink).com>

[autolink wins: <http://](autolink>.com)

[autolink loses](link_destination "<http://autolink.com>")

[autolink is "absorbed" by inline link](<http://autolink.com>)

link inside link?
[<http://example.com/autolink> text](http://example.com)
```

http://johnmacfarlane.net/babelmark2/?normalize=1&text=%5Bautolink+wins%3A+%3Chttp%3A%2F%2Fauto%5D(link).com%3E%0A%0A%5Bautolink+wins%5D(%3Chttp%3A%2F%2Fautolink).com%3E%0A%0A%5Bautolink+wins%3A+%3Chttp%3A%2F%2F%5D(autolink%3E.com)%0A%0A%5Bautolink+loses%5D(link_destination+%22%3Chttp%3A%2F%2Fautolink.com%3E%22)%0A%0A%5Bautolink+is+%22absorbed%22+by+inline+link%5D(%3Chttp%3A%2F%2Fautolink.com%3E)%0A%0Alink+inside+link%3F%0A%5B%3Chttp%3A%2F%2Fexample.com%2Fautolink%3E+text%5D(http%3A%2F%2Fexample.com)

### Regarding HTML inlines

    [text](<b>)bold?</b>

    <b>[text</b>](link)

    <b>[text](</b>)

## Link destination and link title

Inconsistent escape handling in link/autolink destinations: https://github.com/jgm/CommonMark/issues/445

Backslash escapes inside link destinations: https://talk.commonmark.org/t/backslash-escapes-inside-link-destinations/2312

## Link vs Image

Precedence of link within link: https://github.com/jgm/CommonMark/issues/193

## Link with and without angle bracket

```
[a](<b)c

[a](<b)c>

[a](<b)c>)
```

<http://spec.commonmark.org/dingus/?text=%5Ba%5D(%3Cb)c%0A%0A%5Ba%5D(%3Cb)c%3E%0A%0A%5Ba%5D(%3Cb)c%3E)>

## Optionality of link destination and link title in inline link

According to spec 0.27, both are optional.
However, if only one of them is present, most implementation require it to be the link destination.

http://johnmacfarlane.net/babelmark2/?normalize=1&text=%5Btext%5D(%22ti(tle%22)

## Is a list reference definition a structural element or not?

https://talk.commonmark.org/t/is-the-link-reference-definition-behavior-under-specified/1218

e.g.: are those two leading blanks?

```
- [label]: url


  text
```

markdig and markdown-it are probably right:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=-+%5Blabel%5D%3A+url%0A%0A%0A++text

e.g.: is this list tight or loose?

```
- [label]: url

  text
```

Here, MD4C and markdown-it make more sense: http://johnmacfarlane.net/babelmark2/?normalize=1&text=-+%5Blabel%5D%3A+url%0A%0A++text