## PR 올리기 전 독립 리뷰 (MINISH-AI 조직 규칙)
- MINISH-AI 조직 저장소의 기본 브랜치로 가는 모든 PR은 독립 리뷰 기록이 있어야 머지된다. 사람이 손으로 올린 PR도, 에이전트가 올린 PR도 같다(2026-12-09 사용자 결정).
- 조직 필수 검사 `claude-review`(MINISH-AI/claude-review)는 AI를 부르지 않는다. PR 본문이나 댓글의 기록만 기계로 본다. 쓰기 권한자가 쓴 기록만 센다.
- PR을 올리기 전에, PR을 만든 쪽과 다른 세션이나 모델에게 diff를 리뷰받는다. 예: Claude Code 새 세션의 `/code-review`, wrkholic의 `reviewer` 에이전트, 다른 모델(Codex·Gemini 등). 리뷰어에게는 diff와 의도만 준다. 짚은 것을 고쳤으면 확인 리뷰를 한 번 더 받는다.
- PR 본문 맨 아래에 아래 꼴을 그대로, 들여쓰기 없이 붙인다(값은 예시다).

```
## 독립 리뷰
reviewed-sha: 0123456789abcdef0123456789abcdef01234567
reviewer: opus (/code-review, 별도 세션)
verdict: PASS
cited: src/app/page.tsx:42, README.md:3
```

- `reviewed-sha`: 리뷰어가 마지막으로 본 커밋의 40자 sha(`git rev-parse HEAD`). 꺾쇠나 따옴표 없이 값만 적는다.
- `verdict`: 리뷰어의 판정을 `PASS`나 `CHANGES` 한 단어로 적는다. CHANGES면 고친 뒤 다시 리뷰받고, 그 아래에 새 절을 더한다.
- `cited`: 리뷰어가 인용한 `저장소 루트부터의 경로:줄번호`를 쉼표로 적는다. 적어도 하나는 이 PR이 바꾼 파일이어야 한다.
- 리뷰 뒤에 코드를 바꾸면(rebase 포함) 다시 리뷰받는다. 기본 브랜치를 합친 커밋과 빈 커밋은 다시 받지 않아도 된다.
- 검사는 push, PR 다시 열기, 초안→준비 완료 때만 돈다. 초안 PR은 검사가 막는다. 기록을 붙이거나 고쳤으면 빈 커밋을 push 한다: `git commit --allow-empty -m "독립 리뷰 기록" && git push`
- 기록은 글이라 검사가 위조를 막지 못한다. 리뷰 없이 기록을 쓰지 않는다.
