# llm-agent-skill-enhancement

Codex, Antigravity, Cowork 등 여러 AI 에이전트에서 공통으로 사용하는 **순수 Markdown 스킬과 전역 규칙**을 보관하는 공개(읽기 전용) 저장소입니다.

## 포함된 구성

| 경로 | 역할 |
| --- | --- |
| `shared/rules/common.md` | 설명·시각화·글 작성·PPT형 HTML 라우팅 공통 지침 |
| `shared/skills/into/` | 기존 자료(PR·저장소·논문·영상·글 등) 설명·요약 뼈대 |
| `shared/skills/clear-writing/` | 독자용 글 작성(회고·경험 / 자료 해설 / 자유 수필) |
| `shared/skills/html-slides/` | PPT형·시각 중심 단일 HTML 생성(`scroll` 기본 / `deck` 전환) |
| `shared/skills/interview-me/` | 모호한 요청의 핵심 의도 확인 인터뷰 |
| `shared/skills/agent-sync-check/` | 전역 스킬·지침 동기화 확인 |
| `SETUP.md` | Ubuntu / Windows 새 PC용 LLM 실행 설치·갱신 지침 |

## 새 PC에서 바로 세팅하기

OAuth나 별도 동기화 도구(`rclone` 등) 없이 `git clone`(또는 ZIP 다운로드)만으로 적용합니다.  
새 PC의 Codex·Antigravity·Cowork에 [SETUP.md](SETUP.md)의 내용을 그대로 붙여넣거나 저장소 주소를 넘기면, 에이전트가 OS와 도구를 판별해 1회 세팅을 진행합니다.

> **주의:** 이 저장소는 공개 읽기 전용입니다. 비밀값·토큰·개인정보·로컬 절대 경로를 커밋하지 마세요.
