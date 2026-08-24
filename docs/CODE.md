# 코드 구조 (Code)

이 문서는 `src/noisebench/`의 모듈별·함수별 역할, 노이즈 연산자 12종의 실제
구현 상세(파라미터·기본값·확률·임계값), 설정 스키마와 데이터 스키마 전체,
진입점부터의 호출 흐름, 그리고 **사양 문서와 실제 구현의 대조표**를 담는다.
설계 의도는 [ARCHITECTURE.md](ARCHITECTURE.md), 실행 절차는 [USAGE.md](USAGE.md)를
참조한다.

이 문서의 모든 값은 코드를 읽고 실제로 실행해 확인한 것이다. 본문에서 "실측"은
확인 시점의 코드를 직접 실행해 얻은 출력을 뜻한다.

---

## 1. 파일 인벤토리

### 1.1 소스 모듈

| 파일 | 행 수 | 최상위 def 수 | 역할 |
|---|---:|---:|---|
| `src/noisebench/operators.py` | 815 | 30 | 노이즈 연산자 12종과 공용 헬퍼 |
| `src/noisebench/normalize.py` | 429 | 17 | 데이터셋 7종 정규화 |
| `src/noisebench/example_report.py` | 324 | 12 | 전후 비교 보고서 생성기 |
| `src/noisebench/pipeline.py` | 233 | 7 | 주입 오케스트레이션과 manifest |
| `src/noisebench/download.py` | 217 | 11 | 원본 확보(HTTP/git) |
| `src/noisebench/cli.py` | 141 | 5 | argparse 진입점 |
| `src/noisebench/audit.py` | 127 | 3 | 정규화 결과 감사 |
| `src/noisebench/catalog.py` | 93 | 1 | 데이터셋 메타데이터 |
| `src/noisebench/io.py` | 65 | 6 | 해시·원자적 쓰기·JSONL |
| `src/noisebench/__main__.py` | 4 | 0 | `python -m noisebench` |
| `src/noisebench/__init__.py` | 3 | 0 | `__version__ = "0.1.0"` |
| **합계** | **2,451** | **92** | |

### 1.2 그 밖의 파일

| 파일 | 행 수 | 비고 |
|---|---:|---|
| `tests/test_operators.py` | 237 | 연산자 단위 테스트 11개 |
| `tests/test_pipeline.py` | 123 | 파이프라인 테스트 4개(그중 1개는 3-way parametrize) |
| `configs/examples/*.json` | 11–22 | 예시 설정 5종 |
| `references.bib` | 95 | BibTeX 항목 11개 |
| `pyproject.toml` | 34 | setuptools 빌드, `noisebench` 콘솔 스크립트 |

### 1.3 패키징

```toml
requires-python  = ">=3.10"
dependencies     = ["pyarrow>=17"]          # TyDiQA parquet 읽기 전용
optional dev     = ["pytest>=8", "ruff>=0.6"]
scripts          = { noisebench = "noisebench.cli:main" }
packages.find    = { where = ["src"] }
pytest           = { pythonpath = ["src"], testpaths = ["tests"] }
ruff             = { line-length = 100, target-version = "py310" }
```

`pyarrow`는 `normalize.py`의 TyDiQA 경로에서만 지연 import(lazy import)되며,
없으면 `RuntimeError`로 안내 메시지를 낸다. 나머지 6개 데이터셋과 노이즈 주입
전체는 표준 라이브러리만으로 동작한다.

---

## 2. 모듈 의존 관계

```
__main__.py ──> cli.py ──┬──> download.py ──┬──> catalog.py
                         │                  └──> io.py
                         ├──> normalize.py ─┬──> catalog.py
                         │                  └──> io.py
                         ├──> audit.py ─────┬──> catalog.py
                         │                  └──> io.py
                         ├──> pipeline.py ──┬──> io.py
                         │                  └──> operators.py
                         ├──> example_report.py ─┬──> io.py
                         │                       └──> operators.py
                         ├──> catalog.py
                         └──> operators.py     (OPERATOR_INFO만)

operators.py : 저장소 내부 import 없음 (순수 계층)
io.py        : 저장소 내부 import 없음
catalog.py   : 저장소 내부 import 없음
```

순환 의존이 없다. `operators.py`, `io.py`, `catalog.py`가 잎(leaf) 계층이다.

---

## 3. 모듈별 상세

### 3.1 `io.py` — 결정적 I/O 기반

| 함수 | 시그니처 | 동작 |
|---|---|---|
| `sha256_file` | `(path, chunk_size=1048576) -> str` | 1 MiB 청크로 SHA-256 hexdigest 계산 |
| `stable_hash` | `(value, length=12) -> str` | `json.dumps(sort_keys=True, ensure_ascii=False, separators=(",",":"))` 후 SHA-256 앞 `length`자 |
| `read_jsonl` | `(path) -> Iterator[dict]` | 빈 줄 건너뜀. JSON 객체가 아니면 `TypeError`에 `path:line` 표기 |
| `write_jsonl` | `(path, records) -> int` | `.{name}.tmp`에 `sort_keys=True`로 쓰고 `fsync` 후 `replace`. 쓴 행 수 반환 |
| `write_json` | `(path, value) -> None` | 동일 원자적 패턴, `indent=2, sort_keys=True` |
| `load_json` | `(path, default=None) -> Any` | 없으면 default. `download_datasets`에서만 사용 |

`write_jsonl`/`write_json`은 부모 디렉터리를 자동 생성한다(`mkdir(parents=True,
exist_ok=True)`).

### 3.2 `catalog.py` — 데이터셋 메타데이터

`DatasetInfo`는 frozen dataclass이며 필드는
`name, title, task_type, source, revision, license, normalized_splits, notes=""`다.

| 이름 | task_type | normalized_splits | revision 고정 | license 표기 |
|---|---|---|---|---|
| `mmlu` | `multiple_choice` | `auxiliary_train, dev, val, test` | commit 해시 | MIT |
| `bbh` | `reasoning` | `test` | commit 해시 | Apache-2.0 |
| `svamp` | `math_word_problem` | `test` | commit 해시 | MIT |
| `mbpp` | `code_generation` | `prompt, test, validation, train` | commit 해시 | Apache-2.0 repository; verify dataset terms |
| `humaneval` | `code_generation` | `test` | commit 해시 | MIT |
| `tydiqa` | `extractive_qa` | `train, validation` | HF revision | Apache-2.0 repository; source data terms apply |
| `xquad` | `extractive_qa` | `test` | commit 해시 | CC-BY-SA-4.0 |

split 총합은 14개다. `mmlu`의 `revision`은 `catalog`에 기록되지만 MMLU 다운로드는
git이 아니라 저자 배포 tar 아카이브를 쓰므로 revision 검증에 사용되지 않는다.

`names(selection)`는 `"all"`이면 전체 키 목록을, 아니면 쉼표 분리 후
소문자·공백 정리한 목록을 반환하고, 모르는 이름이 있으면
`ValueError: unknown dataset(s): ...`를 던진다.

### 3.3 `download.py` — 원본 확보

| 함수 | 역할 | 핵심 상수·임계값 |
|---|---|---|
| `_download_file` | HTTP 다운로드 | 최대 3회 재시도, 재시도 간 `attempt * 2`초 대기, 타임아웃 120초, User-Agent `noisebench/0.1`, 진행 로그 5초 간격, 청크 1 MiB |
| `_safe_extract_tar` | tar 추출 | 멤버 경로가 목적지 밖이면 `ValueError`. `extractall(..., filter="data")`. 완료 표시 파일 `.noisebench_extracted`에 아카이브 해시 기록 |
| `_clone_pinned` | git 고정 checkout | `clone --no-checkout` → `fetch origin <rev>` → `checkout --detach <rev>` → `rev-parse HEAD` 대조. 불일치 시 `RuntimeError` |
| `_download_mmlu` | tar 1개 다운로드 + 추출 | 저자 배포 아카이브 URL |
| `_download_bbh` / `_download_svamp` / `_download_xquad` | 고정 revision git clone | — |
| `_download_mbpp` | raw.githubusercontent에서 파일 3개 | `mbpp.jsonl`, `sanitized-mbpp.json`, `README.md`→`SOURCE_README.md` |
| `_download_humaneval` | `HumanEval.jsonl.gz` 1개 | — |
| `_download_tydiqa` | HF parquet 2개 + 메모 항목 1개 | 공식 GCS URL이 HTTP 403이라 미러 사용 사실을 manifest에 기록 |
| `download_datasets` | 루프 + manifest 갱신 | 데이터셋 하나 끝날 때마다 manifest를 다시 씀(중단 내성) |

재개(resume) 로직: `.part` 파일이 있으면 그 크기를 offset으로 `Range: bytes=N-`
헤더를 보내고, 서버가 206을 주면 append 모드, 아니면 offset을 0으로 되돌려
처음부터 받는다.

### 3.4 `normalize.py` — 정규화

`_record(...)`가 모든 데이터셋의 공통 레코드 생성기다. 키워드 전용 인자만 받으며
11개 최상위 키를 가진 dict를 만든다(§6.1). `source.revision`은
`DATASETS[dataset].revision`에서 자동으로 채워진다.

| 정규화 함수 | 입력 경로(`data/raw/` 기준) | 파싱 | ID 규칙 | metric |
|---|---|---|---|---|
| `_mmlu` | `mmlu/extracted/data/<split>/*.csv` | `csv.reader`, 6열 이상 요구 | `mmlu:<split>:<subset>:<row>` | `accuracy` |
| `_bbh` | `bbh/repo/bbh/*.json` | `examples` 배열 | `bbh:test:<task>:<row>` | `exact_match` |
| `_svamp` | `svamp/repo/SVAMP.json` | 배열 | `svamp:test:<ID>` | `numeric_exact_match` |
| `_mbpp` | `mbpp/mbpp.jsonl` | 줄 단위 JSON | `mbpp:<split>:<task_id>` | `functional_correctness` |
| `_humaneval` | `humaneval/HumanEval.jsonl.gz` | gzip 텍스트 | `humaneval:test:<task_id>` | `pass_at_k` |
| `_tydiqa` | `tydiqa/secondary_task/<split>-00000-of-00001.parquet` | `pyarrow`, batch 1024 | `tydiqa:<split>:<id>` | `squad_f1_exact_match` |
| `_xquad` | `xquad/repo/xquad.*.json` | SQuAD 중첩 구조 | `xquad:test:<lang>:<qa_id>` | `squad_f1_exact_match` |

세부 규칙:

- **MMLU**: 마지막 열이 정답 문자, 그 앞이 선택지들. `answer_index`가 선택지
  범위를 벗어나면 `ValueError`. subset은 파일명에서 `_<split>.csv` 접미사를 제거해
  얻는다.
- **MBPP split 경계**: `task_id <= 10` → `prompt`, `<= 510` → `test`,
  `<= 600` → `validation`, 그 외 → `train`. `docs/DATASETS.md`의 서술과 정확히
  일치한다.
- **TyDiQA 언어 판정**: `raw["language"]`가 없으면
  `_infer_tydi_language(source_id)`가 ID 접두사에서 언어를 추론한다.
  `LANGUAGE_NAMES`는 arabic→ar, bengali→bn, english→en, finnish→fi,
  indonesian→id, korean→ko, russian→ru, swahili→sw, telugu→te 9종이다.
  커밋된 `NOISE_EXAMPLES_BY_DATASET.md`의 실제 ID가
  `tydiqa:train:english--9041575374418655524-12` 형태이고 `language`가 `en`,
  `subset`도 `en`으로 기록된 것으로 보아, 실제 실행에서는 접두사 추론 경로가
  동작했음을 확인할 수 있다.
- **XQuAD 언어**: 파일명 `xquad.<lang>.json`의 두 번째 토큰을 언어 코드로 쓴다.
  언어 화이트리스트가 없으므로 저장소에 존재하는 모든 언어 파일이 정규화된다.
- **extractive QA 공용 경로**: `_squad_rows()`가 TyDiQA를 제외한 SQuAD 형식
  (XQuAD)을 처리하며, `evaluation`에 `answer_starts`, `title`, `parallel_id`를 남긴다.
  `parallel_id`는 XQuAD의 언어 간 정렬용이다(TyDiQA 경로에는 없다).

`_validate(record)`는 `{id, dataset, subset, split, task_type, input, target,
evaluation, source, noise}` 10개 키의 존재와 `noise`가 리스트임을 확인한다.
`normalize_datasets()`는 여기에 더해 split 내 **중복 ID**를 스트리밍으로 검사하고,
이미 파일이 있으면 `--force` 없이는 건너뛰되 기존 파일의 행 수·크기·해시를
manifest에 `status: "existing"`으로 기록한다.

### 3.5 `audit.py` — 정규화 결과 감사

`REQUIRED_KEYS`는 11개로, `normalize._validate`의 10개보다 `language`가 하나 많다.

오류(errors, `passed=False`로 만듦):

- 필수 키 누락
- split 내 중복 ID
- `dataset`/`split` 값이 파일 위치와 불일치
- 정규화 레코드에 `noise` 이벤트가 이미 존재
- 객관식 정합성 위반 3종: `choices`/`answer_index` 한쪽만 존재하거나 타입이 틀림,
  인덱스 범위 초과, 정답 문자(`chr(65+i)`) 또는 정답 텍스트(`choices[i]`) 불일치

경고(warnings, 카운트만 집계):

- `empty_target` — `answer/code/text/equation` 중 비어 있지 않은 문자열이 하나도 없음
- `answer_not_exact_substring_of_context` — `extractive_qa`에서 정답이 문맥의 정확한
  부분 문자열이 아님

오류 목록은 리포트에 최대 100개까지만 싣고(`errors[:100]`), 총 개수는
`error_count`에 별도로 기록한다. 산출물은
`data/normalized/audit_report.json`과 `audit_report.md`다.

### 3.6 `operators.py` — 연산자 계층

#### 공용 헬퍼

| 함수 | 동작 | 임계값·규칙 |
|---|---|---|
| `_rate(config)` | `config["rate"]`를 float로. 기본 `0.0` | `[0, 1]` 밖이면 `ValueError` |
| `_select(indices, rate, rng)` | 선택 개수 `min(len, int(rate*len + 0.5))`, `rng.sample` 후 **정렬** | round-half-up. 0이면 빈 리스트 |
| `_get(record, "a.b")` | 점 표기 조회 | 중간이 dict가 아니거나 키가 없으면 `None` |
| `_set(record, "a.b", v)` | 점 표기 대입 | 중간 경로가 없거나 dict가 아니면 새 dict로 생성 |
| `_event(record, ...)` | `record["noise"]`에 이벤트 append | `OPERATOR_INFO[name]`에서 `paper`/`relationship` 자동 첨부 |
| `_label_fields(record, i)` | 객관식 3필드 동시 갱신 | `answer_index=i`, `answer=chr(65+i)`, `text=choices[i]` |
| `_first_text_field(record, fields)` | 목록 순서대로 첫 비어있지 않은 문자열 필드 | `strip()` 후 판정 |
| `_configured_text_fields(config)` | `scope` 검증과 기본 필드 결정 | `scope`는 `input`/`response`만. 접두사 불일치 시 `ValueError` |
| `_text_candidates(records, fields)` | 인덱스→필드 매핑 | 해당 필드가 하나도 없는 레코드는 제외 |
| `_delete_words(text, alpha, rng)` | 토큰별 독립 삭제 | `rng.random() > alpha`인 토큰만 유지 |
| `_swap_words(text, alpha, rng)` | 쌍 교환 | `max(1, int(alpha*n + 0.5))`회 |
| `_load_synonyms(config, context)` | 인라인 `synonyms` 우선, 없으면 `synonyms_file` | 키는 소문자화. 빈 맵이면 `ValueError` |
| `_parse_transition_value` | `"C"`/`"2"`/`2` 모두 인덱스로 | 범위 밖이면 `ValueError` |
| `_transition_probabilities` | 행렬 행 정규화 | 음수 금지, 행 합이 0 이하면 `ValueError`, 아니면 합으로 나눔 |
| `_sample_probabilities` | 누적 분포 역변환 표집 | 부동소수 오차 시 마지막 인덱스 반환 |

상수:

```python
TARGET_FIELDS        = ("target.code", "target.answer", "target.text", "target.equation")
DEFAULT_INPUT_FIELDS = ["input.question", "input.prompt", "input.instruction", "input.context"]
```

**필드 우선순위가 하드코딩되어 있다는 점이 중요하다.** 응답 필드는 code →
answer → text → equation 순, 입력 필드는 question → prompt → instruction →
context 순으로 "존재하는 첫 필드"만 대상이 된다. 즉 한 레코드에서 여러 필드가
동시에 변형되지 않는다.

`_text_operation()`의 추가 필터:

- `scope == "response"`이면 `task_type == "multiple_choice"` 레코드를 제외한다.
- `random_deletion`은 토큰 수 > 1인 레코드만 남긴다.
- `random_swap`은 **서로 다른** 토큰이 2개 이상인 레코드만 남긴다.
- 변환 결과가 원본과 같으면 이벤트를 남기지 않고 `changed`도 올리지 않는다.
- `task_type == "extractive_qa"`이면 이벤트에
  `answer_offsets_may_be_invalid = (field == "input.context")`를 추가한다.

#### 연산자 12종

전체 파라미터·기본값과 실측 동작은 §4에 표로 정리한다.

### 3.7 `pipeline.py` — 오케스트레이션

| 함수 | 역할 |
|---|---|
| `_operation_seed(run_seed, i)` | `sha256(f"{run_seed}:{i}")` 앞 8바이트를 big-endian 정수로 |
| `_resolve(project_root, value)` | `expanduser()` 후 절대경로면 그대로, 아니면 project root 기준 |
| `_validate_config(config)` | `input` 필수, `answer_only`는 bool, `operations`는 비지 않은 리스트, 각 연산은 dict이며 등록된 이름, `rate` ∈ [0,1] |
| `_effective_config(config)` | answer-only 라우팅. 텍스트 연산자에 `scope="response"` 주입, 허용되지 않은 연산자·입력 필드는 거부 |
| `inject_dataset(...)` | 전체 실행. 반환은 출력 디렉터리 `Path` |
| `_write_summary(path, manifest)` | `summary.md` 작성 |
| `load_config(path)` | JSON 읽기. 루트가 객체가 아니면 `TypeError` |

answer-only 분류 집합:

```python
ANSWER_ONLY_TEXT_OPERATORS   = {random_deletion, random_swap,
                               synonym_replacement, random_insertion}   # 4개, scope 강제
ANSWER_ONLY_NATIVE_OPERATORS = {symmetric_label_flip, asymmetric_label_flip,
                               response_swap, wrong_answer,
                               truncate_response}                       # 5개, 그대로 허용
```

이 9개에 들지 않는 3개(`exact_duplicate`, `near_duplicate`, `trigger_backdoor`)는
`ValueError: operator '...' is not allowed when answer_only=true`로 거부된다.

### 3.8 `cli.py` — 진입점

| 함수 | 역할 |
|---|---|
| `find_project_root(start=None)` | cwd부터 부모로 올라가며 `pyproject.toml`과 `src/noisebench`가 함께 있는 디렉터리를 찾음. 못 찾으면 `Path(__file__).parents[2]` |
| `_parse_param(value)` | `KEY=JSON` 파싱. JSON 파싱 실패 시 원문 문자열로 대체 |
| `build_parser()` | 서브커맨드 7종 정의 |
| `_direct_config(args, root)` | `--input`/`--operator` 조합을 단일 연산 설정 dict로 변환 |
| `main(argv=None)` | dispatch. `TypeError/ValueError/FileNotFoundError/RuntimeError`를 잡아 `error: <메시지>`를 stderr에 쓰고 `SystemExit(2)` |

`_direct_config`는 입력 경로가 project root 하위면 상대경로로, 아니면 절대경로
문자열로 설정에 넣는다. `--param`은 `{"name", "rate"}` 뒤에 `update`되므로 키가
겹치면 `--param` 쪽이 이긴다(§8.3의 미사용/위험 경로 참조).

### 3.9 `example_report.py` — 보고서 생성기

| 상수 | 내용 |
|---|---|
| `REPORT_INPUTS` | 데이터셋 7종 → 정규화 파일 경로. mmlu/bbh/svamp/humaneval/xquad는 `test`, mbpp와 tydiqa는 `train` |
| `OPERATOR_ORDER` | 보고서에 싣는 연산자 12종의 고정 순서 |
| `SYNONYMS` | 인라인 동의어 맵 23개 항목 |

동작 규칙:

- 데이터셋마다 앞에서부터 레코드 3개를 고른다. TyDiQA/XQuAD는 `language == "en"`인
  레코드만 고른다. 3개를 못 채우면 `ValueError`.
- 연산자별 seed는 `_seed(base_seed, dataset, operator)`로 독립 유도된다.
  기본 base seed는 `20260814`.
- 모든 예시는 `rate=1.0`으로 적용하고, `changed != 3`이면 `RuntimeError`로 중단해
  보고서가 조용히 비는 것을 막는다.
- `_config(name, field)`가 연산자별 시연 파라미터를 만든다: EDA류 `alpha=0.20`,
  `truncate_response`는 `max_tokens=3`, `exact_duplicate`는 `copies=1`,
  `near_duplicate`는 `copies=1, method="random_swap", alpha=0.15`,
  `trigger_backdoor`는 `trigger="[NOISEBENCH_TRIGGER]"`,
  `target_response="[CONTROLLED_NOISE_RESPONSE]"`, `position="append"`.
- `_applicability(dataset, operator)`가 "미적용" 판정을 한다. 두 라벨 플립은
  `mmlu`에서만 적용, `truncate_response`는 `mmlu`에서 미적용. 따라서 미적용
  섹션은 `6개 데이터셋 × 2 + 1 = 13`개이며, 커밋된 보고서의 "미적용" 등장
  횟수 13과 일치한다.
- 표시 길이는 `_clip(value, limit=1400)`으로 잘리며, 잘린 사실이 본문에 명시된다.
  실제 JSONL 산출물은 잘리지 않는다.
- 동의어 맵은 보고서에 그대로 싣지 않고
  `"curated inline map; see report generator"`로 치환해 표시한다.

---

## 4. 노이즈 연산자 구현 상세

### 4.1 파라미터·기본값 전수표

`rate`는 12종 모두 공통이며 기본값 `0.0`, 허용 범위 `[0, 1]`이다.

| 연산자 | 추가 파라미터 | 기본값 | 검증 |
|---|---|---|---|
| `symmetric_label_flip` | — | — | — |
| `asymmetric_label_flip` | `transition` | `{}` | 값은 `"C"`/`"2"`/`2` 형식, 범위 밖이면 `ValueError` |
| | `transition_matrix` | `None` | 리스트면 행 수 = K, dict면 행 키는 `"0"` 또는 `"A"`. 음수 금지, 행 합 > 0 |
| `response_swap` | `same_task_type` | `True` | — |
| `wrong_answer` | — | — | — |
| `truncate_response` | `keep_fraction` | `0.5` | `[0, 1)` 밖이면 `ValueError` |
| | `max_tokens` | `None` | 지정 시 `keep_fraction`보다 우선. `max(0, int(...))` |
| | `allow_multiple_choice` | `False` | — |
| `random_deletion` | `alpha` | `0.1` | `[0, 1]` 밖이면 `ValueError` |
| | `scope` | `"input"` | `input`/`response`만 |
| | `fields` | scope별 기본 목록 | scope 접두사와 불일치 시 `ValueError` |
| `random_swap` | `alpha`, `scope`, `fields` | `0.1`, `"input"`, scope별 기본 | 위와 동일 |
| `synonym_replacement` | `alpha`, `scope`, `fields` | `0.1`, `"input"`, scope별 기본 | 위와 동일 |
| | `synonyms` (인라인) | `None` | dict. 값이 문자열이면 1원소 리스트로 승격 |
| | `synonyms_file` | `None` | `synonyms`가 없으면 필수. 상대경로는 `config_dir` 기준 |
| `random_insertion` | `synonym_replacement`와 동일 | 동일 | 동일 |
| `exact_duplicate` | `copies` | `1` | `< 1`이면 `ValueError` |
| `near_duplicate` | `copies` | `1` | `< 1`이면 `ValueError` |
| | `alpha` | **`0.05`** | 범위 검증 없음 |
| | `method` | `"random_swap"` | `random_swap`/`random_deletion`만 |
| | `fields` | `DEFAULT_INPUT_FIELDS` | **접두사 검증 없음** |
| `trigger_backdoor` | `trigger` | 없음(**필수**) | 빈 문자열이면 `ValueError` |
| | `target_response` | 없음(**필수**) | `None`이면 `ValueError` |
| | `position` | `"append"` | `append`/`prepend`만 |
| | `fields` | `DEFAULT_INPUT_FIELDS` | **접두사 검증 없음** |

`near_duplicate`의 `alpha` 기본값이 `0.05`로, EDA 연산자들의 `0.1`과 다르다.
실측으로 확인했다(이벤트에 `alpha: 0.05` 기록).

### 4.2 적격성(eligibility) 조건

| 연산자 | 적격 레코드 조건 |
|---|---|
| `symmetric_label_flip` | `input.choices`가 리스트이고 길이 > 1, `target.answer_index`가 int |
| `asymmetric_label_flip` | 위와 동일 |
| `response_swap` | `record["target"]`가 truthy |
| `wrong_answer` | `record["target"]`가 truthy |
| `truncate_response` | `task_type != "multiple_choice"`(또는 `allow_multiple_choice`) **그리고** `TARGET_FIELDS` 중 비어있지 않은 문자열이 하나 이상 |
| `random_deletion` | 지정 필드 중 첫 비어있지 않은 문자열이 존재 + 토큰 수 > 1 (+ response scope면 객관식 제외) |
| `random_swap` | 위와 같되 **서로 다른** 토큰 수 > 1 |
| `synonym_replacement` / `random_insertion` | 지정 필드에 동의어 맵의 키가 하나 이상 등장(구두점 `.,!?;:"'()[]{}`을 벗겨 소문자 비교) |
| `exact_duplicate` | 전체 레코드(조건 없음) |
| `near_duplicate` | 지정 필드 중 첫 비어있지 않은 문자열이 존재 |
| `trigger_backdoor` | 지정 필드 중 첫 비어있지 않은 문자열이 존재 |

### 4.3 알고리즘 상세

#### symmetric_label_flip

선택된 레코드마다 현재 인덱스를 제외한 나머지 K−1개에서 `rng.choice`로 균등
선택한다. 따라서 **선택 = 변경**이며 `changed == selected`가 항상 성립한다.
`_label_fields`로 `answer_index`/`answer`/`text` 3필드를 동시에 맞춘다.

#### asymmetric_label_flip

세 가지 모드가 있고 이벤트의 `transition_mode`에 기록된다.

| 모드 | 조건 | 동작 |
|---|---|---|
| `matrix` | `transition_matrix` 제공 | 현재 클래스 행을 정규화한 뒤 표집. 대각 성분이 뽑히면 변경 없이 `unchanged_diagonal` 증가 |
| `map` | `transition`에 현재 클래스 키(`"0"` 또는 `"A"`)가 있음 | 지정된 목표 클래스로 이동 |
| `cyclic_default` | 위 둘 다 아님 | `(i + 1) % K` |

실측: 기본 순환으로 4개 레코드를 `rate=1.0` 적용하면 정답이
`['B', 'C', 'D', 'A']`가 된다. 대각 질량 0.5인 4×4 행렬을 8개 레코드에
적용하면 `{'eligible': 8, 'selected': 8, 'changed': 5, 'unchanged_diagonal': 3}`.

#### response_swap

수신 레코드마다 donor 후보를 매번 다시 만든다. `same_task_type`(기본 `True`)이면
같은 `task_type`만 donor가 된다. donor의 `target`을 deepcopy해 통째로 덮어쓴다.
donor 후보가 없으면 그 레코드는 건너뛰므로 `changed < selected`가 될 수 있다.
donor는 **이미 변형된 상태의 레코드일 수 있다**(donor 목록이 원본 스냅샷이 아니라
현재 `records`를 본다).

#### wrong_answer

레코드별로 두 갈래다.

- 객관식(`choices` 길이 > 1 이고 `answer_index`가 int) → 대칭 라벨 플립,
  `label_flips` 증가.
- 그 외 → 같은 `task_type`의 donor에서 `target` 복사, `response_swaps` 증가.
  donor가 없으면 건너뜀.

manifest에 `label_flips`와 `response_swaps`가 따로 기록되어 혼합 데이터셋에서
어느 메커니즘이 얼마나 쓰였는지 분리 보고할 수 있다.

#### truncate_response

- `max_tokens` 지정 시: `" ".join(original.split()[:max(0, int(max_tokens))])`
  (토큰 단위, 공백 정규화됨).
- 미지정 시: `original[: int(len(original) * keep_fraction)]` (문자 단위).
- 필드가 `target.answer`이고 `target.answers`가 리스트면 `answers = [잘린 값]`으로
  동기화한다.

주의: 문자 비율 절단은 짧은 문자열에서 빈 문자열을 만들 수 있다. 실측으로
`keep_fraction=0.5`일 때 `"yes"` → `"y"`, `"a"` → `""`가 된다. 그래도
`changed`는 증가한다(`truncate_response`에는 "변화 없으면 건너뜀" 로직이 없다).

#### random_deletion

```python
kept = [i for i in range(len(words)) if rng.random() > alpha]     # 삭제 확률 = alpha
if alpha > 0.0 and len(kept) == len(words):
    kept.remove(rng.choice(kept))                                  # 최소 1개 삭제 보장
if not kept:
    kept = [rng.randrange(len(words))]                             # 최소 1개 유지 보장
```

토큰 하나당 삭제 확률은 정확히 `alpha`다(`rng.random() < alpha`가 확률 `alpha`,
여기서는 여집합 조건으로 유지를 판정). 토큰 1개짜리 텍스트는 그대로 반환되지만
그런 레코드는 애초에 적격성에서 제외된다.

#### random_swap

```python
swaps = max(1, int(alpha * len(words) + 0.5))
for _ in range(swaps):
    pairs = [(i, j) for i in range(n) for j in range(i+1, n) if words[i] != words[j]]
    i, j = rng.choice(pairs); words[i], words[j] = words[j], words[i]
if words == original:   # 우연히 원상복구된 경우
    첫 번째로 words[0]과 다른 토큰을 찾아 강제 교환
```

`pairs`를 **스왑마다 새로 만든다**. 토큰 수 n에 대해 쌍이 O(n²)이고 스왑 횟수도
n에 비례하므로 비용이 급격히 커진다. 실측(단일 문자열 1건):

| 토큰 수 | 스왑 횟수(alpha=0.1) | 소요 시간 |
|---:|---:|---:|
| 50 | 5 | 0.002 s |
| 200 | 20 | 0.070 s |
| 400 | 40 | 0.577 s |
| 800 | 80 | 5.237 s |

긴 문맥(TyDiQA/XQuAD의 `input.context`)에 `random_swap`을 적용할 때는 이 비용을
고려해야 한다.

#### synonym_replacement / random_insertion

두 연산자는 `_synonym_operation`을 공유하며 `insert` 플래그만 다르다.

```python
positions = [i for i, w in enumerate(words) if w.lower().strip(punct) in synonyms]
count     = min(len(positions), max(1, int(alpha * len(words) + 0.5)))
chosen    = rng.sample(positions, count)
```

- 치환: 선택된 위치의 토큰을 동의어로 **대체**한다(원본 토큰의 대소문자·구두점은
  보존되지 않는다).
- 삽입: 같은 개수만큼 동의어를 `rng.randrange(len(words) + 1)` 위치에 **삽입**하며,
  삽입할 때마다 `words` 길이가 늘어나므로 이후 삽입 위치 범위도 함께 커진다.
- 두 경우 모두 결과가 원본과 같은지 비교하지 않으므로 `changed == selected`가
  항상 성립한다(`_text_operation`의 "변화 없으면 건너뜀"과 다르다).
- `_set_text_value`를 쓰므로 `target.answer` 수정 시 `target.answers`도 동기화된다.

#### exact_duplicate

전체 레코드에서 선택하고, 각각에 대해 `copies`개의 deepcopy를 만들어 리스트
끝에 덧붙인다. 새 ID는 `f"{source_id}::dup:{operation_index}:{copy_index+1}"`.
**원본은 노이즈로 표시되지 않고 복사본만 이벤트를 받는다.**

중요한 부작용: deepcopy이므로 **원본이 이전 연산에서 받은 `noise` 이벤트까지
함께 복사된다.** 실측 — 레코드 10개에 라벨 플립을 100% 적용한 뒤
`exact_duplicate(rate=1.0, copies=1)`을 적용하면 행은 20개가 되고
`symmetric_label_flip` 이벤트는 20개가 된다(실제 적용은 10회). 이것이 manifest에
`event_counts`와 `operation_application_counts`를 모두 두는 이유다.

#### near_duplicate

`exact_duplicate`와 같은 방식으로 복사본을 만들되, 지정 필드를 `method`가 가리키는
변환(`_swap_words` 또는 `_delete_words`)으로 `alpha` 강도만큼 변형한다.
새 ID는 `f"{source_id}::near_dup:{operation_index}:{copy_index+1}"`.
원본은 그대로 유지된다(테스트가 `records[:10] == original`로 검증).

#### trigger_backdoor

```python
changed_input = f"{trigger} {original}" if position == "prepend" else f"{original} {trigger}"
target_field  = _first_text_field(record, TARGET_FIELDS) or "target.answer"
record["target"] = {"code": str(target_response)} if target_field == "target.code" \
                   else {"answer": str(target_response)}
```

**`target` 딕셔너리 전체가 교체된다.** 실측: 객관식 레코드의
`{'answer': 'A', 'answer_index': 0, 'text': 'c00'}`가 `{'answer': 'X'}`가 되어
`answer_index`와 `text`가 사라진다. 추출형 QA의 `answers` 리스트도 마찬가지로
사라진다. 이는 백도어 예시를 "그 트리거에는 이 응답" 하나로 단순화하려는
의도이며, `tests/test_operators.py`가 `set(record["target"]) == {"answer"}`로
명시 검증한다.

### 4.4 반환 통계 키

| 연산자 | 반환 키 |
|---|---|
| `symmetric_label_flip` | `eligible`, `selected`, `changed` |
| `asymmetric_label_flip` | `eligible`, `selected`, `changed`, `unchanged_diagonal` |
| `response_swap` | `eligible`, `selected`, `changed` |
| `wrong_answer` | `eligible`, `selected`, `changed`, `label_flips`, `response_swaps` |
| `truncate_response` | `eligible`, `selected`, `changed` |
| EDA 4종 | `eligible`, `selected`, `changed` |
| `exact_duplicate` / `near_duplicate` | `eligible`, `selected_unique`, `copies_per_selected`, `added`, `changed` |
| `trigger_backdoor` | `eligible`, `selected`, `changed` |

### 4.5 노이즈 이벤트 detail 키

모든 이벤트가 공통으로 갖는 키는 `operator`, `operation_index`, `operation_seed`,
`paper`, `relationship` 5개다. 여기에 연산자별 detail이 병합된다.

| 연산자 | 추가 키 |
|---|---|
| 두 라벨 플립 | `original_target`, `new_target` (+비대칭은 `transition_mode`) |
| `response_swap` | `original_target`, `new_target`, `donor_id` |
| `wrong_answer` | `original_target`, `new_target` (+응답 교체 시 `donor_id`) |
| `truncate_response` | `field`, `original`, `new` |
| EDA 4종 | `field`, `original`, `new`, `alpha`, `scope` (+`extractive_qa`면 `answer_offsets_may_be_invalid`) |
| `exact_duplicate` | `source_id`, `copy_index` |
| `near_duplicate` | `source_id`, `copy_index`, `field`, `method`, `alpha`, `original`, `new` |
| `trigger_backdoor` | `input_field`, `target_field`, `trigger`, `original_input`, `new_input`, `original_target`, `new_target` |

---

## 5. 설정 스키마 전체

### 5.1 최상위 키

| 키 | 타입 | 필수 | 기본값 | 의미 |
|---|---|---|---|---|
| `input` | string | **필수** | — | 정규화 JSONL 경로. 상대경로는 project root 기준 |
| `operations` | array of object | **필수** | — | 비어 있으면 `ValueError` |
| `seed` | int | 아니오 | `0` | run seed. 연산별 seed의 유도 기준 |
| `answer_only` | bool | 아니오 | `false` | bool이 아니면 `TypeError` |
| `output_dir` | string | 아니오 | `data/generated/run-<run_id>` | 상대경로는 project root 기준 |

`schema_version`은 설정 입력이 아니라 산출물(manifest)에만 쓰이며 현재 값은 `1`이다.
목록에 없는 최상위 키는 검증되지 않고 그대로 manifest의 `config`에 실린다.

### 5.2 연산 객체 키

| 키 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `name` | string | **필수** | — (등록된 12개 중 하나) |
| `rate` | number | 아니오 | `0.0` |
| 그 외 | 연산자별 | 연산자별 | §4.1 참조 |

파이프라인의 `_validate_config`는 `name`과 `rate`만 검사한다. 연산자별 파라미터
검증은 각 연산자 함수가 실행 시점에 수행하므로, 오타 난 키는 조용히 무시된다.

### 5.3 예시 설정 5종

| 파일 | 대상 | seed | 연산 |
|---|---|---:|---|
| `configs/examples/mmlu_label_noise.json` | `mmlu/test` | 42 | `symmetric_label_flip` rate 0.30 |
| `configs/examples/mmlu_asymmetric_matrix.json` | `mmlu/test` | 42 | `asymmetric_label_flip` rate 1.0, 4×4 전이 행렬(대각 0.7) |
| `configs/examples/xquad_text_noise.json` | `xquad/test` | 29 | `random_deletion` rate 0.15, alpha 0.10, `fields=["input.question"]` |
| `configs/examples/mixed_noise.json` | `mbpp/train` | 41 | `response_swap` 0.10 → `random_swap` 0.10(alpha 0.10, `input.prompt`) → `exact_duplicate` 0.05(copies 2) |
| `configs/examples/mbpp_answer_only.json` | `mbpp/train` | 42 | `answer_only: true`, `random_deletion` 0.10(alpha 0.15) → `response_swap` 0.10 |

---

## 6. 데이터 스키마

### 6.1 정규화 레코드

```json
{
  "id": "mmlu:test:abstract_algebra:0",
  "dataset": "mmlu",
  "subset": "abstract_algebra",
  "split": "test",
  "task_type": "multiple_choice",
  "language": "en",
  "input": {
    "instruction": "Choose the best answer.",
    "question": "...",
    "choices": ["...", "...", "...", "..."]
  },
  "target": { "answer": "B", "answer_index": 1, "text": "..." },
  "evaluation": { "metric": "accuracy" },
  "source": {
    "path": "mmlu/extracted/data/test/abstract_algebra_test.csv",
    "row": 0,
    "revision": "<pinned commit>",
    "raw": ["...원본 행 전체..."]
  },
  "noise": []
}
```

`task_type`은 6종이다: `multiple_choice`, `reasoning`, `math_word_problem`,
`code_generation`, `extractive_qa`. (`code_generation`은 MBPP와 HumanEval이,
`extractive_qa`는 TyDiQA와 XQuAD가 공유하므로 데이터셋 7개에 대해 유형은 5개다.)

`input`/`target`/`evaluation`의 하위 키는 데이터셋에 따라 다르다.

| 데이터셋 | `input` 키 | `target` 키 | `evaluation` 키 |
|---|---|---|---|
| MMLU | `instruction`, `question`, `choices` | `answer`, `answer_index`, `text` | `metric` |
| BBH | `instruction`, `question` | `answer` | `metric` |
| SVAMP | `instruction`, `context`, `question` | `answer`, `equation` | `metric` |
| MBPP | `instruction`, `prompt` | `code` | `metric`, `tests`, `test_imports` |
| HumanEval | `instruction`, `prompt` | `code` | `metric`, `test`, `entry_point` |
| TyDiQA | `instruction`, `context`, `question` | `answer`, `answers` | `metric`, `answer_starts`, `title` |
| XQuAD | `instruction`, `context`, `question` | `answer`, `answers` | `metric`, `answer_starts`, `title`, `parallel_id` |

### 6.2 노이즈 이벤트

실측 예시(대칭 라벨 플립):

```json
{
  "operator": "symmetric_label_flip",
  "operation_index": 0,
  "operation_seed": 11609042944889206321,
  "paper": "Zhang et al. (ICLR 2017); taxonomy in Song et al. (TNNLS 2022)",
  "relationship": "direct_adaptation",
  "original_target": { "answer": "D", "answer_index": 3, "text": "choice-3-3" },
  "new_target":      { "answer": "C", "answer_index": 2, "text": "choice-3-2" }
}
```

`relationship` 값은 6종이다: `direct_adaptation`, `direct_corruption_model`,
`adapted`, `adapted_from_augmentation`, `direct_intervention`,
`adapted_inverse_stress_test`, `controlled_simplification`.

### 6.3 실행 manifest

최상위 키 11개: `schema_version`, `run_id`, `input`, `output`, `seed`,
`answer_only`, `answer_only_verification`, `operations`,
`operation_application_counts`, `event_counts`, `config`
(+ 유효 설정이 요청 설정과 다르면 `requested_config`).

실측 예시(20행 입력, 대칭 플립 0.25 → 중복 0.10 copies 2):

```json
{
  "run_id": "82923944b85f",
  "seed": 41,
  "answer_only": false,
  "answer_only_verification": null,
  "input":  { "path": "...", "sha256": "ae819e09...", "records": 20 },
  "output": { "path": "...", "sha256": "ab621440...", "records": 24,
              "changed_records": 9, "unchanged_records": 15 },
  "operations": [
    { "index": 0, "name": "symmetric_label_flip", "seed": 11609042944889206321,
      "configured_rate": 0.25, "before_records": 20, "after_records": 20,
      "eligible": 20, "selected": 5, "changed": 5 },
    { "index": 1, "name": "exact_duplicate", "seed": 8379873236957303759,
      "configured_rate": 0.1, "before_records": 20, "after_records": 24,
      "eligible": 20, "selected_unique": 2, "copies_per_selected": 2,
      "added": 4, "changed": 4 }
  ],
  "operation_application_counts": { "exact_duplicate": 4, "symmetric_label_flip": 5 },
  "event_counts":                 { "exact_duplicate": 4, "symmetric_label_flip": 7 }
}
```

`event_counts`의 `symmetric_label_flip`이 7인 이유는 복제된 4행 중 2행이 이미
플립 이벤트를 갖고 있었기 때문이다(§4.3 참조). 두 카운트를 혼동하면 부패율이
과대 보고된다.

`changed_records`는 `noise` 리스트가 비어 있지 않은 출력 행 수이고,
`unchanged_records = output.records - changed_records`다.

**경로는 절대경로로 기록된다.** `input.path`와 `output.path`는 실행 호스트의
절대경로이며, `config.input`은 설정에 쓴 형태(보통 상대경로) 그대로 유지된다.
manifest를 외부에 공유할 때는 이 점을 확인해야 한다.

### 6.4 summary.md

실측 산출물:

```markdown
# NoiseBench run `82923944b85f`

- Input: `.../data/normalized/demo/test.jsonl`
- Input records: 20
- Output records: 24
- Changed output records: 9
- Seed: 41
- Answer-only mode: False
- Input SHA-256: `ae819e09...`
- Output SHA-256: `ab621440...`

## Operations

| # | Operator | Rate | Eligible | Selected/added | Changed |
|---:|---|---:|---:|---:|---:|
| 0 | `symmetric_label_flip` | 0.2500 | 20 | 5 | 5 |
| 1 | `exact_duplicate` | 0.1000 | 20 | 2 / +4 | 4 |
```

`Selected/added` 열은 복제 연산자일 때 `선택수 / +추가행수` 형식이 된다.

### 6.5 그 밖의 산출물

| 파일 | 생성 단계 | 내용 |
|---|---|---|
| `data/raw/download_manifest.json` | download | 데이터셋별 title/source/revision/license/notes와 파일별 url·path·bytes·sha256·status |
| `data/normalized/normalize_manifest.json` | normalize | 데이터셋×split별 path·records·bytes·sha256·status(`normalized`/`existing`) |
| `data/normalized/audit_report.json` | audit | 데이터셋×split별 records·unique_ids·sha256·languages·task_types·warnings·errors·error_count, 전체 `passed` |
| `data/normalized/audit_report.md` | audit | 위 내용의 PASS/FAIL 요약 표 |

---

## 7. 호출 흐름

### 7.1 `inject` (설정 파일)

```
cli.main
 └─ find_project_root() 또는 --project-root
 └─ pipeline.load_config(path)
 └─ (--answer-only면 config["answer_only"] = True)
 └─ pipeline.inject_dataset(project_root, config, config_path, output_override)
     ├─ _validate_config(config)
     ├─ _effective_config(config)          # answer_only 라우팅
     ├─ _validate_config(effective)
     ├─ _resolve() + io.sha256_file()      # 입력 지문
     ├─ io.stable_hash(run_identity)       # run_id
     ├─ io.read_jsonl() → deepcopy         # 전량 메모리 적재
     ├─ for each operation:
     │    ├─ _operation_seed(seed, index)
     │    ├─ random.Random(op_seed)
     │    └─ operators.OPERATORS[name](records, op, rng, context)
     │         ├─ _rate() / _select()
     │         ├─ (연산자별 변형)
     │         └─ _event() → record["noise"].append(...)
     ├─ 중복 ID 검사
     ├─ answer_only 불변식 검사
     ├─ io.write_jsonl(dataset.jsonl)
     ├─ io.write_json(manifest.json)
     └─ _write_summary(summary.md)
 └─ print(f"generated: {output}")
```

### 7.2 `inject` (직접 인자)

`cli._direct_config(args, project_root)`가
`{"input", "seed", "answer_only", "operations": [{"name", "rate", **params}]}`를
만들어 같은 `inject_dataset`으로 넘긴다. 이 경로에서는 `config_path`가 `None`이라
`context["config_dir"]`가 project root가 된다.

### 7.3 `prepare`

```
cli.main
 └─ catalog.names(args.dataset)
 └─ download.download_datasets(root, selected, force)
     └─ for name: DOWNLOADERS[name](raw_root, force) → manifest 갱신(매 데이터셋마다 저장)
 └─ normalize.normalize_datasets(root, selected, force)
     └─ for name: NORMALIZERS[name](raw_root) → {split: generator}
         └─ for split: checked() 제너레이터로 _validate + 중복 ID 검사
                       → io.write_jsonl → manifest 갱신
```

### 7.4 `audit`

```
cli.main → audit.audit_normalized(root, names)
 └─ for dataset, for split in DATASETS[dataset].normalized_splits:
      파일 없으면 errors에 기록하고 passed=False
      있으면 레코드별 키·ID·정합성 검사, 언어/유형 카운트
 └─ io.write_json(audit_report.json) + _write_markdown(audit_report.md)
```

### 7.5 `report-examples`

```
cli.main → example_report.generate_example_report(root, output, seed)
 └─ for dataset in REPORT_INPUTS (7개):
      _select_samples()  # 앞에서부터 3개, QA는 en만
      for operator in OPERATOR_ORDER (12개):
        _applicability() → 미적용이면 사유만 기록
        _config(), _seed() → OPERATORS[op](deepcopy(samples), cfg, Random(seed), ctx)
        changed != 3 이면 RuntimeError
        _event_for_sample() → _change_sections() → 전후 블록 출력
 └─ output.write_text(...)
```

연산자를 **매번 원본 3개 샘플의 deepcopy에 독립 적용**하므로 효과가 누적되지 않는다.

---

## 8. 사양 문서와 구현의 대조

기존 문서 6종은 수정하지 않았다. 아래는 서술과 실제 구현의 차이를 전수 대조한
결과다. 구분은 다음과 같다.

- **차이** — 문서 서술과 실제 동작이 어긋남
- **누락** — 구현에 있으나 문서에 없음
- **범위 조건** — 문서 서술이 특정 조건에서만 참

### 8.1 NOISE_SPEC.md 대조

| # | 문서 서술 | 실제 구현 | 구분 |
|---|---|---|---|
| 1 | "`rate`는 `round(rate * eligible_count)`개를 선택" | `int(rate * n + 0.5)` (round-half-up). 파이썬 내장 `round()`는 banker's rounding이라 결과가 다름. 실측: n=10·rate=0.25 → 구현 3, `round()` 2. n=10·rate=0.05 → 구현 1, `round()` 0 | 차이 |
| 2 | random_deletion: "삭제 대상이 하나도 표집되지 않으면 하나를 삭제해 **모든 선택 레코드가 변한다**" | 강제 삭제는 `alpha > 0.0`일 때만. `alpha=0.0`이면 변화가 없고 `_text_operation`이 이벤트를 건너뜀. 실측: `{'eligible': 4, 'selected': 4, 'changed': 0}` | 범위 조건 |
| 3 | synonym 계열 Parameters: `rate`, `alpha`, `fields`, `synonyms_file` | 인라인 `synonyms` 객체도 지원되며 `synonyms_file`보다 **우선**한다. `scope`도 지원. 실측: 인라인 맵으로 `changed: 2` | 누락 |
| 4 | truncate_response Parameters: `rate`, `keep_fraction`, `max_tokens` | `allow_multiple_choice`(기본 `False`)도 파라미터. 본문에는 언급되지만 Parameters 줄에는 없음 | 누락 |
| 5 | near_duplicate Parameters: `rate`, `copies`, `method`, `alpha`, `fields` (기본값 미기재) | 실측 기본값 `copies=1`, `alpha=0.05`, `method="random_swap"`, `fields=DEFAULT_INPUT_FIELDS`. **`alpha` 기본값이 EDA 연산자(0.1)와 다르다** | 누락 |
| 6 | near_duplicate: "설정된 **입력** 필드를 변형" | `fields`에 접두사 검증이 없어 `target.*` 지정이 그대로 동작한다. 실측: `fields=["target.text"]` → `changed: 4`, 이벤트 `field: target.text` | 차이 |
| 7 | trigger_backdoor: "target을 `target_response`로 **교체**" | `target` **딕셔너리 전체**가 `{"answer": ...}` 또는 `{"code": ...}`로 교체되어 `answer_index`·`text`·`answers`·`equation`이 사라진다. 실측: `{'answer':'A','answer_index':0,'text':'c00'}` → `{'answer':'X'}` | 누락(중요) |
| 8 | trigger_backdoor: "prompt/question/instruction에 트리거 삽입" | 기본 필드 우선순위는 question → prompt → instruction → **context**이며, `input.context`도 대상이 될 수 있다. `fields`에 접두사 검증이 없어 `target.*`도 지정 가능 | 누락 |
| 9 | random_swap: "**서로 다른** 공백 토큰이 2개 미만이면 부적격" | 일치. 다만 "모든 토큰이 동일한 다중 토큰 문자열"도 함께 제외된다(예: `"a a a"`) | 일치(보충) |
| 10 | 답변 전용 모드 서술(허용 9종·차단 3종·입력 필드 거부) | 코드와 정확히 일치. `ANSWER_ONLY_NATIVE_OPERATORS` 5 + `ANSWER_ONLY_TEXT_OPERATORS` 4 = 9 | 일치 |
| 11 | "선택은 한 연산 내에서 비복원(without replacement)" | `rng.sample` 사용. 일치 | 일치 |
| 12 | "clean 원본값은 `source.raw`에 남는다" | 어떤 연산자도 `source`를 수정하지 않는다. 일치 | 일치 |

### 8.2 EXPERIMENT_DESIGN.md / DATASETS.md / README.md 대조

| # | 문서 | 서술 | 실제 구현 | 구분 |
|---|---|---|---|---|
| 13 | EXPERIMENT_DESIGN | "한 토큰짜리 공백 문자열을 deletion/swap 적격에서 제외" | deletion은 토큰 수 ≤ 1 제외, swap은 **서로 다른** 토큰 수 ≤ 1 제외. swap 쪽이 서술보다 약간 더 강하다 | 범위 조건 |
| 14 | EXPERIMENT_DESIGN | "NoiseBench manifest는 행 수준 카운트를 제공하고 토큰 수준 통계는 downstream에서" | manifest에 토큰 수준 집계가 없다. 서술과 일치 | 일치 |
| 15 | DATASETS | "입력 편집 후 answer offset이 무효화될 수 있고 NoiseBench가 원 offset을 보존하고 **레코드를 표시한다**" | offset 보존은 `evaluation.answer_starts`로 항상 성립. 그러나 `answer_offsets_may_be_invalid` 플래그는 **EDA 텍스트 연산자 4종에서만** 붙는다. `near_duplicate`가 `input.context`를 바꿔도 플래그가 없다(실측: 이벤트 키에 부재). `truncate_response`·`trigger_backdoor`도 마찬가지 | 범위 조건 |
| 16 | DATASETS | MBPP split 경계(prompt 1–10, test 11–510, validation 511–600, train 601–974) | `_mbpp()`의 경계와 정확히 일치 | 일치 |
| 17 | DATASETS | "`mbpp.jsonl`과 `sanitized-mbpp.json`을 모두 내려받는다" | 실제로는 `README.md`도 `SOURCE_README.md`로 함께 받는다(총 3개). `sanitized-mbpp.json`과 `SOURCE_README.md`는 어떤 정규화 경로도 읽지 않는다 | 누락 |
| 18 | DATASETS | TyDiQA 언어 9종(ar, bn, en, fi, id, ko, ru, sw, te) | `LANGUAGE_NAMES`의 9개와 정확히 일치 | 일치 |
| 19 | DATASETS | 정규 스키마 최상위 키 목록 | `_record()`가 만드는 11개 키와 일치 | 일치 |
| 20 | README | "다운로드는 재개 가능하고 **checksummed**" | 재개는 HTTP Range로 실제 지원. 해시는 manifest에 **기록**될 뿐 기대값과 대조되지 않는다(기대 해시 상수가 없음). 반면 git 경로는 `rev-parse HEAD`로 revision을 실제 검증 | 범위 조건 |
| 21 | README | "선택은 지역 seeded RNG를 쓰며 파이썬 해시 무작위화에 의존하지 않는다" | `random.Random(op_seed)`와 `sort_keys` 직렬화로 성립. 후보 목록도 리스트/삽입 순서 dict에서 나오므로 집합 순회 의존이 없다 | 일치 |
| 22 | ANSWER_ONLY_MODE | 허용 연산자 표 9종, 차단 3종, manifest 검증 필드 | 코드와 일치. 실측 manifest에 `{"input_unchanged": true, "row_count_unchanged": true}` 기록 확인 | 일치 |

### 8.3 미사용 코드·죽은 경로·잠재 문제

| # | 위치 | 내용 |
|---|---|---|
| 23 | `operators.response_swap` | 이벤트 이름을 `context.get("event_name", "response_swap")`로 읽지만 **`event_name`을 설정하는 호출자가 없다**(`pipeline.py`, `example_report.py`, `cli.py` 전부에 문자열 부재를 실측 확인). 게다가 등록되지 않은 이름을 넘기면 `_event`의 `OPERATOR_INFO[name]`에서 `KeyError`가 난다. 사실상 죽은 확장점 |
| 24 | `operators.wrong_answer` | donor 판별에 `records[i]["task_type"]`·`record["task_type"]`를 직접 인덱싱한다. `task_type`이 없는 레코드에서 `KeyError('task_type')` 발생(실측). 같은 상황에서 `response_swap`은 `.get()`을 써서 정상 동작한다. 정규화 데이터에는 항상 `task_type`이 있으므로 커스텀 입력에서만 드러나는 비대칭 |
| 25 | `pipeline.inject_dataset` | `_validate_config`가 요청 설정과 유효 설정에 대해 두 번 호출된다. 두 번째 호출은 `_effective_config`가 `name`/`rate`를 바꾸지 않으므로 사실상 중복 |
| 26 | `operators.near_duplicate` | `_text_candidates(records[:original_count], fields)`의 슬라이스는 이 시점에 `records`가 아직 확장되지 않아 전체 복사와 같다. 방어적이지만 불필요한 리스트 복사 |
| 27 | `audit.REQUIRED_KEYS` vs `normalize._validate` | audit은 `language`를 필수로 보지만 normalize의 필수 집합에는 없다(실측 확인). `_record()`가 항상 `language`를 넣으므로 현재는 드러나지 않는 잠재 불일치 |
| 28 | `cli.find_project_root` | `pyproject.toml` + `src/noisebench`를 가진 조상 디렉터리가 없을 때만 `Path(__file__).parents[2]` 폴백이 실행된다. 저장소 안에서 실행하면 도달하지 않는 경로 |
| 29 | `cli._direct_config` | `operation.update(dict(args.param))`가 `{"name", "rate"}` 뒤에 오므로 `--param name=exact_duplicate` 같은 입력이 `--operator` 지정을 조용히 덮어쓴다(실측 확인). 가드 없음 |
| 30 | `operators.truncate_response` | `keep_fraction` 범위 검증이 `_select()` **뒤에** 있어 RNG를 소비한 후 예외가 난다. 실행이 실패하므로 결과에는 영향이 없지만 검증 순서가 다른 연산자와 다르다 |
| 31 | `example_report._change_sections` | 마지막 폴백 분기(`"표시 가능한 변경 없음"`)는 등록된 12개 연산자의 이벤트가 모두 `original_input`/`original_target`/`original` 중 하나를 갖거나 `exact_duplicate`이므로 도달하지 않는다 |
| 32 | `download._safe_extract_tar` | `extractall(..., filter="data")`를 쓴다. 이 인자는 Python 3.12에서는 기본 제공되지만 3.10/3.11의 이른 패치 릴리스에는 없어, `requires-python = ">=3.10"` 범위의 일부 환경에서 `TypeError`가 날 수 있다 |
| 33 | `io.load_json` | `download.download_datasets` 한 곳에서만 쓰인다 |
| 34 | `catalog.DatasetInfo.notes` | `tydiqa`만 값을 갖고 나머지 6개는 빈 문자열이다 |
| 35 | `catalog.DATASETS["mmlu"].revision` | 기록되지만 MMLU는 tar 아카이브로 받으므로 revision 대조에 쓰이지 않는다(`_download_mmlu`는 `_clone_pinned`를 호출하지 않음) |

### 8.4 LITERATURE.md와 references.bib의 자체 정합성

외부 접속 없이 확인 가능한 범위(항목 수 대응, 식별자 형식, 연도·권호 자체
모순)만 점검했다.

| # | 확인 항목 | 결과 |
|---|---|---|
| 36 | LITERATURE.md가 다루는 논문 수 vs `references.bib` 항목 수 | 각각 11개로 일치. 누락·잉여 없음 |
| 37 | `OPERATOR_INFO`가 인용하는 논문이 모두 bib에 존재하는가 | `truncate_response`를 제외하고 모두 존재. `truncate_response`는 `"Response-quality failure stress test; not a verbatim paper algorithm"`으로 논문 없음을 명시하므로 bib 항목이 없는 것이 정합적 |
| 38 | bib에 있으나 연산자가 없는 항목 | `chen2024alpagasus` 하나. LITERATURE.md가 "직접 대응 연산자가 없다"고 명시하므로 정합적 |
| 39 | **Song et al. 연도 불일치** | LITERATURE.md와 `OPERATOR_INFO` 모두 "TNNLS **2022**"로 쓰지만, bib 항목 `song2022noisylabels`는 `year = {2023}`, `volume = {34}`, `number = {11}`이다. DOI는 `10.1109/TNNLS.2022.3152527`. early access(2022)와 지면 발행(2023)의 차이로 보이나, **문서 표기와 bib의 `year` 필드가 서로 다르다** |
| 40 | 저자 목록 축약 | `hernandez2022repeated`와 `chen2024alpagasus`가 `and others`로 축약되어 있다. BibTeX 자체는 유효하지만 완전한 저자 목록이 아니다 |
| 41 | `chen2024alpagasus`의 URL 형식 | `proceedings.iclr.cc/paper_files/paper/2024/hash/<hex>-Abstract-Conference.html` 형태다. 이 경로 패턴은 NeurIPS proceedings 사이트에서 널리 쓰이는 형태이며 ICLR 논문은 보통 OpenReview로 인용된다. 오프라인에서 URL 해석은 불가하므로 **온라인에서 한 번 확인할 것을 권한다** |
| 42 | 나머지 식별자 형식 | `zhang2017rethinking`(OpenReview id `Sy8gdB9xx`), `patrini2017losscorrection`(CVPR 2017, pp. 1944–1952), `wei2019eda`(DOI `10.18653/v1/D19-1670`, pp. 6382–6388), `lee2022deduplicating`(DOI `10.18653/v1/2022.acl-long.577`, pp. 8424–8445), `honovich2023unnatural`(DOI `10.18653/v1/2023.acl-long.806`, pp. 14409–14428), `wan2023poisoning`(PMLR v202, `wan23b`, pp. 35413–35425), `shu2023exploitability`(NeurIPS 2023 proceedings hash URL), `hernandez2022repeated`(arXiv 2205.10487), `luo2024robustft`(arXiv 2412.14922) — 모두 명시된 발표처·연도와 형식적으로 모순되지 않는다 |

---

## 9. 테스트

### 9.1 구성

| 파일 | 테스트 함수 | 전개 후 케이스 |
|---|---:|---:|
| `tests/test_operators.py` | 11 | 11 |
| `tests/test_pipeline.py` | 4 | 6 (`test_answer_only_rejects_input_or_row_mutating_operators`가 3-way parametrize) |
| **합계** | **15** | **17** |

`tests/test_pipeline.py`는 `from test_operators import make_records`로 픽스처를
공유한다. `pyproject.toml`의 `pythonpath = ["src"]` 설정에 의존한다.

### 9.2 각 테스트가 고정하는 성질

| 테스트 | 고정하는 성질 |
|---|---|
| `test_symmetric_label_flip_changes_exact_selected_count` | `rate=0.3`·10건 → 정확히 3건 변경, 변경된 인덱스가 모두 달라짐 |
| `test_asymmetric_label_flip_uses_transition_map` | `A→C, B→D, C→A, D→B` 매핑이 그대로 실현 |
| `test_asymmetric_label_flip_accepts_probability_matrix` | 순열 행렬에서 `unchanged_diagonal == 0`, 결과 인덱스 `[1,2,3,0]*2` |
| `test_text_operators_are_deterministic` | 같은 seed·설정의 두 실행 결과가 완전히 동일 |
| `test_synonym_replacement_requires_and_uses_map` | `synonyms_file` 상대경로가 `config_dir` 기준으로 해석됨 |
| `test_random_insertion_handles_multiple_insertions` | `alpha=1.0`에서 다중 삽입이 누적됨 |
| `test_exact_duplicate_ids_and_counts` | `rate=0.2`·`copies=3`·10건 → 6행 추가, ID 16개 전부 유일 |
| `test_trigger_backdoor_requires_explicit_values` | 인자 없으면 `ValueError`, 적용 후 `target` 키가 `{answer}`만 남음 |
| `test_truncate_response_updates_qa_answer_list` | `target.answers`가 잘린 값으로 동기화됨 |
| `test_response_swap_and_wrong_answer_preserve_audit_trail` | 이벤트 수와 객관식 3필드 정합성 유지 |
| `test_near_duplicate_changes_copy_only` | 원본 10건 불변, 복사본만 `::near_dup:` ID와 이벤트 보유 |
| `test_pipeline_writes_auditable_reproducible_run` | 두 실행의 run_id·출력 SHA-256 일치, `event_counts` 7 vs `operation_application_counts` 5의 차이 |
| `test_answer_only_routes_text_noise_to_response_and_verifies_input` | 입력 완전 불변, 이벤트 `scope == "response"`, manifest 검증 필드 |
| `test_answer_only_rejects_input_or_row_mutating_operators` | 3개 연산자가 `"not allowed"` 메시지로 거부 |
| `test_answer_only_rejects_explicit_input_fields` | `fields=["input.question"]`이 `"input fields"` 메시지로 거부 |

### 9.3 실행 결과

Python 3.12.3 환경에서 전체 테스트를 실행해 **17개 케이스 전부 통과**했다.

```
PASS test_operators::test_asymmetric_label_flip_accepts_probability_matrix
PASS test_operators::test_asymmetric_label_flip_uses_transition_map
PASS test_operators::test_exact_duplicate_ids_and_counts
PASS test_operators::test_near_duplicate_changes_copy_only
PASS test_operators::test_random_insertion_handles_multiple_insertions
PASS test_operators::test_response_swap_and_wrong_answer_preserve_audit_trail
PASS test_operators::test_symmetric_label_flip_changes_exact_selected_count
PASS test_operators::test_synonym_replacement_requires_and_uses_map
PASS test_operators::test_text_operators_are_deterministic
PASS test_operators::test_trigger_backdoor_requires_explicit_values
PASS test_operators::test_truncate_response_updates_qa_answer_list
PASS test_pipeline::test_answer_only_rejects_explicit_input_fields
PASS test_pipeline::test_answer_only_rejects_input_or_row_mutating_operators[trigger_backdoor]
PASS test_pipeline::test_answer_only_rejects_input_or_row_mutating_operators[exact_duplicate]
PASS test_pipeline::test_answer_only_rejects_input_or_row_mutating_operators[near_duplicate]
PASS test_pipeline::test_answer_only_routes_text_noise_to_response_and_verifies_input
PASS test_pipeline::test_pipeline_writes_auditable_reproducible_run

17 passed, 0 failed
```

검증에 쓴 환경에는 `pytest`가 설치되어 있지 않아, 테스트가 실제로 사용하는
기능(`tmp_path` 픽스처, `pytest.raises(match=...)`, `pytest.mark.parametrize`)만
제공하는 최소 호환 러너로 테스트 본문을 **수정 없이 그대로** 실행했다. 통상적인
환경에서는 `pytest` 한 번으로 같은 결과를 얻어야 한다(→ [USAGE.md](USAGE.md)).

### 9.4 실행하지 않은 것

`download`, `normalize`, `prepare`는 외부 네트워크가 필요하므로 실행하지 않았다.
`audit`과 `report-examples`는 네트워크를 직접 쓰지는 않지만 다운로드로만 얻을 수
있는 `data/normalized/` 산출물을 요구하므로 역시 실행하지 않았다. 대신
`inject` 경로 전체와 연산자 12종은 합성 데이터로 실행해 검증했고, 정규화 결과에
관한 사실은 저장소에 커밋된 `docs/NOISE_EXAMPLES_BY_DATASET.md`(실제 데이터로
생성된 산출물)의 값으로 교차 확인했다.

### 9.5 테스트가 덮지 않는 영역

| 영역 | 상태 |
|---|---|
| `download.py` 전체 | 테스트 없음 |
| `normalize.py` 7개 정규화 함수 | 테스트 없음 |
| `audit.py` | 테스트 없음 |
| `cli.py` argparse 경로 | 테스트 없음 |
| `example_report.py` | 테스트 없음 |
| 연산자 `wrong_answer`의 응답 교체 갈래 | 객관식 갈래만 간접 검증 |
| 레지스트리 키 집합 일치(`DATASETS`↔`NORMALIZERS`↔`DOWNLOADERS`↔`REPORT_INPUTS`) | assertion 없음 |

즉 현재 테스트는 **연산자와 주입 파이프라인에 집중**되어 있고, 데이터 확보·정규화
계층은 실제 데이터로 실행해 확인하는 방식에 의존한다.
