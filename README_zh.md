# tree-sitter-bsv

Bluespec SystemVerilog (BSV) 的 tree-sitter 语法定义。

## 1. 项目简介

`tree-sitter-bsv` 提供了 BSV 的语法定义，可用于构建增量解析器、代码高亮、跳转、静态分析等工具。

- 语法文件：`grammar.js`
- 语法生成器输出：`src/parser.c` + `src/tree_sitter/`
- 语言绑定：C、Node.js、Python、Go、Rust、Swift（见 `bindings/`）

## 2. 主要特性

- 完整支持 Bluespec SystemVerilog 语法（核心结构、类型、表达式、模块、guard 语句等）
- 可生成本地二进制及 WebAssembly（`tree-sitter build --wasm`）
- 现成绑定：
  - Node.js (`bindings/node`)
  - Python (`bindings/python`) - 包含测试 `bindings/python/tests/test_binding.py`
  - Go (`bindings/go`)
  - Rust (`bindings/rust`)
  - Swift (`bindings/swift`)
- 适配 Tree-sitter 生态（编辑器插件、LSP、代码格式化、语法高亮）

## 3. 安装与使用

### Node.js

```bash
npm install
npm test
```

或：

```bash
tree-sitter generate
node-gyp-build
```

### Python

```bash
pip install -e .
python -m pytest bindings/python/tests/test_binding.py
```

### JavaScript 基础示例

```js
const Parser = require('tree-sitter');
const BSV = require('tree-sitter-bsv');

const parser = new Parser();
parser.setLanguage(BSV);
const tree = parser.parse('module mkFoo {};');
console.log(tree.rootNode.toString());
```

## 4. 开发与调试

- 语法文件编辑：`grammar.js`
- 生成 C 代码：`tree-sitter generate`、`tree-sitter test`
- 绑定编译：Node `npm test`，Python `python setup.py build`

## 5. 目录结构

- `grammar.js`：语法定义
- `src/`：解析器 C 源文件（生成）
- `bindings/`：语言绑定
- `test/corpus/`：测试用例样本
- `docs/`：项目日志

## 6. 许可证

MIT

## 7. 贡献

1. Fork 仓库
2. 新增/更新测试（`test/corpus`）
3. 修改 `grammar.js`
4. 运行 `npm test` 与 `python -m pytest`
5. 提交 PR
