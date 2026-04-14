# Personal Superpowers Fork — Install Guide

이 문서는 `JadenKim-dev/superpowers` (obra/superpowers의 개인 fork) 를 Claude Code 환경에 설치하는 방법을 설명합니다. AI 에이전트가 이 문서를 읽고 자동으로 설치를 완료할 수 있도록 명령어 단위로 작성되어 있습니다.

## 컨텍스트

- **Upstream**: `obra/superpowers` — superpowers 플러그인 원본
- **Fork**: `JadenKim-dev/superpowers` — 일부 스킬을 개인 용도로 커스터마이즈한 버전 (`custom` 브랜치)
- **로딩 메커니즘**: Claude Code의 로컬 personal marketplace를 통해 GitHub fork를 직접 참조

## 사전 요구사항

- Claude Code 설치
- 인터넷 연결 (GitHub에서 plugin을 fetch)

## 설치 절차

### 1. 로컬 personal marketplace 생성

```bash
mkdir -p ~/.claude/my-marketplace/.claude-plugin
```

`~/.claude/my-marketplace/.claude-plugin/marketplace.json` 파일을 다음 내용으로 작성:

```json
{
  "name": "my-superpowers",
  "owner": {
    "name": "Jaden Kim"
  },
  "metadata": {
    "description": "Personal fork of superpowers with custom skill tweaks"
  },
  "plugins": [
    {
      "name": "superpowers",
      "source": {
        "source": "github",
        "repo": "JadenKim-dev/superpowers",
        "ref": "custom"
      },
      "description": "Personal fork of superpowers with custom skill tweaks",
      "strict": true
    }
  ]
}
```

검증:

```bash
claude plugin validate ~/.claude/my-marketplace
```

`✔ Validation passed`가 출력되어야 함.

### 2. 공식 superpowers 제거 + 개인 fork 설치

Claude Code 세션 안에서 슬래시 커맨드로 실행.

기존 공식 플러그인이 설치되어 있다면 먼저 제거:

```
/plugin uninstall superpowers@claude-plugins-official
```

> 동일 이름의 플러그인이 둘 다 활성화되면 어느 쪽이 로드될지 불확실하므로 반드시 제거.

내 marketplace 등록 + 설치:

```
/plugin marketplace add ~/.claude/my-marketplace
/plugin install superpowers@my-superpowers
```

설치 후 Claude Code를 재시작.

## 검증

새 Claude Code 세션에서 superpowers 스킬(예: `superpowers:brainstorming`)을 invoke해서 정상 동작하는지 확인.

최신 변경사항을 가져오려면:

```
/plugin marketplace update my-superpowers
```
