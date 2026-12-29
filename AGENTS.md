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
