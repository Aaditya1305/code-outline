# 기여 안내 / Contributing

## 한국어

이슈와 PR을 환영합니다. 처음 기여하시는 분도 편하게 참여해 주세요. 기존 이슈를 골라도 되고, 작은 개선 사항을 새로 제안해도 됩니다.

1. 변경 전에 `python code_outline.py --self-test`를 실행하세요.
2. 새 언어 지원에는 목차와 `--symbol` 동작을 확인하는 자가검사 사례를 `code_outline.py`의 `self_test()`에 추가하세요. 해당 언어에서 지원하지 않는 기능은 문서에도 분명히 적어 주세요.
3. 변경 후 같은 자가검사를 다시 실행하고 PR에 결과를 적어 주세요.

이 도구는 파이썬 표준 라이브러리만 사용합니다. 새 런타임 의존성은 추가하지 말아 주세요. 한 PR에는 한 가지 주제를 담으면 검토하기 쉽습니다.

## English

Issues and pull requests are welcome, including from first-time contributors. Pick an existing issue or propose a small improvement.

1. Run `python code_outline.py --self-test` before making changes.
2. New language support must include self-test cases in `self_test()` in `code_outline.py` that cover the outline and `--symbol`. Document any features that remain unsupported for that language.
3. Run the self-test again after your changes and include the result in your PR.

The tool uses only the Python standard library. Please avoid new runtime dependencies. A single topic per PR makes review easier.
