# RAG (Retrieval-Augmented Generation) 시스템

ChromaDB를 사용한 벡터 데이터베이스 기반 RAG 시스템입니다.

## 기능

- 벡터 데이터베이스 (ChromaDB)를 사용한 문서 저장 및 검색
- 텍스트 파일, PDF 문서 처리
- 문서 청크 분할 및 임베딩
- 유사도 기반 문서 검색
- OpenAI API를 사용한 답변 생성

## 설치

```bash
pip install -r requirements.txt
```

## 환경 설정

`.env` 파일을 생성하고 OpenAI API 키를 설정하세요:

```
OPENAI_API_KEY=your_api_key_here
```

## 사용법

### 기본 사용 예제

```python
from rag_system import RAGSystem

# RAG 시스템 초기화
rag = RAGSystem(
    collection_name="my_rag",
    persist_directory="./chroma_db",
    use_openai=True
)

# 텍스트 추가
text = "여기에 문서 내용을 입력하세요..."
rag.add_text(text, source="example")

# 검색
results = rag.search("검색 쿼리", n_results=5)

# 답변 생성 (OpenAI API 필요)
answer = rag.generate_answer("질문을 입력하세요")
print(answer)
```

### 파일에서 문서 추가

```python
# 단일 파일 추가
rag.add_documents_from_file("./documents/sample.txt")

# 디렉토리의 모든 파일 추가
rag.add_documents_from_directory("./documents")
```

### 예제 실행

```bash
python example.py
```

## 프로젝트 구조

```
pymaba/
├── vector_store.py         # ChromaDB 벡터 스토어
├── document_processor.py   # 문서 처리 및 청크 분할
├── rag_system.py           # RAG 시스템 메인 클래스
├── example.py              # 사용 예제
├── requirements.txt        # 의존성 패키지
└── README.md              # 문서
```

## 주요 클래스

### VectorStore
- ChromaDB 기반 벡터 데이터베이스
- 문서 추가, 검색, 삭제 기능

### DocumentProcessor
- 텍스트 파일, PDF 처리
- 문서를 청크로 분할
- 메타데이터 생성

### RAGSystem
- 전체 RAG 파이프라인 관리
- 문서 추가 및 검색
- OpenAI API를 사용한 답변 생성

## 지원 파일 형식

- 텍스트 파일 (.txt)
- 마크다운 파일 (.md)
- PDF 파일 (.pdf)

## 설정 옵션

- `chunk_size`: 문서 청크 크기 (기본값: 1000)
- `chunk_overlap`: 청크 간 겹침 크기 (기본값: 200)
- `collection_name`: 벡터 DB 컬렉션 이름
- `persist_directory`: 벡터 DB 저장 경로
- `use_openai`: OpenAI API 사용 여부

## 라이선스

MIT
