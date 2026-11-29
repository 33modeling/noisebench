# 설계 구조 (Architecture)

이 문서는 NoiseBench의 설계 의도, 구성 요소의 책임 분리, 노이즈 주입
파이프라인의 단계별 데이터 흐름, 재현성(reproducibility) 보장 장치, 그리고
각 설계 결정의 근거를 기술한다. 개별 함수 수준의 구현 설명은
[CODE.md](CODE.md), 실행 절차는 [USAGE.md](USAGE.md)에 있다.

본 문서의 모든 수치와 동작 설명은 `src/noisebench/` 코드를 직접 읽고 실행해
확인한 것이다. 확인 시점의 코드 규모는 다음과 같다.

| 항목 | 실측값 |
|---|---:|
| `src/noisebench/` 파이썬 파일 수 | 11 |
| `src/noisebench/` 총 행 수 | 2,451 |
| 테스트 파일 수 / 테스트 함수 수 | 2 / 15 (parametrize 전개 후 17 케이스) |
| 노이즈 연산자(operator) 수 | 12 |
| 지원 데이터셋 수 | 7 |
| 정규화 split 총 수 | 14 |
| 예시 설정 파일 수 (`configs/examples/`) | 5 |

---

## 1. 목적과 범위

### 1.1 이 저장소가 하는 일

NoiseBench는 **언어 벤치마크에 결정적(deterministic)이고 감사 가능한(auditable)
노이즈를 주입해 데이터 변형본을 생성하는 도구**다. 세 가지를 제공한다.

1. **소스 수집의 고정(pinning)** — 7개 벤치마크를 고정된 commit revision 또는
   고정된 아카이브 URL에서 내려받고, 파일별 SHA-256과 revision을
   `data/raw/download_manifest.json`에 기록한다.
2. **스키마 정규화(normalization)** — 서로 다른 원본 포맷(CSV, JSON, JSONL,
   gzip JSONL, Parquet, SQuAD 중첩 JSON)을 하나의 JSONL 레코드 스키마로 변환하고,
   원본 객체 전체를 `source.raw`에 무손실로 보존한다.
3. **노이즈 주입(injection)** — 설정 파일 또는 CLI 인자로 기술한 연산 목록을
   순서대로 적용하고, 레코드마다 변경 이력을 남기며, 실행 단위 manifest에
   입력·출력 해시와 정확한 카운트를 기록한다.

### 1.2 이 저장소가 하지 않는 일

범위 밖임을 코드 구조로 강제한 항목들이다.

- **모델 학습과 평가를 하지 않는다.** 손실 보정(loss correction), 필터링, 재라벨링
  같은 방어 기법은 downstream 저장소의 책임이다. Patrini et al.의 forward/backward
  correction은 JSON 라벨 편집만으로 표현할 수 없으므로 부패(corruption) 쪽만
  구현한다.
- **생성된 코드나 테스트를 실행하지 않는다.** MBPP·HumanEval의 `code` target을
  변형해도 실행 검증은 하지 않으며, `evaluation.tests` 필드는 손대지 않는다.
- **LLM을 호출하지 않는다.** AutoPoison(Shu et al.)의 oracle 생성, AlpaGasus(Chen
  et al.)의 품질 채점, RobustFT(Luo et al.)의 다중 전문가 재라벨링은 결정적 로컬
  연산자로 구현하지 않는다. 이들은 `docs/LITERATURE.md`에서 "구현하지 않음"으로
  명시된다.
- **instance-dependent 라벨 노이즈를 구현하지 않는다.** 이는 채점 모델이
  필요하므로, 임의 교체로 근사하지 않고 의도적으로 보류한다.

### 1.3 세 계층 데이터 레이아웃

저장소는 데이터를 세 디렉터리로 분리하고, 계층 간 이동은 단방향이다.

```
data/raw/          원본 그대로. 다운로드 후 변경하지 않는다.
   |  normalize
   v
data/normalized/   정규 스키마 JSONL. clean 기준선(baseline).
   |  inject
   v
data/generated/    노이즈 변형본 + manifest.json + summary.md
```

세 디렉터리 모두 `.gitignore`로 추적 제외되며, `.gitkeep`만 커밋된다. 즉
**데이터는 저장소 산출물이 아니라 로컬 연구 산출물**이고, 재현은 파일 복사가
아니라 "고정된 revision + 고정된 설정 + 고정된 seed"의 재실행으로 이뤄진다.

---

## 2. 구성 요소와 책임

### 2.1 모듈 책임 표

| 모듈 | 책임 | 외부 I/O | 다른 모듈 의존 |
|---|---|---|---|
| `catalog.py` | 데이터셋 메타데이터 단일 출처(single source of truth). `DatasetInfo` dataclass와 `DATASETS` 딕셔너리, 이름 선택 파서 `names()` | 없음 | 없음 |
| `io.py` | 원자적 쓰기(atomic write), 해시, JSONL 읽기/쓰기 유틸 | 파일 | 없음 |
| `download.py` | 원본 확보. HTTP 재개 다운로드, tar 안전 추출, revision 고정 git checkout | 네트워크, 파일 | `catalog`, `io` |
| `normalize.py` | 데이터셋별 정규화 함수 7개와 공용 레코드 생성기 `_record()` | 파일 | `catalog`, `io` |
| `audit.py` | 정규화 결과의 스키마·정합성 검사 리포트 | 파일 | `catalog`, `io` |
| `operators.py` | 노이즈 연산자 12개와 논문 출처 표 `OPERATOR_INFO` | 없음(순수 함수) | 없음 |
| `pipeline.py` | 설정 검증, answer-only 변환, 연산 오케스트레이션, manifest/summary 작성 | 파일 | `io`, `operators` |
| `cli.py` | argparse 기반 진입점, 서브커맨드 dispatch, 오류 종료 코드 | stdout/stderr | 위 전부 |
| `example_report.py` | 데이터셋 × 연산자 전후 비교 Markdown 생성기 | 파일 | `io`, `operators` |
| `__main__.py` | `python -m noisebench` 진입점 | 없음 | `cli` |
| `__init__.py` | 패키지 docstring과 `__version__` | 없음 | 없음 |

### 2.2 의존 방향

의존은 한 방향으로만 흐르며 순환(cycle)이 없다.

```
                      cli.py
        ┌───────┬───────┼────────┬─────────────┐
        v       v       v        v             v
   download  normalize  audit  pipeline   example_report
        │       │       │        │             │
        └───────┴───┬───┴────────┴──────┬──────┘
                    v                   v
                catalog.py           io.py / operators.py
```

핵심 성질은 **`operators.py`가 아무것도 import하지 않는 순수 계층**이라는 점이다.
연산자는 `(records, config, rng, context)`를 받아 리스트를 제자리(in-place)에서
변형하고 통계 dict를 반환할 뿐, 파일도 네트워크도 전역 상태도 건드리지 않는다.
그래서 `tests/test_operators.py`는 파이프라인 없이 연산자만 단독 검증할 수 있고,
`example_report.py`도 파이프라인을 우회해 같은 연산자를 직접 호출한다.

### 2.3 확장 지점(registry) 4곳

새 기능은 대부분 딕셔너리 한 곳에 등록하는 방식으로 추가된다.

| 레지스트리 | 위치 | 키 개수 |
|---|---|---:|
| `DATASETS` | `catalog.py` | 7 |
| `DOWNLOADERS` | `download.py` | 7 |
| `NORMALIZERS` | `normalize.py` | 7 |
| `OPERATORS` / `OPERATOR_INFO` | `operators.py` | 12 / 12 |
| `REPORT_INPUTS` / `OPERATOR_ORDER` | `example_report.py` | 7 / 12 |

검증 결과 `DATASETS`, `DOWNLOADERS`, `NORMALIZERS`, `REPORT_INPUTS`의 키 집합은
완전히 일치하고, `OPERATORS`, `OPERATOR_INFO`, `OPERATOR_ORDER`의 키 집합도
완전히 일치한다. 다만 이 일치를 강제하는 assertion이나 테스트는 없으므로,
확장 시 수동으로 맞춰야 한다(→ [USAGE.md](USAGE.md) 확장 절차).

---

## 3. 파이프라인 단계와 데이터 흐름

### 3.1 전체 단계

```
[1] download    catalog의 revision/URL → data/raw/<dataset>/...
                                        → data/raw/download_manifest.json
[2] normalize   data/raw/... → NORMALIZERS[name] → 정규 레코드 스트림
                             → _validate + 중복 ID 검사
                             → data/normalized/<dataset>/<split>.jsonl
                             → data/normalized/normalize_manifest.json
[3] audit       data/normalized/... → 스키마/정합성 검사
                             → data/normalized/audit_report.{json,md}
[4] inject      설정(JSON 또는 CLI) + data/normalized/<...>.jsonl
                             → 연산 0..n-1 순차 적용
                             → data/generated/<run>/dataset.jsonl
                             → data/generated/<run>/manifest.json
                             → data/generated/<run>/summary.md
[5] report-examples  data/normalized/... → 데이터셋 7 × 연산자 12 독립 적용
                             → docs/NOISE_EXAMPLES_BY_DATASET.md
```

`prepare` 서브커맨드는 [1] + [2]를 연달아 실행하는 축약형이다.

### 3.2 inject 단계의 내부 흐름

`pipeline.inject_dataset()`가 오케스트레이터다. 순서가 재현성의 핵심이므로
그대로 옮긴다.

```
 1. _validate_config(config)                 요청 설정 검증
 2. _effective_config(config)                answer_only 라우팅 적용본 생성
 3. _validate_config(effective_config)       변환 후 재검증
 4. input_path 해석 및 존재 확인             상대경로는 project_root 기준
 5. input_sha = sha256_file(input_path)      입력 지문(fingerprint)
 6. run_identity = {schema_version, input_sha256, seed, answer_only, operations}
    run_id = stable_hash(run_identity)       SHA-256 앞 12자리
 7. output_dir 결정                          override > config.output_dir
                                             > data/generated/run-<run_id>
 8. records = 전체 입력을 메모리로 로드(deepcopy)
    original_inputs = {id: deepcopy(input)}  answer_only 사후 검증용 스냅샷
 9. for operation_index, operation in enumerate(operations):
        op_seed = _operation_seed(seed, operation_index)
        rng     = random.Random(op_seed)
        result  = OPERATORS[name](records, operation, rng, context)
        operation_results.append({index, name, seed, configured_rate,
                                  before_records, after_records, **result})
10. 전체 ID 중복 검사 → 중복 시 ValueError로 실행 실패
11. answer_only면 input 불변·행수 불변 재검증 → 실패 시 RuntimeError
12. write_jsonl(output_dir/dataset.jsonl)    정렬된 키로 결정적 직렬화
13. manifest 구성 후 write_json + _write_summary
14. output_dir 반환
```

11번이 저장 **직전**이 아니라 저장 **전**에 있는 점이 중요하다. answer-only
불변식이 깨지면 노이즈 데이터가 디스크에 남지 않는다.

### 3.3 연산자 호출 규약(contract)

모든 연산자는 동일한 시그니처를 가진다.

```python
def operator(records: list[dict],       # 제자리 변형 대상. 행 추가도 허용
             config: dict,              # 해당 연산의 설정 객체 그대로
             rng: random.Random,        # 이 연산 전용 RNG
             context: dict) -> dict:    # {operation_index, operation_seed, config_dir}
```

반환 dict는 manifest의 `operations[i]`에 그대로 병합된다. 공통 키는
`eligible`, `changed`이고, 선택 방식에 따라 `selected` 또는
`selected_unique`/`copies_per_selected`/`added`가 추가되며,
`asymmetric_label_flip`은 `unchanged_diagonal`, `wrong_answer`는
`label_flips`/`response_swaps`를 덧붙인다.

`context["config_dir"]`는 `synonyms_file`의 상대경로 기준점이다. 설정 파일로
실행하면 그 설정 파일이 있는 디렉터리, CLI 직접 실행이면 project root가 된다.
이 덕분에 설정 파일과 동의어 사전을 같은 폴더에 두고 옮겨도 동작한다.

### 3.4 레코드 수준 데이터 흐름

정규 레코드는 11개 최상위 키를 가지며, 각 키는 역할이 다르다.

| 키 | 역할 | 노이즈가 건드리는가 |
|---|---|---|
| `id` | 전역 안정 식별자 | 복제 연산자만 접미사 추가 |
| `dataset`, `subset`, `split` | 출처 좌표 | 아니오 |
| `task_type` | 연산자 적격성 판정 축 | 아니오 |
| `language` | 언어별 분석 축 | 아니오 |
| `input` | 질문/문맥/instruction/prompt/choices | 입력 노이즈 대상 |
| `target` | 정답/코드/수식/인덱스/정답목록 | 응답 노이즈 대상 |
| `evaluation` | 메트릭, 테스트, answer offset 등 평가 제약 | 아니오 |
| `source` | 원본 경로·행·revision·원본 객체 전체 | 아니오 |
| `noise` | 적용된 연산 이벤트 목록 | 연산자가 append |

**`input`과 `target`만이 변형 표면(mutation surface)이고, `source.raw`는 불변
provenance**라는 것이 스키마 설계의 중심 규칙이다. 따라서 어떤 노이즈 실행
결과에서도 원본 값을 되찾을 수 있으며, 되찾는 경로가 두 개다.

1. `source.raw` — 정규화 이전 원본 객체.
2. `noise[i].original_*` — 그 연산 직전 값.

연산이 여러 개 겹쳐 적용된 레코드는 `noise` 리스트가 시간순으로 쌓이므로,
연산별 중간 상태를 역추적할 수 있다.

---

## 4. 재현성 보장 장치

재현성은 하나의 기법이 아니라 6겹의 장치로 구성된다.

### 4.1 계층적 seed 유도

전역 RNG(`random.seed()`)를 절대 쓰지 않는다. 대신 연산마다 독립 RNG를 만든다.

```python
def _operation_seed(run_seed: int, operation_index: int) -> int:
    digest = hashlib.sha256(f"{run_seed}:{operation_index}".encode("ascii")).digest()
    return int.from_bytes(digest[:8], "big")
```

실측 예시(`run_seed=41`): `op0=11609042944889206321`,
`op1=8379873236957303759`. 이 설계의 결과는 다음과 같다.

- 연산 목록의 앞부분을 바꿔도 뒤 연산의 seed는 변하지 않는다(위치 기반이므로
  위치가 유지되는 한 동일).
- 같은 run seed로 여러 번 실행하면 연산별 RNG 상태가 정확히 재현된다.
- 프로세스 전역 상태에 의존하지 않으므로 다른 코드가 `random`을 써도 영향이 없다.

`example_report.py`는 별도 유도식 `_seed(base_seed, dataset, operator)`를 쓴다.
데이터셋·연산자 조합마다 독립 seed를 주어, 보고서의 한 섹션을 수정해도 다른
섹션의 예시가 흔들리지 않게 한다.

### 4.2 실행 정체성(run identity)과 run_id

```python
run_identity = {
    "schema_version": 1,
    "input_sha256":  <입력 파일 SHA-256>,
    "seed":          <run seed>,
    "answer_only":   <bool>,
    "operations":    <answer_only 라우팅이 반영된 유효 연산 목록>,
}
run_id = stable_hash(run_identity)   # sort_keys 직렬화 후 SHA-256 앞 12자
```

여기 **`output_dir`가 포함되지 않는다**는 점이 의도적이다. 같은 실험을 다른
디렉터리에 두 번 생성해도 run_id가 같으므로, 두 결과가 동일 실험임을 이름만으로
확인할 수 있다. `tests/test_pipeline.py`가 정확히 이 성질을 검증한다(두 출력
디렉터리의 run_id와 `dataset.jsonl` SHA-256이 모두 일치).

반대로 `answer_only`와 유효 연산 목록은 포함되므로, `--answer-only`를 켜서
텍스트 연산이 `scope: "response"`로 라우팅되면 run_id가 달라진다.

### 4.3 결정적 직렬화

- `io.write_jsonl()`은 `json.dumps(record, ensure_ascii=False, sort_keys=True)`로
  키를 정렬해 쓴다. 파이썬 dict 삽입 순서가 달라져도 바이트가 같다.
- `io.write_json()`은 `indent=2, sort_keys=True`로 쓴다.
- `io.stable_hash()`는 `sort_keys=True, separators=(",", ":")`로 직렬화한 뒤
  해시한다.

결과적으로 출력 파일의 SHA-256이 재현 가능한 비교 기준이 된다.

### 4.4 원자적 쓰기(atomic write)

`write_jsonl`/`write_json` 모두 같은 디렉터리에 `.{name}.tmp` 임시 파일을 쓰고,
`flush()` + `os.fsync()` 후 `Path.replace()`로 교체한다. 실행이 중간에 죽어도
부분적으로 쓰인 `dataset.jsonl`이 남지 않는다. 다운로드도 같은 원리로
`.part` 파일을 쓴 뒤 교체한다.

### 4.5 입출력 지문(fingerprint)

manifest에 입력 SHA-256과 출력 SHA-256이 모두 기록된다. 정규화 단계의
`normalize_manifest.json`, 다운로드 단계의 `download_manifest.json`, 감사 단계의
`audit_report.json`에도 파일별 SHA-256이 기록되어, raw → normalized → generated
전 구간에 걸쳐 해시 체인을 따라갈 수 있다.

주의할 점: 다운로드 단계는 해시를 **기록**하지만 기대값과 **대조**하지는 않는다.
`catalog.py`에 기대 해시 상수가 없기 때문이다. 반면 git clone 경로
(`_clone_pinned`)는 checkout 후 `git rev-parse HEAD`로 revision 일치를 실제로
검증하고 불일치 시 예외를 던진다.

### 4.6 사후 불변식 검사(post-condition)

두 가지 하드 게이트가 저장 전에 실행된다.

1. **중복 ID 게이트** — 모든 연산 종료 후 `Counter`로 ID 중복을 확인하고,
   중복이 있으면 `ValueError`로 실행을 실패시킨다. 복제 연산자가 만드는 ID는
   `<원본id>::dup:<operation_index>:<copy_index>` 꼴이라 연산 인덱스가 다르면
   충돌하지 않는다. 실측: `exact_duplicate`를 두 번 연속 적용하면 ID가
   `d1`, `d1::dup:0:1`, `d1::dup:1:1`, `d1::dup:0:1::dup:1:1`로 생성되어 충돌하지
   않는다.
2. **answer-only 불변식 게이트** — `answer_only: true`면 행 수 불변과 모든
   레코드의 `input` 불변을 재확인하고, 위반 시 `RuntimeError`를 던지며 아무것도
   쓰지 않는다. 통과하면 manifest에
   `answer_only_verification: {input_unchanged: true, row_count_unchanged: true}`가
   기록된다.

---

## 5. 설계 결정과 근거

| # | 결정 | 근거 | 대가(trade-off) |
|---|---|---|---|
| 1 | 데이터는 커밋하지 않고 revision·설정·seed만 커밋 | 원본 라이선스가 제각각이고 재배포 조건이 다름. 재현은 재실행으로 | 최초 실행에 네트워크가 필요 |
| 2 | `source.raw` 전체 보존 | 정규화 과정에서 어떤 필드도 조용히 버리지 않음. 사후에 다른 정규화가 가능 | 정규화 JSONL 크기가 원본보다 큼 |
| 3 | 노이즈 이벤트에 원본값·신규값을 통째로 저장 | 레코드 단위 감사(audit)가 manifest 없이도 가능 | 출력 크기 증가(실측 예: 20행 입력 9,000 B → 24행 출력 14,303 B, 1.59배) |
| 4 | `rate`는 "선택 비율"이고 선택된 행은 원칙적으로 반드시 변함 | dose-response 실험에서 목표 부패율과 실현 부패율의 괴리를 없애기 위함. `docs/LITERATURE.md`가 이를 "engineering choice"로 명시 | 순수한 확률 과정이 아니므로 논문 수식과 1:1 대응이 아님 |
| 5 | 선택 개수는 `int(rate * n + 0.5)` (round-half-up) | 작은 rate에서 0으로 내려가 실험 셀이 비는 것을 피함. 실측: n=10, rate=0.05 → 1개 선택(파이썬 `round()`는 0) | 파이썬 내장 `round()`의 banker's rounding과 결과가 다름 |
| 6 | 동의어 사전을 사용자가 명시적으로 제공 | WordNet 같은 가변 외부 리소스에 의존하면 실행 결과가 환경에 따라 달라짐 | EDA 논문 대비 어휘 범위가 좁음 |
| 7 | `event_counts`와 `operation_application_counts`를 둘 다 기록 | 복제 연산자가 기존 `noise` 이벤트까지 복사하므로 이벤트 수가 실제 적용 수보다 많아짐 | manifest 필드가 늘어남 |
| 8 | `trigger_backdoor`에 기본 trigger/target을 두지 않음 | 은폐된 기본 백도어가 실수로 생성되는 것을 방지. 두 값 모두 없으면 `ValueError` | 매번 명시해야 함 |
| 9 | answer-only를 연산자별 `scope`가 아닌 실행 단위 모드로도 제공 | 여러 연산을 섞을 때 하나만 실수로 입력을 건드리는 사고를 구조적으로 차단 | 모드와 `scope`가 두 경로로 공존 |
| 10 | 코드·테스트를 절대 실행하지 않음 | 부패된 코드 실행은 호스트 위험. `docs/EXPERIMENT_DESIGN.md`가 격리 샌드박스를 요구 | functional correctness 검증은 downstream 책임 |
| 11 | 연산자를 순수 함수로 유지 | 단위 테스트와 보고서 생성기가 파이프라인 없이 재사용 | 연산자가 파일을 읽어야 하는 경우(`synonyms_file`) `context`로 우회 |
| 12 | 다국어 EDA를 막지 않되 한계를 문서화 | 공백 토큰화가 언어별로 등가가 아니므로 자동 차단보다 명시적 경고가 정확 | 사용자가 언어별 결과를 직접 검토해야 함 |

---

## 6. 기존 문서 지도

`docs/`의 문서 6종은 서로 다른 국면을 담당한다. 새로 추가된 3종을 포함한
전체 지도는 다음과 같다.

| 문서 | 담당 국면 | 답하는 질문 | 대상 독자 |
|---|---|---|---|
| [DATASETS.md](DATASETS.md) | **입력 국면** — 소스와 정규화 | 어떤 벤치마크를 왜 그렇게 정규화했나. 어느 것이 held-out인가 | 실험 설계자 |
| [NOISE_SPEC.md](NOISE_SPEC.md) | **사양 국면** — 연산자 계약 | 각 연산자의 적격성·파라미터·의미는 무엇인가 | 설정 작성자 |
| [LITERATURE.md](LITERATURE.md) | **근거 국면** — 논문 대응 | 이 연산자가 논문의 무엇을 재현하고 무엇을 재현하지 않는가 | 논문 작성자·리뷰어 |
| [EXPERIMENT_DESIGN.md](EXPERIMENT_DESIGN.md) | **실험 국면** — 가드레일 | split 분리, dose grid, baseline, 보고 지표를 어떻게 잡나 | 실험 설계자 |
| [ANSWER_ONLY_MODE.md](ANSWER_ONLY_MODE.md) | **모드 국면** — answer-only | 입력을 고정한 채 응답만 오염시키려면 | 응답 노이즈 실험자 |
| [NOISE_EXAMPLES_BY_DATASET.md](NOISE_EXAMPLES_BY_DATASET.md) | **증거 국면** — 실제 전후 예시 | 실제 레코드가 어떻게 바뀌는가 | 전원(빠른 감각 확인) |
| [ARCHITECTURE.md](ARCHITECTURE.md) (본 문서) | **구조 국면** | 왜 이렇게 나뉘어 있고 재현성은 무엇이 보장하나 | 기여자·감사자 |
| [CODE.md](CODE.md) | **구현 국면** | 어느 함수가 무엇을 하고 기본값은 얼마인가 | 기여자 |
| [USAGE.md](USAGE.md) | **운영 국면** | 어떻게 설치·실행·확장·디버깅하나 | 사용자 |

### 6.1 문서 간 참조 관계

- 연산자 하나를 이해하려면: `NOISE_SPEC.md`(계약) → `CODE.md`(실제 기본값·알고리즘)
  → `NOISE_EXAMPLES_BY_DATASET.md`(실제 전후) 순서가 짧다.
- 논문에 쓸 문장을 만들려면: `LITERATURE.md`(무엇을 주장할 수 있나) →
  `EXPERIMENT_DESIGN.md`(어떤 수치를 보고해야 하나) → manifest의 실제 카운트.
- 사양과 구현이 어긋나는 지점은 `CODE.md` 8절 대조표에 전수 정리되어 있다.
  사양 문서 6종은 수정하지 않고 대조표로만 차이를 드러낸다.

### 6.2 생성된 문서

`NOISE_EXAMPLES_BY_DATASET.md`는 손으로 쓴 문서가 아니라 `report-examples`
서브커맨드의 산출물이다(6,015행, 데이터셋 7개 × 연산자 12개 = 84개 섹션, 그중
13개가 "미적용"). 따라서 **이 파일을 직접 수정하면 안 되고**, 내용을 바꾸려면
`src/noisebench/example_report.py`를 수정한 뒤 재생성해야 한다. 재생성에는
정규화된 데이터가 필요하다.

---

## 7. 아키텍처 한계와 확장 지점

### 7.1 알려진 구조적 한계

| 한계 | 영향 | 위치 |
|---|---|---|
| 입력 전체를 메모리에 로드 | 대형 split(예: MMLU `auxiliary_train`)에서 메모리 사용량이 파일 크기에 비례해 증가. `deepcopy` 2회분(records + original_inputs) | `pipeline.inject_dataset()` |
| `random_swap`의 쌍 후보를 스왑마다 재구성 | 토큰 수에 대해 제곱 비용. 실측: 800 토큰 문서 1건에 5.2초 | `operators._swap_words()` |
| 다운로드 해시를 기록만 하고 대조하지 않음 | 미러가 조용히 바뀌어도 실행은 성공 | `download._download_file()` |
| 공백 토큰 기반 EDA | 한국어·중국어·태국어 등에서 언어적으로 등가가 아님 | `operators._delete_words/_swap_words` |
| answer offset 무효화 표시가 EDA 연산자에만 존재 | `near_duplicate`가 `input.context`를 바꿔도 플래그가 없음 | `operators._text_operation()` |
| `noise` 이벤트가 원문을 통째로 저장 | 긴 context를 가진 데이터셋에서 출력 파일이 크게 팽창 | `operators._event()` |

### 7.2 의도적으로 비워 둔 확장 지점

- **LLM provider 인터페이스** — AutoPoison 스타일의 oracle 응답 생성.
  현재는 사전 생성한 응답을 `trigger_backdoor`의 `target_response`로 넣는 우회만
  가능하다.
- **언어별 tokenizer** — EDA 연산자가 공백 대신 언어별 분절기를 쓰도록 하는 확장.
  `_delete_words`/`_swap_words`가 `str -> str` 순수 함수이므로 교체 지점이 좁다.
- **instance-dependent 노이즈** — 난이도·모호성 점수에 조건화된 라벨 부패.
  채점기 의존이 생기므로 결정성 보장 방식을 먼저 정해야 한다.
- **기대 해시 상수** — `DatasetInfo`에 파일별 기대 SHA-256을 넣어 다운로드
  대조를 강제하는 확장.
- **실행 샌드박스** — 코드 생성 데이터셋의 functional correctness 검증.
  현재 저장소 범위 밖으로 명시되어 있다.

---

## 8. 요약

NoiseBench의 구조는 세 가지 규칙으로 압축된다.

1. **원본은 불변, 변형 표면은 `input`/`target`뿐.** `source.raw`와 `evaluation`은
   어떤 연산자도 건드리지 않는다.
2. **무작위성은 전부 유도된다.** run seed → 연산 인덱스별 seed → 연산 전용
   `random.Random`. 전역 RNG와 해시 무작위화에 의존하지 않는다.
3. **모든 변경은 두 층위로 기록된다.** 레코드의 `noise` 이벤트(무엇이 어떻게)와
   실행의 manifest(얼마나·어떤 해시로). 두 층위의 카운트가 다를 수 있고, 그
   차이 자체가 정보다(복제 연산자의 이벤트 승계).

## 구현 구조와 검증 경로

Reproducible paper-grounded noise injection for language benchmarks


### 실행과 구성

`src/noisebench/__main__.py`, `src/noisebench/cli.py`, `pyproject.toml`, `src/noisebench/__init__.py`, `src/noisebench/audit.py`, `src/noisebench/catalog.py`, `src/noisebench/download.py`, `src/noisebench/example_report.py`

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `src/noisebench/cli.py` | `find_project_root`, `_parse_param`, `build_parser`, `_direct_config`, `main` |
| `src/noisebench/audit.py` | `_has_target`, `audit_normalized`, `_write_markdown` |
| `src/noisebench/catalog.py` | `DatasetInfo`, `names` |
| `src/noisebench/download.py` | `_download_file`, `_safe_extract_tar`, `_clone_pinned`, `_download_mmlu`, `_download_bbh` |
| `src/noisebench/example_report.py` | `_seed`, `_input_field`, `_config`, `_applicability`, `_select_samples` |
| `src/noisebench/io.py` | `sha256_file`, `stable_hash`, `read_jsonl`, `write_jsonl`, `write_json` |

### 소스 배치

추적 파일이 있는 주요 경로는 `src/`, `docs/`, `data/`입니다.

### 변경 검증

관련 검사는 `tests/test_operators.py`, `tests/test_pipeline.py`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`docs/EXPERIMENT_DESIGN.md`

### 적용 문서

- `docs/ARCHITECTURE.md` (429행)

### 구성요소 간 처리 흐름

- `src/noisebench/cli.py:97` · `main` → {`build_parser`, `find_project_root`, `_direct_config`}
- `src/noisebench/audit.py:33` · `audit_normalized` → {`_write_markdown`, `_has_target`}
- `src/noisebench/download.py:121` · `_download_mmlu` → {`_download_file`, `_safe_extract_tar`}
- `src/noisebench/example_report.py:133` · `_block` → {`_clip`}

### 테스트로 고정한 동작

- test_symmetric_label_flip_changes_exact_selected_count (`tests/test_operators.py`)
- test_asymmetric_label_flip_uses_transition_map (`tests/test_operators.py`)
- test_pipeline_writes_auditable_reproducible_run (`tests/test_pipeline.py`)

검토 기준 커밋은 `4454037d8eed9fc1149f0b8f53e889e5dc9f5ca4`입니다.
