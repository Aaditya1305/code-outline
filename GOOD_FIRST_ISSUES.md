# Good first issues / 첫 기여 이슈 초안

These are draft issue titles and bodies. Each change should include a focused case in `self_test()` and update the supported formats or flags in `README.md` when relevant.

## 1. Add a `--version` flag / `--version` 옵션 추가

**한국어:** `code_outline.py`의 `main()`에 `--version`을 추가해 파일 경로 없이 도구 버전을 출력하게 해 주세요. `--self-test`처럼 경로 검증 전에 처리하고, `self_test()`에 정상 종료와 출력 확인 사례를 넣어 주세요.

**English:** Add `--version` in `main()` in `code_outline.py` so it prints the tool version without a path. Handle it before the path requirement, as with `--self-test`, and add an exit-code and output check to `self_test()`.

## 2. Outline Markdown headings / Markdown 제목 목차

**한국어:** `code_outline.py`의 `_load()`에 `.md`를 허용하고 새 `_markdown_entries()`에서 `#` 제목의 이름과 줄 번호를 반환해 주세요. `_symbol_lines()`가 해당 제목부터 다음 같은 단계 이상 제목 전까지 추출하도록 끝 줄을 정하고, `self_test()`에 제목 두 개와 본문 추출 사례를 넣어 주세요.

**English:** Allow `.md` in `_load()` in `code_outline.py` and add `_markdown_entries()` to return heading names and line numbers. Set end lines so `_symbol_lines()` extracts a heading's section through the line before the next heading of the same or higher level. Cover two headings and body extraction in `self_test()`.

## 3. Outline basic Go declarations / 기본 Go 선언 목차

**한국어:** `code_outline.py`의 `_load()`에 `.go`를 허용하고 새 `_go_entries()`에서 한 줄짜리 `func name(...) {` 선언을 찾아 주세요. 처음에는 메서드·제네릭을 제외한 범위를 문서화하고, `_brace_end()` 또는 전용 경계 함수로 `--symbol` 본문 끝을 찾으세요. `self_test()`에 함수 두 개의 목차와 본문 사례를 넣어 주세요.

**English:** Allow `.go` in `_load()` in `code_outline.py` and add `_go_entries()` for basic single-line `func name(...) {` declarations. Document that the first pass excludes methods and generics, use `_brace_end()` or a dedicated boundary helper for `--symbol`, and test a two-function outline and body in `self_test()`.

## 4. Outline basic Rust functions / 기본 Rust 함수 목차

**한국어:** `code_outline.py`의 `_load()`에 `.rs`를 허용하고 새 `_rust_entries()`에서 기본 `fn name(...) {` 선언의 이름·줄 번호·본문 끝을 구해 주세요. 먼저 한 줄 선언에 범위를 한정하고, `self_test()`에서 `pub fn`과 일반 `fn`의 목차 및 `--symbol`을 확인해 주세요.

**English:** Allow `.rs` in `_load()` in `code_outline.py` and add `_rust_entries()` for basic `fn name(...) {` declarations, including names, line numbers, and body boundaries. Scope the first pass to single-line declarations. In `self_test()`, check outlines and `--symbol` for both `pub fn` and plain `fn`.

## 5. Add outline depth control / 목차 깊이 선택

**한국어:** `code_outline.py`의 `main()`에 `--depth` 정수 옵션을 추가해 Python 목차의 클래스 메서드를 숨기거나 보이게 해 주세요. `_python_entries()`가 깊이를 반영하게 하고, `_outline()`과 JSON 출력에서 같은 항목 집합을 사용하세요. `self_test()`에 기본값과 `--depth 1`의 차이를 검증해 주세요.

**English:** Add an integer `--depth` option in `main()` in `code_outline.py` to control whether class methods appear in Python outlines. Pass it through `_python_entries()` and keep `_outline()` and JSON output consistent. Add a `self_test()` case comparing the default with `--depth 1`.
