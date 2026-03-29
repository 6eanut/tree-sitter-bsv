# tree-sitter-bsv

Bluespec SystemVerilog (BSV) grammar for [tree-sitter](https://tree-sitter.github.io/tree-sitter/).

## 1. Project Overview

`tree-sitter-bsv` provides a BSV grammar for building incremental parsers, syntax highlighting, navigation, and static analysis tools.

- Grammar file: `grammar.js`
- Parser generator output: `src/parser.c` + `src/tree_sitter/`
- Bindings: C, Node.js, Python, Go, Rust, Swift (see `bindings/`)

## 2. Key Features

- Full BSV syntax coverage (core constructs, types, expressions, modules, guards, etc.)
- Can build native and WebAssembly parser (`tree-sitter build --wasm`)
- Ready-made bindings:
  - Node.js (`bindings/node`)
  - Python (`bindings/python`) - includes tests at `bindings/python/tests/test_binding.py`
  - Go (`bindings/go`)
  - Rust (`bindings/rust`)
  - Swift (`bindings/swift`)
- Fits Tree-sitter ecosystem (editor plugins, LSP, formatters, syntax highlighting)

## 3. Installation & Usage

### 3.1 Node.js

```bash
npm install
npm test
```

Or with `tree-sitter` CLI:

```bash
tree-sitter generate
node-gyp-build
```

### 3.2 Python

```bash
pip install -e .
python -m pytest bindings/python/tests/test_binding.py
```

### 3.3 Quick example (JavaScript)

```js
const Parser = require('tree-sitter');
const BSV = require('tree-sitter-bsv');

const parser = new Parser();
parser.setLanguage(BSV);
const tree = parser.parse('module mkFoo {};');
console.log(tree.rootNode.toString());
```

## 4. Development & Debugging

- Edit grammar: `grammar.js`
- Generate C parser:
  - `tree-sitter generate`
  - `tree-sitter test` (auto-loads `test/corpus`)
- Build bindings:
  - Node: `npm test`
  - Python: `python setup.py build`

## 5. Project Structure

- `grammar.js`: Tree-sitter grammar definition
- `src/`: generated parser C source
- `bindings/`: multi-language bindings
- `test/corpus/`: test corpus samples (`smoke.bsv`)
- `docs/`: development log (`LOG.md`)

## 6. License

MIT License

## 7. Contributing

Contribution steps:

1. Fork this repo
2. Add/update tests (`test/corpus`)
3. Modify `grammar.js`
4. Run `npm test` and `python -m pytest`
5. Submit a PR


