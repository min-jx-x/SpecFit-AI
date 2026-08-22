# SpecFit-AI

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![NCP](https://img.shields.io/badge/NAVER%20Cloud%20Platform-CLOVA%20%7C%20Papago-03C75A?logo=naver&logoColor=white)

NAVER Cloud Platform 기반 AI로 목표 기업/직무 대비 스펙 갭을 진단하고, 자기소개서 초안과 영문 이력서를 생성하는 취업 준비 지원 플랫폼입니다.

> NAVER Cloud Platform 부트캠프에서 5인 팀으로 진행한 프로젝트이며, 과정 종료 이후  목적으로 인프라 컨테이너화(Docker) 및 배포 문서를 추가 개선했습니다.

---

## 개요

사용자가 목표 기업·직무를 입력하고 이력서·성적표·자격증 등의 서류를 업로드하면, 합격자 스펙 데이터베이스와 비교하여 직무 적합도(Fit Score)를 산출합니다. 부족한 역량을 채우기 위한 개선 방안, JD 맞춤형 자기소개서 초안, 전문 용어가 반영된 영문 이력서까지 한 번의 요청으로 제공합니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 멀티 포맷 서류 파싱 | NCP CLOVA OCR 및 Document Parser로 `.png`, `.jpg`, `.pdf`, `.txt` 등에서 성적·자격증·프로젝트 경험을 자동 추출 |
| RAG 기반 스펙 진단 | NCP Cloud DB for PostgreSQL(`pgvector`)에 구축된 합격자 스펙 DB와 임베딩 유사도 검색 수행 |
| 직무 적합도 및 갭 분석 | 합격자 평균 대비 정량/정성 격차를 비교하고 Plotly 게이지 차트로 시각화 |
| JD 맞춤형 자기소개서 생성 | 지원 직무 요구사항과 사용자 경험을 연결한 자기소개서 초안 작성 |
| 영문 이력서 변환 | Papago API와 채용 전문 용어 사전을 결합해 영문 이력서/자소서로 변환 |

## 기술 스택

**Infrastructure & Cloud**
- NCP Compute Server (Ubuntu 24.04 LTS, 2vCPU, 4GB RAM)
- NCP Cloud DB for PostgreSQL + `pgvector`
- NCP Object Storage
- NCP CLOVA OCR, CLOVA Studio, Papago Translation API
- Docker, Docker Compose

**Backend**
- Python 3.10+, FastAPI, Uvicorn
- SQLAlchemy, psycopg2
- pypdf, Pillow, pytesseract

**Frontend**
- Streamlit, Plotly
- Custom CSS 대시보드 레이아웃

## 시스템 아키텍처

```mermaid
flowchart LR
    User[Client] -->|UI/Form| UI[Streamlit]
    UI -->|API Request| API[FastAPI Controller]

    subgraph Core[SpecFit AI Core Pipeline]
        API --> Parser[CLOVA OCR / Parser]
        Parser --> RAG[RAG Engine - ko-sroberta]
        RAG --> LLM[LLM Analysis and Cover Letter]
        LLM --> Trans[Papago Translation]
    end

    RAG <-->|Vector Search| DB[(NCP PostgreSQL / pgvector)]
    Trans --> API
    API -->|JSON Response| UI
```

컨테이너 배포 시 FastAPI(backend)와 Streamlit(frontend)은 별도 컨테이너로 분리되며, Docker 내부 네트워크에서 서비스명(`backend`)으로 통신합니다.

## 프로젝트 구조

```
SpecFit-AI/
├── app.py                   # Streamlit 프론트엔드
├── main.py                  # FastAPI 백엔드 API 엔드포인트
├── papago.py                # Papago 번역 및 용어 매핑 서비스
├── requirements.txt         # 필수 파이썬 라이브러리 목록
├── .env.example             # 환경 변수 설정 샘플
├── Dockerfile.backend       # FastAPI 서비스용 이미지 정의
├── Dockerfile.frontend      # Streamlit 서비스용 이미지 정의
├── docker-compose.yml       # backend + frontend 통합 실행 정의
├── .dockerignore
├── rag/
│   └── build_rag.py         # pgvector 검색 및 RAG 파이프라인
└── services/
    ├── clova_ocr.py         # CLOVA OCR 연동 및 문서 파서
    ├── llm_engine.py        # 스펙 갭 분석 및 자소서 생성 엔진
    └── papago.py             # 백엔드용 Papago 번역 모듈
```

## 로컬 실행

> 부트캠프에서 제공된 임시 서버 및 API 계정(Cloud DB, CLOVA Studio, CLOVA OCR, Papago)은 과정 종료로 현재 접근이 불가하며, 별도의 라이브 데모 서버는 운영하지 않습니다. 아래 방법으로 로컬에서 인프라 및 API 파이프라인 동작을 확인할 수 있으며, 외부 NCP AI/DB 연동 단계는 유효한 계정이 있어야 정상 동작합니다.

### Docker Compose (권장)

```bash
git clone https://github.com/min-jx-x/SpecFit-AI.git
cd SpecFit-AI

cp .env.example .env   # 본인 API 키로 채우기

docker compose build
docker compose up
```

- FastAPI 헬스체크: `http://localhost:8000/health`
- Streamlit 대시보드: `http://localhost:8501`

### 수동 실행 (참고용)

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

uvicorn main:app --host 0.0.0.0 --port 8000 --reload   # Terminal 1
streamlit run app.py                                    # Terminal 2
```

## 데모

- 전체 플로우(파일 업로드 → 기업/직무 입력 → 분석 요청): `docs/demo.gif`
- 인프라 정상 기동 확인: `docs/health_check.png`, `docs/docker_up_logs.png`

## 팀원 및 역할

| 이름 | 역할 | 주요 기여 |
| --- | --- | --- |
| 강민재 | PM / Infra & Backend | FastAPI API 파이프라인 구조 설계, NCP Compute Server 배포 및 프로세스 운영, OCR·RAG·LLM·Papago 모듈 간 인터페이스 설계, 장애 원인 진단 및 대응 조율. 프로젝트 종료 후 Docker/Docker Compose 컨테이너화 추가 진행 |
| 유희찬 | Frontend / UI-UX | Streamlit 대시보드 설계, 커스텀 CSS 다크 테마, Plotly 게이지 차트 및 반응형 탭 뷰어 구현 |
| 김대현 | RAG & DB Engineer | NCP Cloud DB for PostgreSQL 구축 및 `pgvector` 벡터 검색 알고리즘 구현, 합격자 스펙 데이터셋 전처리, 임베딩 파이프라인 및 RAG 검색 최적화 |
| 김성범 | AI & OCR Engineer | NCP CLOVA OCR API 연동 및 이미지/PDF 서류 파싱 예외 처리 통합 로직 개발, 서류 내 주요 키워드 추출 파서 설계 |
| 박창연 | LLM Prompt & Translation | 스펙 갭 진단, 직무 적합도, 자기소개서 생성 프롬프트 엔지니어링, NCP Papago API 연동 및 이력서 도메인 특화 용어 사전 매핑 개발 |

## 트러블슈팅

**1. NCP Cloud DB(PostgreSQL) 타임아웃 및 RAG 파이프라인 지연**
분석 요청 시 180초 타임아웃이 발생하며 예시 데이터가 출력되는 문제가 있었습니다. 원인은 DB 인스턴스 ACG(방화벽)에 5432 포트 인바운드 규칙이 누락되어 커넥션이 무한 대기 상태에 빠진 것이었습니다. 인프라 담당으로서 원인을 진단해 팀에 공유했고, ACG 규칙 추가 및 타임아웃/Fallback 로직 적용을 조율했습니다.

**2. LLM + Papago 연쇄 호출로 인한 응답 지연**
OCR 파싱, RAG 검색, LLM 분석, Papago 번역이 단일 요청 내에서 동기 처리되며 전체 응답 시간이 급증했습니다. 병목 구간을 진단해 공유했고, 프론트엔드 타임아웃을 300초로 상향하고 Papago 모듈을 경량화하도록 조율했습니다.

**3. 멀티 포맷 서류 파싱 시 데이터 구조 불일치(KeyError)**
파서별 추출 필드 유무에 따라 딕셔너리 구조가 달라져 `KeyError`가 발생했습니다. OCR/파서 담당자가 `.get()` 기반 방어적 프로그래밍과 스키마 정규화를 적용해 해결했습니다.

**4. Docker Compose 컨테이너 간 API 인증 실패(401 → Connection Refused → 500)**
컨테이너화 이후 로컬 실행 시 세 가지 오류가 순차적으로 발생했습니다. 먼저 `docker-compose.yml`에서 frontend 서비스가 `.env` 대신 존재하지 않는 호스트 환경변수(`API_KEY_CREDENTIAL`)를 참조하도록 설정되어 있어 backend와 다른 API 키를 사용하며 401이 발생했고, 이를 두 서비스 모두 `env_file: .env`로 통일해 해결했습니다. 이후 backend가 외부 NCP Cloud DB 및 CLOVA Studio, CLOVA OCR, Papago API에 접근하지 못해 500이 발생했는데, 로그(`could not translate host name`, `status=401 Invalid Key`)로 확인한 결과 부트캠프 계정 종료로 해당 리소스가 만료된 것이었습니다. 코드 문제가 아님을 확인하고, 인프라 및 API 파이프라인 계층까지의 정상 동작을 로컬 환경에서 별도로 검증했습니다.

---

Team project — NAVER Cloud Platform Bootcamp (2026)
