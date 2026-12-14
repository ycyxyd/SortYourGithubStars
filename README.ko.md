# Sort Your GitHub Stars

[English](README.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · **한국어**

**GitHub 스타를 대신 정리해 주는 AI 에이전트 스킬.**

스타를 수백 개 눌러 놓고 무엇이 무엇인지 잊어버렸나요? 손으로 정리하면 몇 시간이 걸립니다. 이 스킬을 AI 에이전트에게 주면 전체 스타 목록을 가져와 각 프로젝트가 실제로 무엇을 하는지 파악하고, 카테고리별로 분류하고, 상업적으로 사용할 수 있는지까지 표시해 줍니다.

## 예시

![before](docs/example-before.png)

![after](docs/example-after.png)

## 얻을 수 있는 것

- **AI 관련**과 **AI 무관** 두 그룹, 각각 내 목록에 맞춘 세부 분류(영상 생성, 음성, 에이전트 프레임워크, 코딩 도구, RAG, 개발 도구, 무료 리소스 등).
- 저장소마다: 하는 일, 스타 수, 최근 업데이트, 라이선스.
- 상업적 사용 판정: ✅ 가능, ⚠️ 조건부(카피레프트, 매출 기준, SaaS 금지 등), ❌ 불가(비상업 라이선스 또는 라이선스 없음).
- 보관되었거나 방치되었거나 용도가 불분명한 저장소 표시, 무료 리소스 빠른 목록.
- Markdown 파일은 내 컴퓨터에 저장됩니다. 아무것도 공개되지 않고 GitHub에서도 아무것도 바뀌지 않습니다.

## 설치

- **Claude Code**: `github-stars-categorizer` 폴더를 `~/.claude/skills/`(모든 프로젝트) 또는 `.claude/skills/`(한 프로젝트)에 복사합니다.
- **Claude 앱**: `github-stars-categorizer` 폴더를 zip으로 압축해 설정 → 기능 → 스킬에서 업로드합니다.
- **다른 에이전트**: `github-stars-categorizer/SKILL.md`를 지침으로 전달합니다.

## 사용법

그다음 이렇게 요청하세요:

> 내 GitHub 스타를 카테고리별로 정리하고 상업적으로 쓸 수 있는 것을 알려 줘. 내 사용자 이름은 `사용자 이름`이야.

> 라이선스 설명은 참고용이며 법률 자문이 아닙니다.

## 라이선스

[MIT](LICENSE): 자유롭게 사용·수정·공유할 수 있습니다.
