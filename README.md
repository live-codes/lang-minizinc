# @live-codes/lang-minizinc [![NPM version](https://img.shields.io/npm/v/@live-codes/lang-minizinc.svg)](https://www.npmjs.org/package/@live-codes/lang-minizinc)

This package implements [MiniZinc](https://minizinc.dev/) language support for the
[CodeMirror](https://codemirror.net/) code editor, based on [MiniZinc playground](https://github.com/MiniZinc/minizinc-playground/tree/develop/src/lang).

The [project page](https://codemirror.net/) has more information, a
number of [examples](https://codemirror.net/examples/) and the
[documentation](https://codemirror.net/docs/).

This code is released under an
[MIT license](https://github.com/live-codes/lang-minizinc/tree/main/LICENSE).

We aim to be an inclusive, welcoming community. To make that explicit,
we have a [code of
conduct](http://contributor-covenant.org/version/1/1/0/) that applies
to communication around the project.

## Usage

```javascript
import { EditorView, basicSetup } from "codemirror";
import { MiniZinc } from "@live-codes/lang-minizinc";

const code = `
include "all_different.mzn";

int: n = 8;
array [1..n] of var 1..n: q; % queen in column i is in row q[i]

constraint all_different(q);                      % distinct rows
constraint all_different([q[i] + i | i in 1..n]); % distinct diagonals
constraint all_different([q[i] - i | i in 1..n]); % upwards+downwards
`;

const view = new EditorView({
  parent: document.body,
  doc: code,
  extensions: [basicSetup, MiniZinc()],
});
```

## API Reference

<dl>
<dt id="user-content-minizinc">
  <code><strong><a href="#user-content-minizinc">MiniZinc</a></strong>() → <a href="https://codemirror.net/docs/ref#language.LanguageSupport">LanguageSupport</a></code></dt>

<dd><p>Language support for MiniZinc.</p>
</dd>
<dt id="user-content-minizinclanguage">
  <code><strong><a href="#user-content-minizinclanguage">MiniZincLanguage</a></strong>: <a href="https://codemirror.net/docs/ref#language.LRLanguage">LRLanguage</a></code></dt>

<dd><p>A language provider for MiniZinc with highlighting and indentation information.</p>
</dd>
</dl>
