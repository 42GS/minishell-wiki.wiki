# Wiki Methodology & Linting

설계 명세와 구현 코드 간 불일치 차단을 위한 **3-Layer 엔지니어링 지식 베이스** 운영 구조

---

## 1. 3-Layer 지식 베이스 아키텍처

1. **Layer 1 (`raw/`)**: 공식 과제 PDF/텍스트(`en.subject.md`), 42evalhub 평가 시트(`minishell_eval_scale.md`), 53종 허용 함수 manpage, GNU Bash 명세 발췌 등 **불변 원문** 보관
2. **Layer 2 (`wiki/`, `templates/`)**: 원문 기반 요구사항 명세, CS 심화 이론 4종, 4단계 아키텍처 설계서, GitHub Issue/PR/CI 표준 템플릿, 최종 비교 회고록 관리
3. **Layer 3 (`CLAUDE.md`)**: 구버전(`minishell-old.git`) 봉인 규칙(100% 완성 전 열람 금지), Dual-Repository 이슈 분리, 브랜치·PR 체크박스 동기화 규칙, 마크다운 포맷 규격 정의

---

## 2. `lint_wiki.py` 자동 품질 게이트

[`scripts/lint_wiki.py`](https://github.com/42GS/minishell-wiki/blob/main/scripts/lint_wiki.py): `main` 푸시 및 모든 PR마다 GitHub Actions(`Wiki Health Lint`)에서 7가지 항목 자동 검증

1. **Unresolved Links**: Obsidian 위키링크(`[[target]]`) 및 상대 경로 마크다운 링크 대상 존재 여부
2. **Forbidden URLs**: 로컬 `file:///` 절대 경로 링크 잔존 여부
3. **Orphan Pages**: `wiki/` 하위 문서 중 인바운드 참조 0건인 고아 페이지 탐지
4. **Index Coverage**: `wiki/` 전 문서의 `index.md` 등록 여부
5. **Markdown Tables**: 테이블 행·열 개수 불일치 및 파이프 충돌 탐지
6. **LaTeX Math Collisions**: 셸 변수 기호(`$VAR`, `$?`)에 의한 LaTeX 수식 오인식 방지
7. **Mermaid Syntax Integrity**: `<br/>`, 화살표·파이프·특수문자 충돌 검사

---

*원문 스키마*: [CLAUDE.md](https://github.com/42GS/minishell-wiki/blob/main/CLAUDE.md) · [scripts/lint_wiki.py](https://github.com/42GS/minishell-wiki/blob/main/scripts/lint_wiki.py)
