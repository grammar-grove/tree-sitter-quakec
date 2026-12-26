# tree-sitter-quakec

[![CI](https://github.com/grammar-grove/tree-sitter-quakec/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-quakec/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for QuakeC, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [vkazanov/tree-sitter-quakec](https://github.com/vkazanov/tree-sitter-quakec). Upstream's history holds the
Quake re-release game source under the GPL, so it is not carried over: this repository starts with fresh history, and
the corpus tests are our own.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- FTEQCC extensions are only partly supported: no `#include`, `#pragma` or `#if`, no hexadecimal literals, shifts,
  `if not`, `for (;;)` or assignment to an array element.
- A lone `;` is accepted inside a block and after a definition, but `if (x) ;` is an error.
- A function body missing a `;` can be read as an array literal instead of being reported.
- `if`, `else`, `switch`, `case` and `default` are not highlighted.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
