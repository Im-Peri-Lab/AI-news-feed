# AI/AX 뉴스 피드 — Codex 지침

이 리포의 작업 규칙은 루트 `CLAUDE.md`가 단일 출처다. 작업을 시작하기 전에 `CLAUDE.md`를 읽고 그대로 따른다.
이 파일에는 규칙을 다시 적지 않고 Codex 전용 차이만 둔다. 서로 다르게 보이면 `CLAUDE.md`를 따른다.

## Codex 전용 차이
- 스킬: `.claude/skills/<이름>/SKILL.md`를 직접 읽고 따른다. `.agents/` 아래 사본은 `.gitignore` 대상이며 기준이 아니다.
- worktree: Codex는 리포 밖 `$CODEX_HOME/worktrees`(기본 `~/.codex/worktrees`)에서 관리한다. 원래 작업 폴더의 브랜치를 바꾸지 않는다는 원칙과 나머지 브랜치 규칙은 `CLAUDE.md`와 같다.
- 이어받기: Claude Code가 하던 작업은 `CLAUDE.md` "이어받기"대로 같은 브랜치에서 이어간다.
