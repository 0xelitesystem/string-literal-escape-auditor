# String Literal Escape Auditor

Paste one string literal with its quotes and see it evaluated under six escape grammars at once, per source span, with the disagreements marked.

**Live demo:** https://0xelitesystem.github.io/string-literal-escape-auditor/

This is the decode direction. It takes a source literal and evaluates its escape sequences into characters. Three sibling tools ask a related question about other shapes, and it is worth saying plainly how they differ. [unicode-codepoint-breakdown](https://github.com/0xelitesystem/unicode-codepoint-breakdown) emits the JavaScript, HTML and CSS escape **forms** for a character, which is the encode direction, and it operates on text that has already been decoded, so it cannot take a source literal at all. [json-precision-auditor](https://github.com/0xelitesystem/json-precision-auditor) asks the identical question about **number** literals: which literals change value when a parser reads them, including the ones that re-print byte for byte identical to what you pasted. [yaml-type-coercion-auditor](https://github.com/0xelitesystem/yaml-type-coercion-auditor) asks it about **YAML scalars**: which scalars resolve to a different type, or a different value, depending on which parser reads the file.

## Use

1. Open the page. It loads already showing a worked example, clearly labelled as an example, so you can see what the tool does before typing anything.
2. Paste a string literal exactly as it appears in source, including the surrounding quote characters. The paste is taken verbatim as plain text; nothing is decoded, normalised or trimmed on the way in.
3. Read the disagreement matrix. One row per source span, one column per grammar, six columns for five hosts because PowerShell and POSIX shell share a host slot and do not always agree, and a row is labelled **hosts disagree** in text, not only by shading, whenever the columns do not all produce the same result.
4. Read the per host tables underneath. Each item carries its source span, its source positions, the resulting code points and exactly one verdict: identity passthrough, silently transformed, diagnostic emitted, or parse error. Python's named escape gets a fifth marker, out of scope, which is a decision by this tool rather than a host verdict.
5. Press **Run self test** to check the grammar tables against values recorded from real interpreters, in your own browser, before you trust any answer on the page.

There is no such thing as invalid input here. Any byte sequence is a legitimate question, and a host refusing it is a result rather than a failure of the page. Unmatched quotes, embedded newlines and inputs with no backslash at all are all evaluated and reported, with an advisory rather than a form error. Input is capped at 20,000 characters so a whole-file paste cannot freeze the tab.

## Why this exists

A syntax check is not an evaluation, and the escapes that change a value in silence outnumber the ones that raise.

The worked example on the page is one 21 byte literal: a double quote, `C:\Users\bin\Name\3`, a double quote. Nineteen characters of content. Four language families read those same bytes four different ways, and no single interpreter can print that matrix:

| Host | Result |
| --- | --- |
| JavaScript, strict mode or ES module | refuses the literal, legacy octal escape |
| JavaScript, sloppy mode or CommonJS script | accepts it, 15 code points, two of them invisible control characters, no diagnostic of any kind |
| JSON, RFC 8259 | refuses it, bad escaped character at source position 4, counting the opening quotation mark as position 0 |
| Python 3.14.7 | refuses it, truncated `\UXXXXXXXX` escape |
| PowerShell and POSIX shell | 19 characters, every backslash intact |

The page's own summary line reads five distinct outcomes across six columns on that input, not four, because it counts each refusal by the reason the host gives for it and the three refusals are three different refusals. Four is the count of language families that disagree; five is the count of results.

The load bearing part is the sloppy JavaScript row. `\U` evaluates to U+0055 and `\N` to U+004E through the ECMA-262 **NonEscapeCharacter** production, with the backslash dropped and no warning at all; `\b` becomes U+0008; `\3` becomes U+0003. The value is `C:Users` U+0008 `inName` U+0003, and a syntax checker reports that file as fine. That is the whole thesis: passing a syntax check is not evidence that a literal means what it reads as. This is the failure mode that appears whenever a generator writes source code through a quoting boundary that halves backslashes, and the reason it survives review is that the damaged program still compiles.

You can reproduce the whole thing in two commands, with no tool at all. Write the same literal into a `.cjs` file and into a `.mjs` file, then ask node to check the syntax of each:

```
node --check s.cjs   # exit 0
node --check m.mjs   # exit 1, Octal escape sequences are not allowed in strict mode
```

The script form passes the syntax check. Its string is `C:Users` U+0008 `inName` U+0003. The module form fails, and it fails only because `\3` happens to be an illegal octal escape there; change that one character and the module passes too, still holding a path that points nowhere. Write the file with something that preserves backslashes, not through a shell heredoc, or you will reproduce the bug instead of the receipt.

A REPL is not a substitute, either. A REPL prints the rendered string, in which U+0008 is invisible on screen and `C:UsersName` reads as a typo rather than as a grammar result. What you actually need is the per character verdict, the split between silent and loud, and the disagreement across hosts, and a REPL prints none of the three.

Everything here runs offline in one file with no dependencies, no telemetry and no account. MIT licensed, so you can read the grammar tables and disagree with them.

## The Python column, and the one row with a shelf life

Python is not a gentler JavaScript. On this tool's own example, Python **refuses the literal outright** where sloppy JavaScript silently accepts it, and it refuses for a different reason than JSON does. The column implements three verdict classes, not two, and they must not be collapsed:

- **Hard SyntaxError** when a recognized escape prefix has a missing or malformed operand. `\U` consumes exactly 8 hex digits, `\u` exactly 4, `\x` exactly 2, and `\N` requires a following brace. Anything short of that is a compile time error, and the tool reproduces the real message shape, including the reported position range.
- **Silent transform** for recognized escapes. `\b` gives U+0008 and `\3` gives U+0003, because octal is legal in Python where a JavaScript module refuses it.
- **Warn and retain** only for a genuinely unrecognized escape, meaning a backslash before a character outside `{N u U x 0-7}` and outside `{newline \ ' " a b f n r t v}`. Those keep their backslash, so the value is two characters wide, and the interpreter emits a SyntaxWarning.

The Python column carries the version stamp **Python 3.14.7, behavior verified 2026-09-09** because it is the single row in the table with a decay mechanism. The interpreter's own warning text reads "Such sequences will not work in the future," and the language reference records the stated direction: unrecognized escape sequences produce a SyntaxWarning today and will raise a SyntaxError in a future Python version. The other five columns cite frozen specifications and carry no version stamp.

## Named escapes are out of scope, deliberately

Python's `\N{NAME}` escape is **detected and reported as out of scope**, with no attempted resolution and no partial table. A well formed `\N{...}` prints "named escape, out of scope, requires the Unicode character name database" and does not attempt to resolve the name. A malformed `\N`, one with no following brace, is still a hard error the tool reports, because that is a grammar fact rather than a database lookup. Only successful name resolution is out of scope.

The reason is size. The name database in the `unicodedata` module of the Python install used here, version 16.0.0, holds **148,853 named code points**. Serialised at a minimal name plus space plus uppercase hex code point encoding, comma separated, that is **4,852,621 bytes, about 4.63 MB** of UTF-8. It cannot live inside one `index.html`, and it is versioned by a third party rather than by this repo. Recompute both numbers yourself:

```
python -c "import unicodedata as u; n=[(c,u.name(chr(c),'')) for c in range(0x110000)]; n=[x for x in n if x[1]]; e=','.join(m+' '+format(c,'X') for c,m in n); print(u.unidata_version, len(n), len(e.encode('utf-8')))"
```

Shipping a trimmed subset table instead would be worse than refusing, because a subset gives a confident wrong answer on every name it happens not to carry.

## How this was verified

Behaviour was reimplemented from the published specifications listed on the page. No code is reproduced here. The specifications are ECMA-262 clause 12.9.4 String Literals including the legacy octal productions, [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) section 7 which is also STD 90, the [Python language reference](https://docs.python.org/3/reference/lexical_analysis.html#escape-sequences) on escape sequences, [about_Special_Characters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_special_characters) for PowerShell, and section 2.2.3 Double-Quotes of the [Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html). The ECMA-262 lexical grammar page is at [tc39.es](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html#sec-literals-string-literals).

One check backs the tables, and it runs in your browser:

- **The in page self test.** Press the button. It runs **181 assertions** across 29 fixtures and six columns, comparing the tables against values recorded from real interpreters, and it always includes one **positive control**, an assertion written to fail on purpose. A run that reports the control as passing, or does not show it at all, means the self test stopped early and nothing on the page should be trusted. A healthy run is 180 passed, 0 failed, 1 control failed as designed. The page also re-checks the worked example against its recorded values on every load and raises a visible banner if any column has drifted.

Accessibility was verified by arithmetic rather than by rendering: every text token against every background token, in both themes, whether or not the page currently paints that pair. The computed ratios are recorded in a comment block at the top of `index.html`. The lowest number anywhere in either theme is 5.26 to 1, against a 4.5 to 1 requirement.

This project is independent and unaffiliated with any of the vendors, standards bodies or projects named here or on the page. Naming them is description, not endorsement.

## Privacy

Everything runs in your browser. There is no network call of any kind: no analytics, no telemetry, no external font, no external script, no upload. Whatever you paste stays on your machine, which matters because a string literal pulled out of real source often carries a path, a host name or a secret. No interpreter is invoked on your input either, so nothing you paste can execute.

## Run locally

```
git clone https://github.com/0xelitesystem/string-literal-escape-auditor.git
cd string-literal-escape-auditor
```

Then open `index.html` in a browser. It works straight from `file://`. If you would rather serve it:

```
python -m http.server 8000
```

and open http://localhost:8000.

## Build

There is no build. It is one self contained `index.html` with inline CSS and inline JavaScript, no framework, no bundler, no package manifest and no dependencies. Edit the file and reload the page.

## License

MIT. Copyright (c) 2026 RBL Industries LLC. See [LICENSE](LICENSE).

## Related

- [json-precision-auditor](https://github.com/0xelitesystem/json-precision-auditor) the same question about number literals
- [yaml-type-coercion-auditor](https://github.com/0xelitesystem/yaml-type-coercion-auditor) the same question about YAML scalars
- [unicode-codepoint-breakdown](https://github.com/0xelitesystem/unicode-codepoint-breakdown) the encode direction, on text that is already decoded

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).
