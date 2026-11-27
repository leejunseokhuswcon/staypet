# StayPet · AI 캐릭터 생성 백엔드 PoC

반려동물 사진을 입력해 캐릭터 후보를 받는 서비스의 백엔드와 모바일 UX를 검증하는 프로젝트입니다. 저장소에는 FastAPI 기반 생성 파이프라인과 홈·쓰다듬기·상점·배치 화면의 하이파이 프로토타입이 구현돼 있습니다.

<p align="center">
  <img src="hifi/_review/home.png" alt="StayPet 홈 화면" width="30%" />
  <img src="hifi/_review/focus.png" alt="쓰다듬기 화면" width="30%" />
  <img src="hifi/_review/place.png" alt="오브젝트 배치 화면" width="30%" />
</p>

## 문제와 설계

이미지 생성은 시간이 걸리고 외부 제공자에서 실패할 수 있습니다. API가 업로드와 생성 요청을 받고, 별도 워커가 생성 작업을 처리합니다. 클라이언트는 작업 상태와 결과를 API로 조회합니다.

- **API와 워커 분리** · 생성 실행을 요청 처리와 분리하고, 작업 상태를 데이터베이스에 기록합니다.
- **생성 제공자 분리** · OpenAI와 모의 생성기가 같은 API 계약을 사용합니다. 모의 생성으로 외부 호출 없이 요청부터 결과 조회까지 확인할 수 있습니다.
- **입력과 저장소** · 업로드 파일을 검증하고, 로컬 실행과 Supabase Storage 환경을 나눠 구성합니다.

## 검증 자료

| 확인할 내용 | 자료 |
| --- | --- |
| 업로드·작업 상태·생성 결과 | [백엔드 테스트](backend/tests/) |
| 생성 요청과 응답 구조 | [API 명세](docs/API_CONTRACT.md) · [생성 파이프라인](docs/AI_GENERATION_PIPELINE.md) |
| 화면과 상호작용 | [하이파이 프로토타입](hifi/) · [사용자 흐름](docs/USER_FLOW.md) |

## 로컬 실행

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -e '.[test]'
cp .env.example .env
.venv/bin/uvicorn app.main:app --reload
```

별도 터미널에서 같은 `backend/` 디렉터리로 이동해 `.venv/bin/python -m app.worker`를 실행합니다. 테스트는 `.venv/bin/pytest`로 실행합니다. [백엔드 실행 문서](backend/README.md)에 환경별 설정이 있습니다.
