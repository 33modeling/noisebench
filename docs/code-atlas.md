# noisebench · Code and operations

[README](../README.md) · [SVG](./code-atlas.svg) · [Git `cdaf62e096`](https://github.com/33modeling/noisebench/tree/cdaf62e096a487bd44a19cf7afdc5df7ab46e954)

Selected 13 of 13 candidate files. Links open that exact revision. This is a static analysis.

![noisebench · Source evidence](./code-atlas.svg)

## 01 · Data flow

Each site is independent. Follow the calls to check whether they share the same data.

- **Input** · `parse_args` [`src/noisebench/cli.py:99`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L99) · `read_text` [`src/noisebench/normalize.py:104`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/normalize.py#L104)
- **Process** · `json.loads` [`src/noisebench/cli.py:33`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L33) · `json.loads` [`src/noisebench/normalize.py:104`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/normalize.py#L104)
- **Storage** · `write_text` [`src/noisebench/audit.py:127`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py#L127) · `write_text` [`src/noisebench/example_report.py:323`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/example_report.py#L323)
- **Output** · `print` [`src/noisebench/cli.py:106`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L106) · `write_text` [`src/noisebench/audit.py:127`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py#L127)

## 02 · Call sequence

[`src/noisebench/cli.py:97`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L97) · `main` · Call sites

1. [`build_parser:98`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L98)
2. [`parse_args:99`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L99)
3. [`resolve:100`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L100)
4. [`find_project_root:100`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L100)
5. [`names:103`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L103)
6. [`download_datasets:105`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L105)

Listed in source order. Branches, nesting and asynchronous calls can change runtime order.

## 03 · Change impact

Inspect direct dependents and reachable tests before editing. Totals include transitive dependents.

- **[`src/noisebench/io.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/io.py)** · Dependents 8 · [`src/noisebench/audit.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py), [`src/noisebench/download.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/download.py), [`src/noisebench/example_report.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/example_report.py), [`src/noisebench/normalize.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/normalize.py) …
  - Tests · [`tests/test_pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py)
- **[`src/noisebench/catalog.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/catalog.py)** · Dependents 5 · [`src/noisebench/audit.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py), [`src/noisebench/cli.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py), [`src/noisebench/download.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/download.py), [`src/noisebench/normalize.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/normalize.py)
- **[`src/noisebench/operators.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/operators.py)** · Dependents 6 · [`src/noisebench/cli.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py), [`src/noisebench/example_report.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/example_report.py), [`src/noisebench/pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/pipeline.py), [`tests/test_operators.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_operators.py)
  - Tests · [`tests/test_operators.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_operators.py), [`tests/test_pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py)
- **[`src/noisebench/pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/pipeline.py)** · Dependents 3 · [`src/noisebench/cli.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py), [`tests/test_pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py)
  - Tests · [`tests/test_pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py)
- **[`src/noisebench/cli.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py)** · Dependents 1 · [`src/noisebench/__main__.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/__main__.py)

## 04 · Architecture

The [structure map](./code-structure.svg) locates modules and declarations.

- **Network** · `urlopen` [`src/noisebench/download.py:43`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/download.py#L43)

- [`src/noisebench/cli.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py) → imports [`src/noisebench/audit.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py) · imports [`src/noisebench/download.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/download.py) · imports [`src/noisebench/pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/pipeline.py)
- [`src/noisebench/__main__.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/__main__.py) → imports [`src/noisebench/cli.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py)
- [`src/noisebench/audit.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py) → imports [`src/noisebench/catalog.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/catalog.py)
- [`main:97`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L97) → calls [`build_parser:39`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L39) · calls [`find_project_root:18`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L18) · calls [`_direct_config:79`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/cli.py#L79)

## 05 · Repository references

No displayable direct references in sampled code, configuration or README.

## 06 · Storage and schema

No CREATE TABLE declarations found in scope. An ORM or external database may still exist.

- **Storage** · `write_text` [`src/noisebench/audit.py:127`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py#L127) · `write_text` [`src/noisebench/example_report.py:323`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/example_report.py#L323)

## 07 · Build and release

Declaration order by file. Verify deployment status in the remote run history.

- [`pyproject.toml`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/pyproject.toml) · [`pyproject.toml:1`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/pyproject.toml#L1)

## 08 · Keeping this map current

The owner’s local updater checks new default branch commits and refreshes diagrams when inputs change. Manual edits to managed sections or a branch change stop automatic publication.

## 09 · Test evidence

2 candidate test files · 3 files directly referenced from tests. Static references do not measure execution or coverage.

Line coverage unknown. No usable coverage-summary.json at the root or in coverage/.

[`tests/test_operators.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_operators.py), [`tests/test_pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py)

- [`tests/test_pipeline.py:9`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py#L9) → [`src/noisebench/io.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/io.py)
- [`tests/test_pipeline.py:10`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_pipeline.py#L10) → [`src/noisebench/pipeline.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/pipeline.py)
- [`tests/test_operators.py:10`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/tests/test_operators.py#L10) → [`src/noisebench/operators.py`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/operators.py)

## 10 · Maintenance review

0 reference cycles (strongly connected groups) · 0 byte-identical file groups of at least 1 KiB.

Of 94 named Python and JS/TS functions, 1 exceed 80 lines and 5 score above 15. The heuristic adds conditionals, loops, exception branches and logical expressions to a starting value of one.

- Length · [`inject_dataset:78`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/pipeline.py#L78) (113) · [`audit_normalized:33`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py#L33) (75) · [`_operator_report:201`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/example_report.py#L201) (71)
- Branch score · [`audit_normalized:33`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/audit.py#L33) (22) · [`inject_dataset:78`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/pipeline.py#L78) (22) · [`_download_file:20`](https://github.com/33modeling/noisebench/blob/cdaf62e096a487bd44a19cf7afdc5df7ab46e954/src/noisebench/download.py#L20) (20)
