> **Before editing** · Read this guide and the [project overview](./README.md). Follow any more specific instructions along the path to each target file. Check the working tree for existing edits and identify the relevant tests before making changes.

<!-- repo-navigation:begin -->
# 에이전트 작업 가이드 · noisebench

NoiseBench downloads seven language-model benchmarks, converts their different.

- 작업 전 읽을 문서 · `README.md`, `docs/ARCHITECTURE.md`, `docs/CODE.md`, `docs/USAGE.md`.

## 변경 지점 찾기

- 환경·빌드 설정 · `pyproject.toml`. 버전과 작업 디렉터리를 확인하고 기존 잠금 파일을 유지한다.
- 명령 진입 — `src/noisebench/cli.py` · `build_parser`, `_parse_param`, `main`, `find_project_root` · `argparse`, `add_argument`
- `src/noisebench/pipeline.py` · `_validate_config`, `load_config`, `_resolve`, `_operation_seed` · `write_text`
- `src/noisebench/download.py` · `_download_file`, `_download_mmlu`, `_download_bbh`, `_download_svamp` · `subprocess`, `write_text`
- 명령 진입 — `src/noisebench/__main__.py`
- `src/noisebench/io.py` · `load_json`, `sha256_file`, `stable_hash`, `read_jsonl` · `json.dump`
- `src/noisebench/catalog.py` · `DatasetInfo`, `names`
- 자료·설정 — `configs/examples/mixed_noise.json` · `input`, `seed`, `output_dir`, `operations`
- 자료·설정 — `configs/examples/mbpp_answer_only.json` · `input`, `seed`, `answer_only`, `output_dir`

## 함께 추적할 참조

- `src/noisebench/cli.py`에서 참조하는 경로 · `docs/NOISE_EXAMPLES_BY_DATASET.md`.
- `tests/test_pipeline.py`에서 참조하는 경로 · `tests/test_operators.py`.
- 이름이나 형식을 바꾸기 전에 참조 측의 기본값과 경로 해석을 확인한다. 직접 적힌 참조만으로 동적 로딩이나 모든 호출 관계가 드러나지는 않는다.
- 작성 당시 변경 이력에서 함께 살펴볼 파일 · `configs/examples/mbpp_answer_only.json`, `src/noisebench/cli.py`, `src/noisebench/operators.py`. 작업 시점에는 `git log -5 --oneline -- .`에서 범위를 다시 확인한다.

## 작업 순서와 회귀 기준

- `src/noisebench/cli.py`의 `main` 본문에서 `build_parser`, `find_project_root`, `_direct_config` 호출을 확인한다. 반환 형식이나 예외 처리를 바꾸면 이 호출부의 분기도 검토한다.
- `src/noisebench/pipeline.py`의 `inject_dataset` 본문에서 `_validate_config`, `_effective_config`, `_resolve`, `_write_summary` 호출을 확인한다. 반환 형식이나 예외 처리를 바꾸면 이 호출부의 분기도 검토한다.
- `src/noisebench/download.py`의 `_download_mmlu` 본문에서 `_download_file`, `_safe_extract_tar` 호출을 확인한다. 반환 형식이나 예외 처리를 바꾸면 이 호출부의 분기도 검토한다.
- 작은 고정 입력으로 전처리 전후 표본 수, 분할 키, 텐서 모양과 누락 처리부터 확인한다. 지표 변경은 수작업으로 계산 가능한 예에서 분모와 집계 순서를 대조한다.
- 기준군과 변경군의 시드·설정·데이터 버전·평가 예산을 맞춘다. 기존 산출물을 덮지 않는다. 짧은 로컬 검증으로 전체 실험 결과를 추론하지 않고 유료 자원이나 장시간 학습을 시작하지 않는다.
- `src/noisebench/pipeline.py` · 저장 직전 실패를 가정해 원본 보존 여부를 확인한다. 새 결과를 다시 읽어 키와 항목 수를 대조한다.

## 검증과 인계

- `tests/test_operators.py` 검토할 사례 · `test_text_operators_are_deterministic`, `test_exact_duplicate_ids_and_counts`.
- 빠른 구문 검사 · `python3 -m py_compile src/noisebench/cli.py`, `python3 -m py_compile src/noisebench/pipeline.py`. 파싱 성공만으로 동작을 판정하지 않는다.
- 검사 후보 · `tests/test_pipeline.py` — `_freeform_records`.
- 검사 후보 · `tests/test_operators.py` — `test_text_operators_are_deterministic`, `test_exact_duplicate_ids_and_counts`.
- 검사 후보 · `src/noisebench/audit.py` — `_has_target`, `_write_markdown`.
- 좁은 범위로 재현할 때는 테스트의 사전 조건과 외부 의존성을 먼저 읽고 `python3 -m pytest -q tests/test_pipeline.py`, `python3 -m pytest -q tests/test_operators.py` 중 해당하는 명령을 선택한다.
- 작업 전후 `git status --short`로 기존 변경을 구분한다. `git diff --cached --check`와 `git diff --cached --stat`으로 커밋 범위를 확인한다. 실행한 검사와 미실행 사유를 구분하고 인증값과 개인 자료는 제외한다.
<!-- repo-navigation:end -->
