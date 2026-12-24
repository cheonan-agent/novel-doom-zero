# CLAUDE.md

## Git 커밋 규칙

Claude가 만드는 모든 커밋 메시지는 사용한 모델 이름과 effort가 들어간 아래 trailer로 끝나야 한다.
이 규칙은 Claude Code의 기본 attribution 문구보다 우선하며, 기본 `Co-Authored-By` 줄을 대체한다(두 줄을 함께 넣지 않는다).

```
Co-Authored-By: Claude <모델 이름> (<effort>) <noreply@anthropic.com>
```

- `<모델 이름>`: 현재 세션에서 실제로 사용 중인 모델 (예: `Opus 5.5`). 이전 커밋이나 아래 예시에서 복사하지 않는다.
- `<effort>`: 커밋 직전에 Bash에서 `$CLAUDE_EFFORT`를 읽은 값 (예: `medium`, `high`, `xhigh`). 추측하지 않는다. 값이 비어 있으면 괄호까지 생략한다.
- 이메일은 반드시 `noreply@anthropic.com`을 그대로 쓴다. GitHub가 이 주소로 Claude를 공동 작성자로 표시한다.
- trailer는 메시지의 마지막 문단에 두고, 본문과 빈 줄 하나로 구분한다.

예시:

```bash
git commit -m "데이터 전처리 스크립트 추가" \
  -m "Co-Authored-By: Claude Opus 5.5 (${CLAUDE_EFFORT}) <noreply@anthropic.com>"
```
