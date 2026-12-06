# code-outline

AI 코딩 도구(Claude Code·Codex 등)에 코드 파일을 **통째로 넘기지 않고**,
목차와 필요한 함수 본문만 뽑아 넘겨 문맥(토큰)을 아끼는 작은 도구입니다.
파이썬 표준 라이브러리만 씁니다.

지원: `.py` · `.js` · `.ts` · `.html`

## 쓰는 법

```bash
python code_outline.py app.py                     # 목차(함수·클래스·첫 줄 설명, 줄 번호)
python code_outline.py app.py --json              # 기계용 목차
python code_outline.py app.py --symbol main       # 그 함수 원문 줄만
python code_outline.py app.py --symbol Foo.bar    # 메서드
python code_outline.py src/ --callers save        # 이 이름을 부르거나 참조하는 곳(.py)
python code_outline.py app.py --callees main      # 이 함수 본문이 부르는 이름
python code_outline.py --self-test                # 자가검사
```

## 왜
긴 파일을 통째로 읽히면 매 턴 그 분량이 문맥에 따라다닙니다.
목차로 위치를 찾고 필요한 함수만 읽으면 같은 일을 훨씬 적은 문맥으로 합니다.

## 기여
이슈·PR 환영합니다. 새 언어 지원은 자가검사 사례를 함께 넣어 주세요.

## 라이선스
MIT
