<!-- repo-navigation:begin -->
# noisebench 작업 지침

NoiseBench downloads seven language-model benchmarks, converts their different.

먼저 `README.md`를 읽는다. 더 필요하면 `docs/CODE.md`(파일별 역할과 핵심 로직), `docs/ARCHITECTURE.md`(설계와 모듈 연결), `docs/USAGE.md`(실행, 검사, 배포 방법), `docs/code-atlas.md`(데이터 흐름과 바꿀 때 영향받는 곳)를 본다. 고칠 파일이 있는 폴더에 `AGENTS.md`가 따로 있으면 그 규칙을 먼저 따른다.

## 명령

저장소 맨 위 폴더에서 실행한다.

```bash
python3 -m py_compile src/noisebench/cli.py
python3 -m py_compile src/noisebench/pipeline.py
python3 -m pytest -q tests/test_pipeline.py
python3 -m pytest -q tests/test_operators.py
```

## 고치는 곳

- `tests/test_operators.py`: 연산자 단위 테스트 11개
- `tests/test_pipeline.py`: 파이프라인 테스트 4개(그중 1개는 3-way parametrize)
- `references.bib`: BibTeX 항목 11개
- `pyproject.toml`: setuptools 빌드, `noisebench` 콘솔 스크립트
- `tests/`: 검사. 동작을 바꾸면 그 동작을 확인하는 검사도 함께 고친다.

## 일하는 규칙

- 질문에는 답만 한다. 고치라는 말이 있을 때 고치고, 시킨 범위만 바꾼다.
- 시작할 때 `git status --short`를 본다. 내가 바꾸지 않은 변경은 그대로 두고, 내 파일만 골라 커밋한다.
- 파일 이름, 명령, 숫자는 기억이 아니라 파일을 열어 확인하고 쓴다. 확인하지 못한 것은 확인하지 못했다고 적는다.
- 비밀번호, 토큰, 개인 자료는 커밋과 출력에 넣지 않는다. 커밋 문구와 파일에 AI 도구 이름이나 서명을 넣지 않는다.

## 끝내는 기준

1. 바꾼 뒤 `python3 -m py_compile src/noisebench/cli.py`, `python3 -m py_compile src/noisebench/pipeline.py`, `python3 -m pytest -q tests/test_pipeline.py`, `python3 -m pytest -q tests/test_operators.py` 중 바꾼 부분에 해당하는 것을 실행했고 모두 통과했다. 실패하면 출력 그대로 보고하고 원인을 고친다.
2. 커밋하고 push한 뒤 `git ls-remote origin HEAD`가 내 커밋과 같은지 확인했다.
3. 보고에 바뀐 점, 실행한 명령과 결과, 하지 못한 확인을 적었다.
<!-- repo-navigation:end -->

<!-- guide-maintenance:begin -->
## 작업 지침을 갱신할 때

- 입력 하나를 읽는 지점부터 결과가 만들어지는 곳까지 추적한다. 정상 입력과 빈 입력에서 출력 형식과 실패 처리가 바뀌지 않았는지 확인한다. (`src/noisebench/cli.py`, `tests/test_pipeline.py`)
- 원본이나 생성 경로가 바뀌면 이 문서의 해당 경로와 검증 방법을 갱신한다. 실행 명령은 작업 위치와 통과 기준을 함께 적고 배포 단계가 있으면 반영 대상까지 확인한다.
- 새 저장소를 만들면 그 코드와 설정을 조사해 첫 커밋에 루트 `AGENTS.md`를 포함한다. 목적, 편집 원본과 생성물, 검증한 명령과 통과 기준, 해당하는 배포 절차를 적고 첫 푸시 후 원격 파일을 확인한다.
<!-- guide-maintenance:end -->

<!-- local-model:begin -->
## 로컬 모델에 맡겨 볼 일

새 PC에서 Muse Glimmer 30B나 Qwen4-35B-A3B 같은 로컬 모델로 작업할 때 이 목록에서 고른다. 두 모델은 글과 이미지를 읽고 글만 쓴다. 이 저장소에서 돌려 본 기록은 아직 없으니(2026-12-29) 한 번에 한 가지만 맡기고, 위 규칙과 검사로 결과를 확인한다.

- `src/noisebench/operators.py`의 `random_swap`과 `random_deletion`에 한 단어·빈 문장 시험을 `tests/test_operators.py`에 추가
- `src/noisebench/normalize.py`의 `_bbh`와 `_svamp` 변환에서 정답이나 문항 번호가 빠진 행 처리 버그 찾기
- `src/noisebench/audit.py`의 점검 보고서에 데이터셋별 빈 정답 수를 넣고 `tests/test_pipeline.py`에 시험 추가
- `docs/NOISE_SPEC.md`의 잡음 종류와 `src/noisebench/operators.py`의 함수를 대조해 빠진 설명 찾기
- `src/noisebench/example_report.py`로 만든 보기에서 원문과 변형문을 읽고 의도와 다른 변형 분류
- `references.bib`와 `docs/LITERATURE.md`의 논문 제목·연도·인용 이름 대조

로컬 모델만으로 안 되는 일:

- 원본 데이터셋 내려받기
- 잡음을 넣은 자료로 도는 GPU 학습과 평가
- 인용한 논문의 원문 확인
<!-- local-model:end -->
