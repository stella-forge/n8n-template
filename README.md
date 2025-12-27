# n8n Workflow Template

n8n workflow를 Git으로 버전 관리하기 위한 템플릿 저장소입니다.

## 특징

- 복수의 top-level workflow 지원
- 부모 workflow - sub-workflow 구조 지원
- workflow 그룹별 환경변수 관리
- n8n Cloud Source Control 연동 지원

## 디렉토리 구조

```
├── workflows/                   # 모든 workflow JSON 저장
│   ├── _index.json              # workflow 목록 및 의존성 관계
│   └── <workflow-group>/        # 기능 단위 폴더
│       ├── main.json            # top-level workflow
│       ├── sub/                 # sub-workflow 폴더
│       ├── .env.example         # 환경변수 템플릿
│       └── README.md            # workflow 설명
│
├── credentials/                 # credential stub (비밀값 제외)
├── shared/                      # 공통 설정
└── docs/                        # 추가 문서
```

## 사용법

### 1. 템플릿으로 새 저장소 생성

```bash
gh repo create my-n8n-project --template stella-forge/n8n-template
```

### 2. Workflow 추가

```bash
# 새 workflow 그룹 생성
mkdir -p workflows/my-workflow/sub

# n8n에서 export한 JSON 파일 저장
# workflows/my-workflow/main.json
```

### 3. n8n Cloud 연동

1. n8n Cloud 설정 > Source Control
2. Git 저장소 연결
3. Push/Pull로 동기화

## 명명 규칙

| 항목 | 규칙 | 예시 |
|------|------|------|
| 폴더명 | kebab-case | `news-collector` |
| 파일명 | kebab-case.json | `fetch-rss.json` |
| Top-level | main.json 또는 기능명 | `main.json` |
| Sub-workflow | sub/ 하위 배치 | `sub/parse-content.json` |

## 환경변수

각 workflow 그룹별로 `.env.example` 파일에 필요한 환경변수를 문서화합니다.

```bash
# workflows/my-workflow/.env.example
API_KEY=your-api-key-here
MAX_ITEMS=10
```

실제 `.env` 파일은 `.gitignore`에 의해 제외됩니다.

## 참고

- [n8n Source Control Docs](https://docs.n8n.io/source-control-environments/)
- [Execute Sub-workflow](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflow/)

## License

MIT
