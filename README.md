# Hello LangGraph

LangGraph를 사용한 AI 에이전트 개발 프로젝트입니다. 그래프 기반 워크플로우를 통해 복잡한 AI 작업을 체계적으로 관리할 수 있습니다.

## 🚀 프로젝트 개요

이 프로젝트는 LangGraph 프레임워크를 활용하여 AI 에이전트를 개발하고 테스트하는 환경을 제공합니다. 다양한 워크플로우 패턴을 Jupyter 노트북을 통해 학습하고 실습할 수 있습니다.

## 📋 주요 기능

- **그래프 기반 워크플로우**: StateGraph를 사용한 복잡한 AI 작업 흐름 관리
- **조건부 분기**: 상황에 따른 동적 경로 선택
- **API 통합**: 외부 서비스와의 연동
- **상태 관리**: SQLite를 활용한 체크포인트 시스템
- **개발 환경**: Jupyter 노트북 기반의 인터랙티브 개발

## 🛠️ 기술 스택

- **Python**: 3.13+
- **LangGraph**: 0.6.6
- **LangChain**: 0.3.27
- **Jupyter**: 노트북 환경
- **SQLite**: 상태 저장소
- **uv**: 패키지 관리

## 📁 프로젝트 구조

```
hello-langgraph/
├── main.ipynb              # 기본 LangGraph 예제
├── main_command.ipynb      # 명령어 기반 워크플로우
├── main_conditional.ipynb # 조건부 분기 예제
├── main_send_api.ipynb     # API 연동 예제
├── pyproject.toml         # 프로젝트 설정
├── uv.lock                # 의존성 잠금 파일
└── README.md              # 프로젝트 문서
```

## 🚀 시작하기

### 1. 프로젝트 클론
```bash
git clone <repository-url>
cd hello-langgraph
```

### 2. 의존성 설치
```bash
uv sync
```

### 3. Jupyter 노트북 실행
```bash
uv run jupyter notebook
```

### 4. 환경 변수 설정
`.env` 파일을 생성하고 필요한 API 키를 설정하세요:
```env
OPENAI_API_KEY=your_openai_api_key_here
```

## 📚 노트북 가이드

### 기본 워크플로우 (`main.ipynb`)
- StateGraph 기본 사용법
- 상태 정의 및 노드 연결
- 그래프 실행 및 결과 확인

### 명령어 기반 워크플로우 (`main_command.ipynb`)
- 사용자 명령어 처리
- 동적 워크플로우 생성
- 명령어별 분기 처리

### 조건부 분기 (`main_conditional.ipynb`)
- 조건에 따른 경로 선택
- 복잡한 의사결정 로직
- 동적 워크플로우 구성

### API 연동 (`main_send_api.ipynb`)
- 외부 API 호출
- 데이터 처리 및 변환
- 에러 핸들링

## 🔧 개발 환경 설정

### Python 버전
- Python 3.13 이상 필요
- `.python-version` 파일로 버전 고정

### 가상환경
- `uv`를 사용한 의존성 관리
- 자동 가상환경 생성 및 관리

### Jupyter 커널
- 프로젝트별 커널 설정
- LangGraph 패키지 포함된 환경

## 📖 학습 자료

- [LangGraph 공식 문서](https://langchain-ai.github.io/langgraph/)
- [LangChain 문서](https://python.langchain.com/)
- [Jupyter 노트북 가이드](https://jupyter-notebook.readthedocs.io/)

## 🤝 기여하기

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 📞 문의

프로젝트에 대한 문의사항이 있으시면 이슈를 생성해주세요.
