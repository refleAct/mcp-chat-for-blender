# Changelog

버전 규칙: 기능 추가 = 0.1 단위, 버그 수정 = 0.0.1 단위 (최대 .999)

## 0.10.0

- 지원되는 blender+에서 플로팅 휠의 **T**를 길게 누르거나 **한글 입력**을 선택하면 안드로이드 입력창이 열립니다. 키보드에서 띄어쓰기와 줄바꿈을 사용할 수 있습니다.
- 첨부, 붙여넣기, 한글 입력을 한 줄에 배치하고 프롬프트를 패널 너비로 확장했습니다. 대화 관리와 연결 설정은 접힌 메뉴에 있습니다.
- **입력만**은 초안을 옮기고 **전송**은 선택한 모드로 메시지를 보냅니다. **취소**는 이전 초안을 유지합니다.
- The native editor requires a blender+ APK with `wm.android_chat_input`. Desktop and other Blender builds retain the standard panel. Install the attached add-on ZIP in Blender.

## 0.9.2
- Task Complexity Architecture (3-Tier Adaptive Dispatch):
  - Added `classify_task()` to `skill_manager.py`: categorizes user prompts into `simple`, `moderate`, and `complex` levels.
  - Adaptive Agent Iterations: automatically constrains agent turn loops (simple: 2 turns, moderate: 4 turns, complex: 6 turns) to prevent infinite loops and needless roundtrips.
  - Granular Reasoning & Thinking Scaling:
    - `simple`: reasoning effort `low`, thinking budget 0, 0 skills injected.
    - `moderate`: reasoning effort `medium`, thinking budget max 1024, only 1 relevant skill injected.
    - `complex`: reasoning effort `high`, thinking budget up to 2048, up to 2 skills injected with 900s timeout resilience.
  - Unified CLI parameter alignment: Claude Code and Codex CLI automatically inherit the classified task complexity level.

## 0.9.1
- Fast Path (Adaptive Speed Optimization):
  - guidelines v5: simple standalone creations (primitives, direct tweaks) execute immediately without calling get_scene_info first.
  - Zero-latency task complexity classifier (`is_simple_task`): automatically detects lightweight prompts.
  - Dynamic reasoning scaling: simple tasks bypass heavy thinking budget (0 tokens) and downgrade reasoning effort to `low` across Direct API, Claude Code, and Codex CLI.
  - Skill Context Distillation: compact injection mode extracts only essential rules and verified bpy code blocks to prevent prompt bloat while preserving all 35 skills; full documentation remains accessible via `lookup_blender_skill`.
  - Timeout Resilience: extended default CLI execution and queue wait timeout from 300s to 900s (15 min) to prevent premature task cancellation on heavy 3D builds.

## 0.9.0
- Skills Vault & Dynamic 2-Tier Injection: integrated 29 specialized skills across 10 domains with zero prompt bloat
- Plugin Autonomy: detects installed Blender addons (Node Wrangler, Rigify, Bool Tool, LoopTools), auto-enables, and provides graceful fallback to standard bpy
- Procedural Texture & Baking: added procedural PBR shader generator (Noise/Voronoi/Bump) and High-to-Low normal/AO texture baking
- Caveman Protocol: strict telegraphic communication protocol in guidelines v4
- Tools & Integration: added `lookup_blender_skill` tool and synced skills across Claude Code (`.claude/skills`) and Antigravity (`.agents/skills`)
- Blender 5.x LTS compatibility: slotted animation action curve safety and Principled BSDF socket compatibility

## 0.8.6
- Web UI: English by default with a language selector (English / 한국어 / 中文 / 日本語); the whole UI, dialogs and example prompts are translated
- Web UI fix: the settings dialog was always visible because `display: flex` overrode the `hidden` attribute, so Save/Cancel appeared to do nothing
- Web UI: one thin dark scrollbar style for every scrollable area

## 0.8.5
- Web settings: every provider field (Custom endpoint / key / model, other keys) is optional; blank model or URL falls back to the provider default; fields are labeled optional

## 0.8.4
- Web UI works without an API key: chat / plan / auto fall back to an installed CLI (Claude Code → Codex → agy)
- README: prominent API-key security warning in all four languages

## 0.8.3
- Author/maintainer shown as **refleaction** (add-on info, LICENSE, README)
- README in English / 한국어 / 中文 / 日本語 with real English UI screenshots; API-key storage notes; manual MCP setup for each CLI
- Default chat wrap width 26 cells (no mid-line `...`), shorter model labels, queue state label fully translated
- `mcp_bridge.py --check` output is now English

## 0.8.2
- GitHub Actions: pushing a `v*` tag builds the add-on zip and publishes it to Releases automatically
- Install guide: use the Releases zip, not GitHub's "Source code (zip)" (that one fails with `No module named 'mcp-chat-for-blender-0'`)

## 0.8.1
- 큐 패널: 자동 저장 토글(.blend 스냅샷 / 뷰포트 이미지)을 저장 위치 설정 아래로 이동
- 채팅 히스토리 기본 높이 5줄, 한글 폭 기준 줄바꿈(말줄임 방지)

## 0.8 (첫 공개)
- N패널 AI 채팅(세션 탭 3개, 멀티라인 스크롤 히스토리, 대화 압축/초기화)
- 엔진: Claude Code(기본) / Codex CLI / agy CLI / Direct API, 엔진별 모델·추론 성능 드롭다운
- 모드: Chat / Plan(검토 후 실행·계속 계획) / Auto(기본값), 하나의 지시 = 하나의 큐 작업
- 작업 큐: 등록·수정·삭제·순서 변경·재시도·복제, 전역 딜레이, 진행/완료 표시
- 자동 저장: .blend(리소스 패킹) + .glb + 뷰포트 PNG, 저장 위치 지정
- 이미지 첨부(최대 3장, 미리보기), 전송 프롬프트 미리보기/기록
- 사용자 작업 지침(N패널), AI 기본 안전 규칙(영어 프롬프트) + 설정에서 규칙 편집/복원
- GitHub Releases 업데이트 확인/설치 버튼, 출처 표기
- API 키/토큰 암호화 저장(애드온 폴더, 삭제 시 함께 삭제)
- MCP/웹 서버, LAN 토큰 인증, Termux Agent(실험적, 미완성)
- UI 다국어: 한국어 / English / 中文 / 日本語
