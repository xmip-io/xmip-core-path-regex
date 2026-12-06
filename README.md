# xmip-core-path-regex

Regular-expression path technology: the first match or a named group of a
pattern reads from a text Stream and a match writes into it, linear time, no
document built, for promote, demote, route and process. A technology of
[xmip-core-path](https://github.com/xmip-io/xmip-core-path).

An expression is a pattern in the `regex` crate's syntax, followed where
wanted by `#name` to pick a named group: `(?<id>[A-Z]\d+)#id`. A read yields
the first match as text: the named group where one is given, else the first
capture group where the pattern has one, else the whole match. A write
replaces that span, and a pattern that matches nothing is refused.

`RegexLanguage` is the `PathLanguage` for the language `regex`: a pattern
compiles once, and a read scans the Stream's own text, decoded once and
never copied; `Pattern` is also the one extraction the `regex` route
technology makes.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
