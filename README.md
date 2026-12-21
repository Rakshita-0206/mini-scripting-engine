# 🛠️ SPEEK: a Mini Scripting Language in Java

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-orange?style=flat-square)

**SPEEK** is a small, English-like scripting language that I'm building from scratch in Java to learn how interpreters work: source text → tokens → abstract syntax tree → execution.

## 📖 What SPEEK looks like

```text
let score be 10
let bonus be score * 2 + 5
say "Total:"
say score + bonus

repeat 3 times
    say "SPEEK!"
```

| Statement | Syntax |
|---|---|
| Variable | `let <name> be <expression>` |
| Print | `say <expression>` |
| Condition | `if <expr> is greater than <expr> then` |
| Loop | `repeat <number> times` |
| Expressions | numbers, strings, variables, `+ - * /` with correct precedence |

## ⚙️ How it's built

| Stage | Status | Files |
|---|---|---|
| **Tokenizer**: turns source text into tokens (keywords, numbers, strings, identifiers, operators, newlines) | ✅ Done | `src/project/tokenizer/` |
| **Parser**: recursive-descent parser that builds an AST, with operator precedence (`parseExpression → parseTerm → parsePrimary`) | ✅ Done | `src/project/parser/` |
| **AST nodes**: `NumberNode`, `StringNode`, `VariableNode`, `BinaryOpNode` | ✅ Done | `src/project/parser/` |
| **Interpreter**: walks the AST and runs each instruction | 🚧 In progress | `src/project/interpreter/` |

The design uses OOP throughout: every expression implements a common `Expression` interface, and each statement type (assign, print, if, repeat) is its own instruction class.

## 🧠 What I learned

- How a lexer handles multi-word keywords like `is greater than`
- Writing a recursive-descent parser and encoding operator precedence in the grammar
- Representing programs as trees so they can be evaluated later

## 🗺️ Roadmap

- [ ] Instruction classes + tree-walking interpreter
- [ ] `less than` / equality comparisons
- [ ] Error messages with line numbers
- [ ] `Main` that runs a `.speek` file

---

**Rakshita K Biradar** · B.Tech CS, Sitare University · [GitHub](https://github.com/Rakshita-0206) · [LinkedIn](https://www.linkedin.com/in/rakshita-k-biradar-a218ab324)
