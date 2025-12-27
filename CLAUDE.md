# n8n Workflow 관리 가이드

이 저장소는 n8n workflow를 Git으로 버전 관리하기 위한 프로젝트입니다.

## 디렉토리 구조

```
news/
├── .gitignore
├── CLAUDE.md
│
├── workflows/                   # 모든 workflow JSON 저장
│   ├── _index.json              # workflow 목록 및 의존성 관계 문서화
│   │
│   └── <workflow-group>/        # 기능 단위 폴더 (kebab-case)
│       ├── main.json            # top-level workflow
│       ├── sub/                 # sub-workflow 폴더
│       │   └── <name>.json
│       ├── .env.example         # 이 workflow 그룹의 환경변수 템플릿
│       └── README.md            # 이 workflow 그룹 설명
│
├── credentials/                 # credential stub 파일 (실제 비밀값 제외)
│
├── shared/                      # 공통 설정
│   ├── .env.example             # 공통 환경변수 템플릿
│   └── variables.json           # n8n variables 스텁
│
└── docs/                        # 추가 문서
```

## 명명 규칙

- **폴더명**: `kebab-case` (예: `news-collector`, `content-publisher`)
- **파일명**: `kebab-case.json` (예: `fetch-rss.json`, `parse-content.json`)
- **Top-level workflow**: `main.json` 또는 기능을 나타내는 이름 사용
- **Sub-workflow**: `sub/` 폴더 하위에 배치

## 환경변수 관리

### 구조
- 각 workflow 그룹별로 `.env.example` 파일을 두어 해당 workflow에 필요한 환경변수 문서화
- 공통 환경변수는 `shared/.env.example`에 정의
- 실제 `.env` 파일은 Git에 커밋하지 않음 (`.gitignore`에 포함)

### 예시 (.env.example)
```
# API Keys
RSS_FEED_URL=https://example.com/feed
API_KEY=your-api-key-here

# Settings
MAX_ITEMS=10
```

## Workflow 의존성 문서화

`workflows/_index.json` 파일에 workflow 간 의존성 관계를 기록:

```json
{
  "workflows": [
    {
      "name": "news-collector/main",
      "description": "뉴스 수집 메인 workflow",
      "subWorkflows": [
        "news-collector/sub/fetch-rss",
        "news-collector/sub/parse-content"
      ]
    }
  ]
}
```

## n8n Cloud 연동

### Source Control 사용 (권장)
1. n8n Cloud 설정 > Source Control에서 이 Git 저장소 연결
2. 브랜치 설정 (main = production)
3. Push/Pull로 동기화

### 수동 Export/Import
1. n8n에서 workflow를 JSON으로 export
2. 해당 workflow 그룹 폴더에 저장
3. Git commit & push
4. 변경 시 n8n에서 import로 적용

## Sub-workflow 호출

- **Database ID 방식** 사용 (n8n Cloud 권장)
- Sub-workflow ID는 환경마다 다를 수 있으므로 workflow 이름으로 식별
- `_index.json`에 의존성 관계 문서화 필수

## 주의사항

- Credential 실제 값은 절대 Git에 커밋하지 않음
- workflow JSON에 포함된 credential 이름/ID 공유 시 주의
- 환경별로 sub-workflow ID가 다를 수 있음
