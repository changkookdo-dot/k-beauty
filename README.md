# K 뷰티 문구 검문소

K-뷰티 화장품 라벨이 미국 FDA 규정(MoCRA, 21 CFR Part 701)에 맞는지 AI가 1차로 검수하고, 전문가가 최종 승인하는 서비스입니다. 현재 기획 단계입니다.

> 이 서비스는 FDA 승인을 대행하지 않으며, 최종 판단은 전문가 검토 후 확정됩니다.

## 검수 흐름

1. **AI 1차 검수**: 라벨 시안과 전성분표를 올리면 9개 항목을 PASS/WARN/FAIL로 판정합니다.
2. **수정본 재업로드**: 모든 항목이 PASS가 될 때까지 고쳐서 다시 올립니다.
3. **전문가 승인**: 전문가가 승인하면 검수 완료 PDF를 발행합니다.

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 프론트엔드 | React 18+, TypeScript, Vite, Tailwind CSS, Axios |
| 백엔드 | Python 3.11+, FastAPI, SQLAlchemy 2.0, JWT, ReportLab |
| 데이터베이스 | Supabase PostgreSQL + pgvector |
| AI (ML/DL/LLM) | 모델: OpenAI gpt-6-luna(텍스트·Vision), text-embedding-3-small<br>프레임워크: LangGraph, LlamaIndex<br>벡터 DB: pgvector<br>문서 처리: PyMuPDF, pdfplumber, openpyxl, Pillow<br>외부 API: openFDA |
| 배포 | 미정 (조원 합의 필요) |
| 협업 도구 | GitHub, VS Code, Claude |

## 문서

- [기획서](docs/기획서.md)
- [기획서 Word 파일](docs/파이널_프로젝트_4조기획서.docx)
