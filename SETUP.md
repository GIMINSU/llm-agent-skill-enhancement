# 새 PC 공통 스킬 · 지침 설치 및 갱신 지침 (LLM 실행용)

이 문서는 **Codex, Antigravity, Cowork** 등 AI 에이전트가 읽고 **Ubuntu(Linux) 또는 Windows** 환경에 맞게 직접 실행하도록 작성된 지침입니다. OAuth 로그인이나 `rclone` 없이 **공개 GitHub 저장소**에서 읽기 전용으로 내려받아 연결합니다.

- 저장소 URL: `https://github.com/GIMINSU/llm-agent-skill-enhancement` *(계정/저장소가 다르면 사용자 입력 URL 우선)*
- 브랜치: `main`
- 로컬 설치 경로:
  - **Windows:** `%USERPROFILE%\llm-agent-skill-enhancement`
  - **Ubuntu / Linux / macOS:** `~/llm-agent-skill-enhancement`

---

## 0. 에이전트 실행 원칙

- **정기 자동 동기화(`cron`, `systemd timer`, Windows 작업 스케줄러)는 등록하지 않는다.** 1회 세팅 + 필요 시 수동 갱신만 수행한다.
- **기존 사용자 파일을 덮어쓰지 않는다.** JSON(`skills.json`, `rules.json`)은 기존 항목을 보존하며 중복 없을 때만 추가하고, `AGENTS.md`는 전용 마커 블록(`<!-- agent-skill-drive-sync:begin -->` ~ `<!-- agent-skill-drive-sync:end -->`)만 갱신한다.
- **UTF-8(BOM 없음)** 으로 저장한다. *(Windows PowerShell 5.1에서는 `Set-Content -Encoding UTF8` 대신 `[IO.File]::WriteAllText(..., [Text.UTF8Encoding]::new($false))` 사용.)*
- **셸 실행 권한이 없는 도구(예: Cowork 일부 환경)** 라면 6번(수동 업로드 안내)만 수행하고 멈춘다.
- **비공개 정보·비밀값을 저장소에 커밋하거나 출력하지 않는다.**

---

## 1. 환경 판별

먼저 아래 4가지를 확인한다.

1. OS 종류 (`Windows` vs `Linux/Ubuntu` vs `macOS`) 및 홈 디렉터리(`$HOME` / `%USERPROFILE%`).
2. `git` 설치 여부 (`git`이 없으면 `curl`·압축 해제 도구 여부).
3. 이 PC에 설치/사용 중인 도구 디렉터리 존재 여부:
   - Antigravity: `~/.gemini/config/` (Windows: `%USERPROFILE%\.gemini\config\`)
   - Codex / 공통 스킬: `~/.codex/`, `~/.agents/` (Windows: `%USERPROFILE%\.codex\`, `%USERPROFILE%\.agents\`)
4. 로컬 설치 경로에 이미 `.git`이 있는지 (있으면 **갱신 모드**, 없으면 **초기 설치 모드**).

---

## 2. 저장소 내려받기 또는 갱신 (OAuth 불필요)

### A. `git`이 있는 경우 (권장)
- **초기 설치:** `git clone https://github.com/GIMINSU/llm-agent-skill-enhancement.git <로컬경로>`
- **갱신 모드:** `git -C <로컬경로> pull --ff-only`
  - *(로컬 미커밋 변경이 있으면 덮어쓰지 말고 사용자에게 알린 뒤 멈춘다.)*

### B. `git`이 없는 경우 (읽기 전용 폴백)
- `https://github.com/GIMINSU/llm-agent-skill-enhancement/archive/refs/heads/main.zip`을 내려받아 `<로컬경로>`에 푼다. *(압축 최상위 `llm-agent-skill-enhancement-main/`을 벗겨 `shared/`가 `<로컬경로>/shared/`에 오게 배치.)*

---

## 3. Antigravity 연결 (`~/.gemini/config` 기준)

1. `~/.gemini/config/skills.json`의 `entries` 배열에 `<로컬경로>/shared/skills` 항목(`{"path": "..."}`)을 추가한다(이미 있으면 생략, Windows는 `\` 이스케이프된 JSON 문자열).
2. `~/.gemini/config/rules.json`의 `entries` 배열에 `<로컬경로>/shared/rules/common.md` 항목(`{"path": "..."}`)을 추가한다(이미 있으면 생략).

예시 구조:
```json
{
  "entries": [
    {
      "path": "<로컬경로>/shared/skills"
    }
  ]
}
```

---

## 4. Codex / 공통 `.agents` 연결

### 4-1. 스킬 폴더 링크
대상: `<로컬경로>/shared/skills` → 링크 경로: `~/.agents/skills/drive-shared` *(기존 링크명 유지)*

- **이미 같은 대상을 가리키는 링크가 있으면:** 생략.
- **이미 일반 폴더나 다른 대상이 있으면:** 덮어쓰지 말고 사용자에게 보고 후 멈춘다.
- **없으면 생성:**
  - **Ubuntu / Linux / macOS:** `mkdir -p ~/.agents/skills && ln -s ~/llm-agent-skill-enhancement/shared/skills ~/.agents/skills/drive-shared`
  - **Windows (PowerShell, 관리자 권한 불필요):**
    `New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills"`
    `New-Item -ItemType Junction -Path "$env:USERPROFILE\.agents\skills\drive-shared" -Target "$env:USERPROFILE\llm-agent-skill-enhancement\shared\skills"`

### 4-2. 전역 지침(`AGENTS.md`) 반영
대상 파일: `~/.codex/AGENTS.md` *(환경변수 `CODEX_HOME`이 설정돼 있으면 `$CODEX_HOME/AGENTS.md`)*

1. `<로컬경로>/shared/rules/common.md`를 UTF-8로 읽고 맨 앞 YAML frontmatter(`--- ... ---`)를 제거한다.
2. 본문 최상위 `# ` 제목을 `## `로 한 단계 내린다.
3. 아래 마커로 감싼 블록을 만든다:
   ```markdown
   <!-- agent-skill-drive-sync:begin -->
   <변환된 본문>
   <!-- agent-skill-drive-sync:end -->
   ```
4. `AGENTS.md`에 마커 쌍이 **정확히 1개** 있으면 그 안만 교체한다.
   - 마커가 **2개 이상이거나 짝이 맞지 않으면** 덮어쓰지 말고 사용자에게 알린다.
   - 파일이 없거나 마커가 없으면 파일 끝에 빈 줄과 함께 추가한다(단, `## 설명과 시각화` 섹션이 이미 있으면 중복 추가 전 확인).
   - `AGENTS.override.md`가 비어 있지 않으면 덮어쓰지 말고 사용자에게 알린다.

---

## 5. 검증 및 완료 보고

아래 항목을 실제로 확인하고 결과를 간결히 보고한다.

- `<로컬경로>/shared/skills/{clear-writing,html-slides,into,interview-me,agent-sync-check}/SKILL.md` 존재 여부
- `~/.agents/skills/drive-shared/clear-writing/SKILL.md`와 `html-slides/SKILL.md` 접근 가능 여부
- `skills.json` / `rules.json` JSON 파싱 유효성 및 경로 포함 여부
- `AGENTS.md` 내 `clear-writing`, `html-slides`, `SYNC-RULE-MS72P-DRIVE` 포함 여부
- 마지막에 **"새 채팅/세션을 열면 적용되며, 이후 최신화는 `git pull` 후 4-2만 다시 실행하면 됩니다."**라고 안내한다.

---

## 6. 셸 실행이 없는 도구 (예: Cowork) 안내

로컬 셸이나 파일 링크 생성이 불가능한 환경이면 위 2~4단계를 생략하고 사용자에게 아래만 안내한다.

1. 브라우저에서 `https://github.com/GIMINSU/llm-agent-skill-enhancement` → `Code` → `Download ZIP`으로 내려받아 압축을 푼다.
2. 도구의 스킬/지침 등록 메뉴에서 `shared/skills/clear-writing`, `shared/skills/html-slides` 폴더(`SKILL.md` + `references/*.md`)를 업로드·등록한다.
3. 필요하면 `shared/rules/common.md` 본문을 도구 전역 지침에 붙여넣는다.

---

## 7. 새 PC에서 그대로 붙여넣는 짧은 프롬프트

```text
https://github.com/GIMINSU/llm-agent-skill-enhancement 저장소의 SETUP.md를 읽고, 이 PC의 OS(Ubuntu/Windows)와 설치된 도구(Codex, Antigravity, Cowork)에 맞게 공통 스킬과 지침을 1회 세팅해줘. 정기 자동 동기화(cron/작업 스케줄러)는 등록하지 말고, 기존 설정은 보존하며 마지막 검증 결과만 알려줘.
```

*(이후 최신화할 때)*
```text
~/llm-agent-skill-enhancement (Windows는 %USERPROFILE%\llm-agent-skill-enhancement)를 SETUP.md 기준으로 git pull --ff-only하고 AGENTS.md 동기화 블록만 최신화해줘.
```
