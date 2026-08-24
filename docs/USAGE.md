# 사용 방법 (Usage)

설치부터 대표 실행 경로, CLI·설정 키 전체 목록, 새 노이즈 유형·새 데이터셋 추가
절차, 결과 재현 절차, 문제 해결까지 다룬다. 설계 배경은
[ARCHITECTURE.md](ARCHITECTURE.md), 구현 상세는 [CODE.md](CODE.md)를 참조한다.

이 문서의 모든 경로는 **저장소 루트 기준 상대경로**다. 명령은 저장소 루트에서
실행한다고 가정한다.

---

## 1. 설치

### 1.1 요구사항

| 항목 | 값 |
|---|---|
| Python | 3.10 이상 (`pyproject.toml`의 `requires-python`) |
| 필수 의존성 | `pyarrow>=17` — TyDiQA parquet 읽기에만 사용 |
| 개발 의존성 | `pytest>=8`, `ruff>=0.6` |
| 외부 도구 | `git` — BBH·SVAMP·XQuAD를 고정 revision으로 clone할 때 필요 |
| 네트워크 | `download`/`normalize`/`prepare` 최초 실행에 필요 |

노이즈 주입(`inject`)만 쓰고 정규화 JSONL을 이미 갖고 있다면 표준 라이브러리만으로
동작한다. `pyarrow`는 TyDiQA 정규화 시점에 지연 import된다.

### 1.2 설치 절차

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
```

`.venv/`는 `.gitignore`에 포함되어 있다. 설치가 끝나면 콘솔 스크립트
`.venv/bin/noisebench`가 생기며, 다음 두 형태는 동일하다.

```bash
.venv/bin/noisebench <subcommand> ...
.venv/bin/python -m noisebench <subcommand> ...
```

### 1.3 설치 확인

```bash
.venv/bin/noisebench list-operators
.venv/bin/noisebench list-datasets
```

두 명령은 데이터가 없어도 동작한다. `list-operators`는 연산자 12개를
`이름 / 논문과의 관계 / 참고 논문` 3열로, `list-datasets`는 데이터셋 7개를
`이름 / task_type / 제목` 3열로 출력한다.

### 1.4 테스트 실행

```bash
.venv/bin/pytest
```

`pyproject.toml`에 `pythonpath = ["src"]`, `testpaths = ["tests"]`가 설정되어 있어
인자 없이 실행하면 된다. 현재 테스트는 15개 함수 / 17개 케이스이며 전부 통과하는
것이 정상이다(검증 결과는 [CODE.md](CODE.md) 9.3절).

린터를 쓰려면:

```bash
.venv/bin/ruff check .
```

---

## 2. 대표 실행 경로

### 2.1 데이터 준비 (네트워크 필요)

```bash
.venv/bin/noisebench prepare
```

`prepare`는 `download --dataset all` 후 `normalize --dataset all`과 같다.
다운로드는 이어받기가 되고, 완성된 파일은 재실행해도 건드리지 않는다.
특정 데이터셋만 준비하려면:

```bash
.venv/bin/noisebench prepare --dataset mmlu,xquad
```

준비 후 정규화 결과를 감사한다.

```bash
.venv/bin/noisebench audit --dataset all
```

산출물은 `data/normalized/audit_report.json`과 `audit_report.md`다. 마크다운
리포트 첫 줄에 전체 PASS/FAIL이 나온다.

### 2.2 설정 파일로 노이즈 주입

```bash
.venv/bin/noisebench inject --config configs/examples/mmlu_label_noise.json
```

출력은 `generated: <출력 디렉터리>` 한 줄이고, 디렉터리에는 항상 세 파일이 생긴다.

```
dataset.jsonl    노이즈가 적용된 정규 레코드
manifest.json    설정 전체, 입출력 SHA-256, 연산별 정확한 카운트, run_id
summary.md       사람이 읽는 요약과 연산 표
```

### 2.3 단일 연산자를 인자로 주입

```bash
.venv/bin/noisebench inject \
  --input data/normalized/mmlu/test.jsonl \
  --operator symmetric_label_flip \
  --rate 0.30 \
  --seed 42 \
  --output-dir data/generated/mmlu-symmetric-r30-s42
```

연산자별 추가 파라미터는 `--param KEY=JSON_VALUE`로 넘긴다. 여러 번 반복할 수 있다.

```bash
.venv/bin/noisebench inject \
  --input data/normalized/xquad/test.jsonl \
  --operator random_deletion \
  --rate 0.15 \
  --param 'alpha=0.1' \
  --param 'fields=["input.question"]' \
  --seed 41
```

`--output-dir`를 생략하면 `data/generated/run-<run_id>`에 저장된다.

### 2.4 답변 전용(answer-only) 주입

입력(질문·문맥·prompt)을 그대로 두고 정답/응답만 오염시킨다.

```bash
.venv/bin/noisebench inject \
  --input data/normalized/mbpp/train.jsonl \
  --operator random_deletion \
  --rate 0.10 \
  --param 'alpha=0.15' \
  --answer-only \
  --seed 42 \
  --output-dir data/generated/mbpp-answer-delete-r10-s42
```

설정 파일에서는 최상위 `"answer_only": true`를 쓴다
(`configs/examples/mbpp_answer_only.json` 참조). 자세한 규칙은
[ANSWER_ONLY_MODE.md](ANSWER_ONLY_MODE.md)에 있다.

### 2.5 전후 비교 보고서 재생성

```bash
.venv/bin/noisebench report-examples \
  --output docs/NOISE_EXAMPLES_BY_DATASET.md \
  --seed 20260814
```

정규화된 데이터 7종이 모두 있어야 한다. 이 명령은 `docs/NOISE_EXAMPLES_BY_DATASET.md`를
덮어쓴다. 보고서를 손으로 고치면 다음 재생성 때 사라지므로, 내용을 바꾸려면
`src/noisebench/example_report.py`를 고쳐야 한다.

### 2.6 dose-response 그리드 예시

`docs/EXPERIMENT_DESIGN.md`가 권하는 0/5/10/20/30% 그리드를 여러 seed로 돌리는
형태는 다음과 같다.

```bash
for rate in 0.00 0.05 0.10 0.20 0.30; do
  for seed in 1 2 3; do
    .venv/bin/noisebench inject \
      --input data/normalized/mmlu/test.jsonl \
      --operator symmetric_label_flip \
      --rate "$rate" --seed "$seed" \
      --output-dir "data/generated/mmlu-sym-r${rate}-s${seed}"
  done
done
```

`rate=0.00`도 정상적으로 실행되어 입력과 동일한 `dataset.jsonl`과 카운트가 0인
manifest를 만든다(실측: 20행 입력 → 20행 출력, `changed_records: 0`,
`event_counts: {}`). clean baseline을 같은 파이프라인으로 만들 수 있다는 뜻이다.

---

## 3. CLI 전체 레퍼런스

### 3.1 공통 옵션

| 옵션 | 타입 | 기본값 | 의미 |
|---|---|---|---|
| `--project-root` | path | 자동 탐지 | 저장소 루트 강제 지정. 미지정 시 현재 디렉터리부터 위로 올라가며 `pyproject.toml`과 `src/noisebench`가 함께 있는 디렉터리를 찾는다 |

오류가 나면 `error: <메시지>`를 stderr에 출력하고 **종료 코드 2**로 끝난다
(`TypeError`, `ValueError`, `FileNotFoundError`, `RuntimeError` 대상).

### 3.2 서브커맨드 7종

| 서브커맨드 | 옵션 | 기본값 | 설명 |
|---|---|---|---|
| `download` | `--dataset` | `all` | `all`, 단일 이름, 또는 쉼표 목록 |
| | `--force` | `false` | 이미 받은 파일도 다시 받고 tar를 다시 푼다 |
| `normalize` | `--dataset` | `all` | 동일 |
| | `--force` | `false` | 기존 정규화 JSONL을 다시 생성 |
| `prepare` | `--dataset`, `--force` | `all`, `false` | download 후 normalize |
| `audit` | `--dataset` | `all` | (`--force` 없음) |
| `report-examples` | `--output` | `docs/NOISE_EXAMPLES_BY_DATASET.md` | 상대경로는 project root 기준 |
| | `--seed` | `20260814` | 보고서 base seed |
| `inject` | `--config` | 없음 | 설정 JSON 경로 |
| | `--input` | 없음 | `--config` 없을 때 필수 |
| | `--operator` | 없음 | `--config` 없을 때 필수. 12개 중 하나 |
| | `--rate` | `0.0` | `[0, 1]` |
| | `--seed` | `0` | run seed |
| | `--answer-only` | `false` | 켜면 답변 전용 모드 |
| | `--param KEY=JSON` | `[]` | 반복 가능. 연산 객체에 병합 |
| | `--output-dir` | 없음 | 설정의 `output_dir`와 기본 규칙을 모두 덮어씀 |
| `list-datasets` | 없음 | — | 데이터셋 7종 출력 |
| `list-operators` | 없음 | — | 연산자 12종 출력 |

### 3.3 `--param` 값 파싱 규칙

값은 JSON으로 파싱을 시도하고, 실패하면 원문 문자열로 취급한다. 실측 결과:

| 입력 | 키 | 값 | 타입 |
|---|---|---|---|
| `alpha=0.15` | `alpha` | `0.15` | float |
| `copies=2` | `copies` | `2` | int |
| `same_task_type=false` | `same_task_type` | `False` | bool |
| `fields=["input.question"]` | `fields` | `['input.question']` | list |
| `method=random_swap` | `method` | `'random_swap'` | str (JSON 파싱 실패 → 원문) |
| `trigger=[TRIG]` | `trigger` | `'[TRIG]'` | str (JSON 파싱 실패 → 원문) |

주의할 점 두 가지.

- 셸에서 대괄호·따옴표가 먹히지 않도록 작은따옴표로 감싼다.
- `--param name=...`은 `--operator` 지정을 조용히 덮어쓴다. 예약 키
  `name`과 `rate`에는 `--param`을 쓰지 않는다.

### 3.4 `--config`와 `--answer-only` 조합

`--config`와 `--answer-only`를 함께 주면 설정 파일의 `answer_only` 값이 `true`로
**덮어써진다**. 반대로 설정에 `"answer_only": true`가 있을 때 CLI로 이를 끌 수는
없다. 실측: `"answer_only": false`인 설정 + `--answer-only` → manifest에
`answer_only: true`, `answer_only_verification` 기록.

---

## 4. 설정 키 전체 목록

### 4.1 최상위

| 키 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `input` | string | **필수** | — |
| `operations` | array | **필수** (비어 있으면 오류) | — |
| `seed` | int | 아니오 | `0` |
| `answer_only` | bool | 아니오 | `false` |
| `output_dir` | string | 아니오 | `data/generated/run-<run_id>` |

`input`과 `output_dir`의 상대경로는 project root 기준으로 해석된다.
목록에 없는 최상위 키는 검증되지 않고 manifest의 `config`에 그대로 실린다.

### 4.2 연산 객체 (연산자별 파라미터·기본값)

모든 연산자에 `name`(필수)과 `rate`(기본 `0.0`, 범위 `[0, 1]`)가 있다.

| 연산자 | 파라미터 | 기본값 | 비고 |
|---|---|---|---|
| `symmetric_label_flip` | — | — | 객관식 전용 |
| `asymmetric_label_flip` | `transition` | `{}` | `{"A": "C"}` 또는 `{"0": 2}` |
| | `transition_matrix` | `None` | K×K 리스트 또는 라벨 키 객체. 있으면 `transition`보다 우선 |
| `response_swap` | `same_task_type` | `true` | donor를 같은 task_type으로 제한 |
| `wrong_answer` | — | — | 객관식은 라벨 플립, 그 외는 응답 교체 |
| `truncate_response` | `keep_fraction` | `0.5` | 문자 비율. 범위 `[0, 1)` |
| | `max_tokens` | `None` | 지정 시 토큰 절단이 우선 |
| | `allow_multiple_choice` | `false` | 켜야 객관식도 대상 |
| `random_deletion` | `alpha` | `0.1` | 토큰별 삭제 확률 |
| | `scope` | `"input"` | `input` 또는 `response` |
| | `fields` | scope별 기본 목록 | 접두사가 scope와 맞아야 함 |
| `random_swap` | `alpha` | `0.1` | 스왑 횟수 = `max(1, round(alpha·n))` |
| | `scope`, `fields` | `"input"`, 기본 목록 | 위와 동일 |
| `synonym_replacement` | `alpha` | `0.1` | 교체 토큰 수 상한 비율 |
| | `synonyms` | `None` | 인라인 맵. 있으면 파일보다 우선 |
| | `synonyms_file` | `None` | 상대경로는 **설정 파일 위치** 기준 |
| | `scope`, `fields` | `"input"`, 기본 목록 | |
| `random_insertion` | `synonym_replacement`와 동일 | 동일 | 교체 대신 삽입 |
| `exact_duplicate` | `copies` | `1` | 1 이상 |
| `near_duplicate` | `copies` | `1` | 1 이상 |
| | `alpha` | **`0.05`** | EDA 연산자의 `0.1`과 다름 |
| | `method` | `"random_swap"` | `random_swap` 또는 `random_deletion` |
| | `fields` | 입력 기본 목록 | 접두사 검증 없음 |
| `trigger_backdoor` | `trigger` | **필수** | 빈 문자열 불가 |
| | `target_response` | **필수** | |
| | `position` | `"append"` | `append` 또는 `prepend` |
| | `fields` | 입력 기본 목록 | 접두사 검증 없음 |

### 4.3 기본 필드 우선순위

`fields`를 지정하지 않으면 아래 순서로 **존재하는 첫 필드 하나**만 대상이 된다.

```
입력(scope="input")      input.question → input.prompt → input.instruction → input.context
응답(scope="response")   target.code → target.answer → target.text → target.equation
```

한 레코드에서 두 필드가 동시에 변형되지는 않는다. 특정 필드를 겨냥하려면
`fields`를 명시한다.

### 4.4 답변 전용 모드에서의 제약

| 항목 | 규칙 |
|---|---|
| 허용 연산자 9종 | `symmetric_label_flip`, `asymmetric_label_flip`, `response_swap`, `wrong_answer`, `truncate_response`, `random_deletion`, `random_swap`, `synonym_replacement`, `random_insertion` |
| 차단 연산자 3종 | `exact_duplicate`, `near_duplicate`, `trigger_backdoor` → `... is not allowed when answer_only=true` |
| 텍스트 연산자 `scope` | 자동으로 `"response"`가 주입된다. 명시적으로 `"input"`을 쓰면 오류 |
| `fields` | `target.`으로 시작하지 않으면 오류 |
| 사후 검증 | 모든 `input`과 행 수가 불변인지 확인. 실패 시 아무것도 쓰지 않고 `RuntimeError` |

---

## 5. 산출물 읽는 법

### 5.1 어떤 수치를 보고할 것인가

manifest에는 비슷해 보이지만 의미가 다른 카운트가 여럿 있다. 혼동하면 부패율이
잘못 보고된다.

| 필드 | 의미 | 언제 쓰나 |
|---|---|---|
| `operations[i].eligible` | 그 연산 실행 시점의 적격 레코드 수 | 분모 |
| `operations[i].selected` | 선택된 레코드 수 | rate가 실제로 몇 건을 골랐는지 |
| `operations[i].changed` | 실제로 바뀐(또는 추가된) 수 | 분자 |
| `operations[i].unchanged_diagonal` | 전이 행렬 대각이 뽑혀 안 바뀐 수 | 비대칭 플립 보고 필수 |
| `operations[i].label_flips` / `response_swaps` | `wrong_answer`의 두 갈래 내역 | 혼합 데이터셋 분리 보고 |
| `operations[i].selected_unique` / `copies_per_selected` / `added` | 복제 연산의 3요소 | 중복 조건 보고 필수 |
| `operation_application_counts[op]` | 연산자별 **실제 적용 횟수** 합 | **부패율 계산에는 이것** |
| `event_counts[op]` | 출력 전체의 이벤트 수 | 복제로 승계된 이벤트 포함. 적용 횟수보다 클 수 있음 |
| `output.changed_records` | `noise`가 비어 있지 않은 출력 행 수 | 여러 연산이 겹친 행은 1로 셈 |

실측 예: 대칭 플립 5건 후 2행을 2배 복제하면
`operation_application_counts.symmetric_label_flip == 5`이지만
`event_counts.symmetric_label_flip == 7`이 된다.

### 5.2 레코드 단위 감사

`dataset.jsonl`의 각 행에서 `noise` 리스트를 보면 적용 순서대로 이벤트가 쌓여
있다. 이벤트마다 `operator`, `operation_index`, `operation_seed`, `paper`,
`relationship`과 연산자별 전후 값이 들어 있으므로 manifest 없이도 그 행에 무슨
일이 있었는지 복원할 수 있다. 원본은 `source.raw`에 그대로 남아 있다.

특정 연산자가 적용된 행만 뽑는 예:

```bash
python3 -c '
import json,sys
for line in open(sys.argv[1]):
    r = json.loads(line)
    if any(e["operator"] == sys.argv[2] for e in r["noise"]):
        print(r["id"])
' data/generated/<run>/dataset.jsonl symmetric_label_flip
```

### 5.3 manifest의 경로 필드

`input.path`와 `output.path`는 **실행 호스트의 절대경로**로 기록된다.
`config.input`은 설정에 쓴 형태(보통 상대경로)를 유지한다. manifest를 저장소나
논문 부록에 싣기 전에 이 두 필드를 확인한다.

---

## 6. 새 노이즈 유형 추가 절차

`src/noisebench/operators.py` 한 파일에서 대부분 끝난다.

### 1단계 — 연산자 함수 작성

```python
def my_operator(
    records: list[dict[str, Any]],
    config: dict[str, Any],
    rng: random.Random,
    context: dict[str, Any],
) -> dict[str, Any]:
    eligible = [i for i, record in enumerate(records) if <적격 조건>]
    selected = _select(eligible, _rate(config), rng)
    strength = float(config.get("strength", 0.1))      # 기본값을 명시
    if not 0.0 <= strength <= 1.0:
        raise ValueError("strength must be in [0, 1]")
    changed = 0
    for index in selected:
        record = records[index]
        original = copy.deepcopy(record["target"])     # 또는 대상 필드
        <변형>
        changed += 1
        _event(
            record,
            name="my_operator",
            operation_index=context["operation_index"],
            operation_seed=context["operation_seed"],
            detail={"original_target": original,
                    "new_target": copy.deepcopy(record["target"])},
        )
    return {"eligible": len(eligible), "selected": len(selected), "changed": changed}
```

지켜야 할 규약:

- **무작위성은 인자로 받은 `rng`만 사용한다.** `random` 모듈 함수를 직접 부르면
  재현성이 깨진다.
- `records`를 제자리에서 수정한다. 행을 추가할 때는 새 `id`가 유일해야 하며,
  `operation_index`를 ID에 포함하는 것이 관례다
  (`f"{source['id']}::mytag:{context['operation_index']}:{k}"`).
- 반환 dict에 `eligible`과 `changed`를 반드시 포함한다. `changed`는 manifest의
  `operation_application_counts`에 합산된다.
- 파일을 읽어야 하면 `context["config_dir"]`를 상대경로 기준으로 쓴다
  (`_load_synonyms`가 예시).
- 이벤트 detail은 `original_*`/`new_*` 또는 `original`/`new` 형태를 따르는 것이
  좋다. `example_report._change_sections`가 이 형태를 인식해 전후 블록을 만든다.

### 2단계 — 논문 출처 등록

`OPERATOR_INFO`에 항목을 추가한다. 이것이 없으면 `_event()`가 `KeyError`로 죽는다.

```python
"my_operator": {
    "paper": "<저자 (학회 연도)> 또는 논문 알고리즘이 아님을 명시",
    "relationship": "adapted",   # direct_adaptation / direct_corruption_model /
                                 # adapted / adapted_from_augmentation /
                                 # direct_intervention / adapted_inverse_stress_test /
                                 # controlled_simplification
},
```

`relationship`은 정직하게 고른다. 논문이 노이즈 생성 절차를 명시하지 않았다면
`direct_*`를 쓰지 않는다. 근거는 `docs/LITERATURE.md`에 문단으로 남기고,
새 논문이면 `references.bib`에 항목을 추가한다.

### 3단계 — 디스패치 테이블 등록

파일 끝 `OPERATORS` 딕셔너리에 `"my_operator": my_operator`를 추가한다.
`OPERATOR_INFO`와 `OPERATORS`의 키 집합이 일치해야 한다(현재 이를 강제하는
assertion은 없다).

### 4단계 — 답변 전용 모드 분류

`src/noisebench/pipeline.py`에서 결정한다.

- 응답만 바꾸는 연산자 → `ANSWER_ONLY_NATIVE_OPERATORS`에 추가
- `scope`를 받는 텍스트 연산자 → `ANSWER_ONLY_TEXT_OPERATORS`에 추가
- 입력이나 행 수를 바꾸는 연산자 → **어디에도 넣지 않는다**. 자동으로 거부된다

### 5단계 — 보고서 반영

`src/noisebench/example_report.py`에서:

- `OPERATOR_ORDER`에 이름 추가
- 필요하면 `_config()`에 시연용 파라미터 분기 추가
- 데이터셋별 적용 불가 조건이 있으면 `_applicability()`에 사유와 함께 추가

보고서는 `rate=1.0`으로 샘플 3개를 모두 바꿔야 하며, 그렇지 않으면
`RuntimeError`가 난다. 적용 불가라면 `_applicability()`에서 미리 걸러야 한다.

### 6단계 — 테스트와 문서

`tests/test_operators.py`에 최소 두 가지를 넣는다.

1. 결정성 — 같은 seed·설정으로 두 번 실행한 결과가 동일한가
2. 카운트 — `rate`에 대해 `eligible`/`selected`/`changed`가 기대값과 맞는가

문서는 `docs/NOISE_SPEC.md`(계약과 파라미터), `docs/LITERATURE.md`(논문 관계),
그리고 필요 시 `README.md`의 연산자 그룹 목록을 갱신한다.

---

## 7. 새 데이터셋 추가 절차

레지스트리 4곳에 같은 키를 등록하는 것이 핵심이다.

### 1단계 — `src/noisebench/catalog.py`

```python
"mydata": DatasetInfo(
    name="mydata",
    title="<공식 제목>",
    task_type="<multiple_choice | reasoning | math_word_problem | code_generation | extractive_qa>",
    source="<공식 저장소 또는 배포 URL>",
    revision="<commit 해시 또는 배포 revision>",
    license="<라이선스 표기>",
    normalized_splits=("train", "test"),
    notes="<미러를 쓰는 등 특이사항>",
),
```

`normalized_splits`는 `audit`이 검사할 split 목록이자 정규화가 만들어야 할
파일 목록이다.

### 2단계 — `src/noisebench/download.py`

```python
def _download_mydata(root: Path, force: bool) -> list[dict[str, Any]]:
    info = DATASETS["mydata"]
    return [_clone_pinned(info.source + ".git", info.revision or "",
                          root / "mydata" / "repo", force)]
```

선택지는 셋이다.

- git 저장소 → `_clone_pinned` (revision을 `rev-parse`로 실제 검증한다)
- 단일 파일 → `_download_file` (재개·재시도 지원)
- 아카이브 → `_download_file` + `_safe_extract_tar`

그리고 `DOWNLOADERS`에 등록한다. 공식 URL을 못 쓰고 미러를 쓴다면, TyDiQA
처리처럼 사유와 원래 URL을 manifest 항목에 남기는 것이 좋다.

### 3단계 — `src/noisebench/normalize.py`

```python
def _mydata(raw_root: Path) -> dict[str, Iterable[dict[str, Any]]]:
    path = raw_root / "mydata" / "repo" / "data.json"

    def rows(split: str) -> Iterator[dict[str, Any]]:
        for row_index, raw in enumerate(...):
            yield _record(
                record_id=f"mydata:{split}:{row_index}",
                dataset="mydata", subset="...", split=split,
                task_type="...", language="en",
                input_data={"instruction": "...", "question": "..."},
                target={"answer": "..."},
                evaluation={"metric": "exact_match"},
                source_path=str(path.relative_to(raw_root)),
                source_row=row_index,
                raw=raw,
            )

    return {split: rows(split) for split in DATASETS["mydata"].normalized_splits}
```

지켜야 할 규약:

- **제너레이터를 반환한다.** `normalize_datasets`가 스트리밍으로 검증하며 쓴다.
- `record_id`는 `<dataset>:<split>:<source key>` 형식으로 전역 유일해야 한다.
  split 내 중복은 실행 중 `ValueError`로 잡힌다.
- `raw`에 원본 객체를 통째로 넘긴다. 어떤 필드도 버리지 않는다.
- 평가에 필요한 정보(테스트, answer offset, entry point 등)는 `evaluation`에
  넣는다. 노이즈 연산자는 `evaluation`을 건드리지 않는다.
- 객관식이면 `target`에 `answer`/`answer_index`/`text` 3필드를 정합적으로 채운다.
  `audit`이 세 값의 일관성을 검사한다.
- 루프 변수를 클로저에 가두지 않도록 기본 인자 바인딩
  (`def rows(path: Path = path, split: str = split)`)을 쓴다. `_tydiqa`가 예시다.

그리고 `NORMALIZERS`에 등록한다.

### 4단계 — `src/noisebench/example_report.py`

`REPORT_INPUTS`에 `"mydata": "data/normalized/mydata/test.jsonl"`을 추가한다.
필요하면 `_applicability()`에 데이터셋별 미적용 사유를 추가한다. 예를 들어
객관식이 아니면 라벨 플립은 자동으로 부적격이 되지만, 보고서에 이유를 남기려면
여기에 명시해야 한다.

### 5단계 — 검증과 문서

```bash
.venv/bin/noisebench prepare --dataset mydata
.venv/bin/noisebench audit --dataset mydata
```

`audit_report.md`가 PASS인지, `records`와 `unique_ids`가 같은지 확인한다.
그 다음 `docs/DATASETS.md`에 목적·출처·split·필드·노이즈 주의사항·라이선스를
추가하고, 학습용인지 held-out인지 `docs/EXPERIMENT_DESIGN.md`의 역할 표에 반영한다.

---

## 8. 결과 재현 절차

### 8.1 재현에 필요한 것

데이터 파일을 주고받을 필요가 없다. 다음 네 가지면 충분하다.

1. 저장소 커밋 (`catalog.py`의 revision 고정값 포함)
2. 설정 파일 또는 CLI 인자
3. run seed
4. 입력 파일의 SHA-256 (manifest의 `input.sha256`)

### 8.2 절차

```bash
# 1. 동일 커밋 체크아웃 후 설치
.venv/bin/pip install -e '.[dev]'

# 2. 고정 revision으로 원본 확보 및 정규화
.venv/bin/noisebench prepare --dataset <필요한 것만>

# 3. 입력 지문 대조 — 원본 manifest의 input.sha256과 같아야 한다
sha256sum data/normalized/<dataset>/<split>.jsonl

# 4. 같은 설정과 seed로 재실행
.venv/bin/noisebench inject --config <설정 파일>

# 5. 출력 지문 대조
```

5단계 대조는 새 manifest의 `run_id`와 `output.sha256`을 원본과 비교하는 것으로
끝난다. 둘 다 같으면 바이트 수준으로 동일한 데이터셋이다.

### 8.3 run_id가 뜻하는 것

`run_id`는 `{schema_version, input_sha256, seed, answer_only, effective operations}`의
정렬 직렬화 해시 앞 12자다. 여기 **`output_dir`는 포함되지 않으므로**, 같은
실험을 다른 디렉터리에 두 번 만들어도 `run_id`가 같다. 반대로 `run_id`가 다르면
입력 파일·seed·answer-only 여부·연산 목록 중 최소 하나가 다르다.

`--answer-only`를 켜면 텍스트 연산자에 `scope: "response"`가 주입되어 유효 연산
목록이 바뀌므로 `run_id`도 달라진다. 이때 manifest의 `requested_config`에 원래
요청한 설정이 함께 기록된다(실측 확인).

### 8.4 재현성의 경계

| 항목 | 보장 여부 |
|---|---|
| 같은 커밋·같은 Python·같은 입력·같은 설정 | 바이트 수준 동일 (테스트가 검증) |
| 출력 디렉터리만 다름 | 동일 (`run_id`와 출력 해시 일치) |
| 다른 Python 마이너 버전 | `random.Random`의 내부 구현에 의존. 논문에는 Python 버전을 함께 기록하는 것이 안전 |
| 원본 소스가 바뀐 경우 | git 경로는 revision 대조로 즉시 검출. HTTP 파일 경로는 해시가 기록만 되고 대조되지 않으므로 `input.sha256`을 직접 비교해야 검출 |

---

## 9. 문제 해결

### 9.1 설치·실행 환경

**`ModuleNotFoundError: No module named 'noisebench'`**
편집 가능 설치(`pip install -e`)를 하지 않았거나 다른 인터프리터로 실행 중이다.
`.venv/bin/python -m noisebench ...` 형태로 확인한다.

**`RuntimeError: TyDiQA normalization requires pyarrow`**
`pyarrow`가 없다. `pip install -e '.[dev]'`로 설치하거나, TyDiQA를 빼고
`--dataset`을 지정한다. 나머지 6개는 `pyarrow` 없이 정규화된다.

**`pytest: command not found`**
개발 의존성이 설치되지 않았다. `pip install -e '.[dev]'`를 실행한다.
`pip`나 `venv` 자체를 못 쓰는 환경이라면 배포판의 `python3-venv` 패키지가
필요할 수 있다.

**tar 추출에서 `TypeError`가 나며 `filter` 인자가 언급됨**
`extractall(..., filter="data")`를 지원하지 않는 Python 패치 버전이다.
`requires-python`은 3.10 이상이지만 이 인자는 이른 3.10/3.11 패치 릴리스에 없다.
Python을 올리는 것이 가장 간단하다.

**`git`이 없다는 오류**
BBH·SVAMP·XQuAD는 `git clone`으로 받는다. `git`을 설치하거나 이 셋을 제외한
`--dataset`을 지정한다.

### 9.2 다운로드·정규화

**다운로드가 중간에 끊김**
같은 명령을 다시 실행하면 `.part` 파일에서 이어받는다. 서버가 Range를 지원하지
않으면 자동으로 처음부터 다시 받는다. 재시도는 최대 3회, 간격은 2초·4초다.

**공식 URL이 403을 반환**
TyDiQA는 이미 저자 소속 조직의 Hugging Face 미러를 revision 고정으로 사용하며,
그 사실과 원래 URL이 `data/raw/download_manifest.json`에 기록된다.

**정규화를 다시 하고 싶은데 건너뛴다**
파일이 이미 있으면 `status: "existing"`으로 건너뛴다. `--force`를 준다.

**`FileNotFoundError: MMLU extracted data missing`**
tar 추출이 안 됐거나 경로가 다르다. `download --dataset mmlu --force`로 다시
받고 푼다.

**`ValueError: duplicate canonical ID`**
정규화 함수의 `record_id` 규칙이 원본에서 유일하지 않다. 원본 키가 중복이면
행 인덱스를 함께 넣는다.

### 9.3 주입

**`error: config requires input` / `config requires a non-empty operations list`**
설정 최상위에 `input`과 비어 있지 않은 `operations`가 있어야 한다.

**`error: operation N has unknown operator '...'`**
`OPERATORS`에 없는 이름이다. `list-operators`로 확인한다. 종료 코드는 2다.

**`error: inject requires --config or both --input and --operator`**
직접 실행 경로에서는 두 인자가 모두 필요하다.

**`changed`가 `selected`보다 작다**
정상일 수 있다. 원인은 세 가지다.
- `asymmetric_label_flip`에서 전이 행렬 대각이 뽑힘 → `unchanged_diagonal` 확인
- `response_swap`/`wrong_answer`에서 같은 `task_type` donor가 없음
- EDA 텍스트 연산에서 변환 결과가 원본과 같아 이벤트를 건너뜀
  (특히 `alpha=0.0`이면 `random_deletion`은 아무것도 바꾸지 않는다)

**`eligible`이 0이다**
연산자의 적격 조건에 맞는 레코드가 없다. 자주 걸리는 경우:
- 라벨 플립을 객관식이 아닌 데이터셋에 적용
- `truncate_response`를 객관식에 적용 (`allow_multiple_choice`가 꺼져 있음)
- `scope="response"`인 텍스트 연산을 객관식에 적용 (자동 제외됨)
- `fields`에 그 데이터셋에 없는 필드를 지정
- 동의어 연산에서 맵의 키가 텍스트에 하나도 없음

**`ValueError: keep_fraction must be in [0, 1)`**
`1.0`은 허용되지 않는다(아무것도 자르지 않는 설정을 막기 위함). 토큰 단위로
자르려면 `max_tokens`를 쓴다.

**`ValueError: synonym operation requires synonyms or synonyms_file`**
동의어 맵이 없다. 인라인 `synonyms` 객체를 주거나 `synonyms_file` 경로를 준다.
파일 상대경로는 **설정 파일이 있는 디렉터리** 기준이다.

**`ValueError: trigger_backdoor requires non-empty trigger and target_response`**
의도적으로 기본값을 두지 않았다. 두 값을 명시한다.

**`ValueError: operators produced duplicate IDs`**
커스텀 연산자가 ID 규칙에 `operation_index`를 넣지 않았을 때 발생한다.

**`RuntimeError: answer_only invariant failed`**
답변 전용 모드인데 입력 또는 행 수가 바뀌었다. 이 경우 출력 파일은 쓰이지
않는다. 보통 커스텀 연산자가 `ANSWER_ONLY_NATIVE_OPERATORS`에 잘못 등록된 것이다.

**`KeyError: 'task_type'`**
`wrong_answer`는 donor 판별에서 `task_type`을 직접 인덱싱한다. 정규화되지 않은
커스텀 JSONL을 넣으면 발생한다. 모든 레코드에 `task_type`을 넣는다.

### 9.4 성능·자원

**긴 문맥에 `random_swap`이 매우 느리다**
`_swap_words`가 스왑마다 가능한 토큰 쌍을 다시 만들기 때문에 비용이 토큰 수의
제곱에 비례한다. 실측(단일 문자열 1건, `alpha=0.1`): 200 토큰 0.07초,
400 토큰 0.58초, **800 토큰 5.2초**. 대응 방법은 세 가지다.
- 긴 `input.context` 대신 `fields=["input.question"]`로 좁힌다
- `alpha`를 낮춰 스왑 횟수를 줄인다
- `random_swap` 대신 `random_deletion`을 쓴다(선형 비용)

**메모리 사용량이 크다**
`inject`는 입력 JSONL 전체를 메모리에 올리고, answer-only 검증용으로 모든
`input`의 사본을 하나 더 유지한다. 대형 split(예: MMLU `auxiliary_train`)은
split을 나눠 처리하는 편이 낫다.

**출력 파일이 입력보다 훨씬 크다**
노이즈 이벤트가 변경 전후 값을 통째로 저장하기 때문이다. 실측: 20행 9,000 B
입력이 24행 14,303 B 출력이 되어 1.59배(행당 450 B → 596 B). 긴 문맥 데이터셋은
배율이 더 커진다. `rate=0`이면 이벤트가 없어 입력과 같은 크기가 된다.

**manifest가 크다**
`config`에 유효 설정 전체가 실린다. 인라인 `synonyms` 맵이 크면 manifest도
커진다. 큰 맵은 `synonyms_file`로 분리하는 편이 낫다.

### 9.5 보고서와 감사

**`report-examples`가 `ValueError: expected 3 report samples`로 실패**
해당 정규화 파일에 조건을 만족하는 레코드가 3개 미만이다. TyDiQA/XQuAD는
`language == "en"`인 레코드만 세므로, 언어 추론이 실패하면 이 오류가 난다.

**`report-examples`가 `RuntimeError: expected 3 changed examples`로 실패**
새로 추가한 연산자가 샘플 3개를 모두 바꾸지 못했다. `_applicability()`에 미적용
사유를 추가하거나 `_config()`의 시연 파라미터를 조정한다.

**`audit_report.md`가 FAIL**
`audit_report.json`의 `errors` 배열(최대 100개)을 본다. 흔한 원인은 객관식
3필드 불일치(`answer`/`answer_index`/`text`), split 내 중복 ID,
정규화 레코드에 `noise` 이벤트가 남아 있는 경우다.

**경고 `answer_not_exact_substring_of_context`가 많다**
추출형 QA에서 정답이 문맥의 정확한 부분 문자열이 아니라는 뜻이다. 원본 데이터의
정규화 차이일 수 있으며 오류가 아니라 경고로 집계된다. 입력 노이즈를 준 뒤라면
answer offset 무효화 문제와 함께 검토한다.
