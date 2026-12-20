
## Linters

Ruff: all in one,...

## Enforcement 

- CI
- pre-commit

## Complexity

## Typecheckers

- pyrefly
- ty
- zuban

Use multiple checkers to benefit from their different philosophies and behaviour.

### Typecheckers put the L in SOLID

They can enforce the Liskov substitution model

## Checking for architectural issues

🧹 Dead code - unreachable code you can safely delete
📋 Duplicate code - copy-pasted and structurally similar code worth merging (Type 1-4 clone detection)
🌀 Complexity - functions and executable class suites that are hard to read and test (cyclomatic and cognitive complexity)
🔥 Module and directory hotspots - per-file quality and per-directory complexity rollups for prioritizing refactors
🏗️ Architecture - circular imports, layer rule violations (clean / layered / hexagonal / MVC presets), and auto-detected module communities that reveal how your code is actually structured
🧩 Class design - classes that do too much or depend on too much (CBO coupling, LCOM4 cohesion)


CBO coupling and LCOM4 cohesion metrics surface classes doing too much, or too little, together.
Tarjan's SCC algorithm finds import cycles before they turn into an ImportError at runtime.
Leiden clustering over the import graph shows which modules actually belong together — and which don't.
Cyclomatic complexity per execution scope, with thresholds you tune per project.
APTED tree-edit distance plus LSH catches four clone types: identical, renamed, modified, and semantic.

## Dead Code

https://github.com/albertas/deadcode
https://github.com/jendrikseipp/vulture
https://github.com/Apakottur/unref

## 

- pyscn
- https://github.com/duriantaco/skylos
- https://github.com/mojzis/dermestes
- https://github.com/mm21/docfmt


## Context

- https://github.com/sayak-sarkar/contextlake
- https://github.com/drobbster/agentscaffold


