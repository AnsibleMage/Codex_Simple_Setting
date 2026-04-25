# Codex Simple Setting

`~/.codex` 환경에서 사용자가 직접 구성한 설정만 백업한 저장소이다. 인증 정보, 세션 로그, SQLite DB, Codex 자체 시스템 스킬 등은 제외하였다. 새 환경에 적용할 때는 아래 표대로 **수동 복사**한다 (자동 설치 스크립트 없음).

## 무엇이 들어있나

| 항목 | 개수 / 크기 | 출처 |
|------|--------------|------|
| `agents/` | 136개 `.toml` | [awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents) 기반 사용자 정의 서브에이전트 |
| `skills/.curated/` | 40개 스킬 폴더 (~5.8MB) | 사용자가 큐레이션한 전역 스킬 |
| `AGENTS.md` | 1개 | 전역 Codex 운영 규칙 (CLEAR, 비위맞추기 금지, 검증 정직성, PARALLEL-FIRST) |
| `config.toml.example` | 1개 | model · sandbox · TUI 설정 (개인 trust 경로 제거됨) |

## 새 환경에 배치하기

Windows 기준 경로. macOS/Linux는 `C:\Users\<USER>\.codex` 대신 `~/.codex`를 쓴다.

| 이 저장소의 경로 | 복사 대상 (`~/.codex` 이하) | 비고 |
|------------------|-----------------------------|------|
| `agents/*.toml` | `~/.codex/agents/` | 폴더 통째로 복사 |
| `skills/.curated/<skill>/` | `~/.codex/skills/.curated/<skill>/` | 폴더 통째로 복사. `.curated` 디렉터리 자체가 필요함 |
| `AGENTS.md` | `~/.codex/AGENTS.md` | 기존 파일 있으면 백업 후 교체 |
| `config.toml.example` | `~/.codex/config.toml` | **이름 바꿔서** 복사. trust 경로는 새 환경에서 Codex가 묻는 시점에 직접 승인 |

### PowerShell 일괄 복사 예시

```powershell
$src = "C:\Users\<USER>\Documents\AnsibleMage\Codex_Simple_Setting"
$dst = "$HOME\.codex"

New-Item -ItemType Directory -Force -Path "$dst\agents", "$dst\skills\.curated" | Out-Null

Copy-Item -Path "$src\agents\*"           -Destination "$dst\agents\"           -Recurse -Force
Copy-Item -Path "$src\skills\.curated\*"  -Destination "$dst\skills\.curated\"  -Recurse -Force
Copy-Item -Path "$src\AGENTS.md"          -Destination "$dst\AGENTS.md"         -Force

# config.toml은 충돌 방지를 위해 수동으로 복사 + 이름 변경
Copy-Item -Path "$src\config.toml.example" -Destination "$dst\config.toml" -Force
```

### bash (macOS/Linux/WSL) 예시

```bash
SRC="$(pwd)"
DST="$HOME/.codex"

mkdir -p "$DST/agents" "$DST/skills/.curated"
cp -r "$SRC/agents/." "$DST/agents/"
cp -r "$SRC/skills/.curated/." "$DST/skills/.curated/"
cp "$SRC/AGENTS.md" "$DST/AGENTS.md"
cp "$SRC/config.toml.example" "$DST/config.toml"
```

## 적용 후 확인

1. Codex 세션 재시작.
2. `~/.codex/agents/`에 136개 `.toml`, `~/.codex/skills/.curated/`에 40개 폴더가 보이는지 확인.
3. 임의 에이전트로 위임 시도: 예) "`reviewer`로 이 패치 검토해라."
4. 변경이 반영되지 않으면 한 번 더 세션 재시작.

## 일부러 제외한 것

| 항목 | 제외 이유 |
|------|-----------|
| `auth.json` | OAuth 토큰. 환경마다 새로 로그인 |
| `history.jsonl`, `sessions/`, `logs_*.sqlite*`, `state_*.sqlite` | 세션/실행 기록. 개인 데이터 |
| `cache/`, `models_cache.json`, `installation_id`, `cap_sid`, `version.json` | 런타임 생성 파일 |
| `skills/.system/` | Codex가 설치 시 자동 배포하는 시스템 스킬 (`imagegen`, `openai-docs`, `plugin-creator`, `skill-creator`, `skill-installer`). 사용자 산출물 아님 |
| `rules/default.rules` | 일회성 설치 명령에 대해 자동 생성된 권한 결정. 새 환경에서 의미 없음 |
| `memories/`, `tmp/`, `log/`, `.sandbox*/`, `.tmp/`, `.personality_migration` | 비어있거나 런타임 임시 파일 |
| `config.toml`의 `[projects.*]` trust 경로 | 사용자 PC 디렉터리가 그대로 노출되므로 `config.toml.example`에서 제거 |

## 메모

- `agents/*.toml`은 awesome-codex-subagents 저장소에서 받은 것이라 라이선스가 원 저장소를 따른다. 재배포 시 원 저장소를 명시할 것.
- `skills/.curated/<skill>/LICENSE.txt`가 폴더마다 들어있으니 별도 라이선스는 추가 안 함.
- `AGENTS.md`와 README의 Windows 경로는 사용자명을 `<USER>`로 마스킹해 두었으니, fork·재사용 시 본인 경로로 치환할 것.
