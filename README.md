# 가치보드 (GachiBoard) — Frontend

> 여러 사용자가 실시간으로 화이트보드·칸반·파일을 함께 편집하며 협업할 수 있는 웹 서비스 **가치보드(GachiBoard)**의 프론트엔드 저장소입니다.
>
> - **데모 영상**: [YouTube 시연 영상 보기](https://youtu.be/C7SmnCEerP8)
> - **백엔드 저장소**: [Malloc72P/GachiBoardBackend](https://github.com/Malloc72P/GachiBoardBackend)

## 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 진행 기간 | 2020.01 ~ 2020.08 (2인 졸업작품) |
| 수상 내역 | 한국공학대학교(구 한국산업기술대학교) 컴퓨터공학과 졸업작품 **학과 1등** · **2020 산학협동 산업기술대전 한국산업기술평가관리원 원장상** |
| 주요 역할 (Malloc72P) | 무한 캔버스(확대·축소·미니맵), 화이트보드 아이템 및 실시간 동기화, 실행 취소·다시 실행(Undo/Redo), 칸반 보드, 클라우드 스토리지, 프로젝트 관리 |

## 주요 기능

- **무한 캔버스 & 화이트보드 (`Paper.js`)**
  - 자유 드로잉, 도형·텍스트·그룹 편집, 확대·축소, 미니맵 네비게이션
  - `Socket.IO` 기반 실시간 아이템 동기화 및 점유 아이템 충돌 방지(`OccupiedItemBlinder`)
  - 작업 이력 스택 기반 실행 취소·다시 실행(`undo-redo-stack`) 및 단축키 지원
  - 이미지·파일 가져오기/내보내기(`ImportFile` / `ExportFile`)
- **칸반 보드 & 프로젝트 관리**
  - 프로젝트 생성·초대 코드 참여, 실시간 칸반 카드·태그 동기화
- **클라우드 스토리지**
  - 프로젝트별 파일 업로드·다운로드·메타데이터 관리(백엔드 MongoDB GridFS 연동)
- **실시간 커뮤니케이션 *(팀원 담당)***
  - Mediasoup(WebRTC) 기반 화상 채팅, 텍스트 채팅, 커서 추적(공동 구현), 컨텍스트 메뉴·도구 패널

## 기술 스택

- **Framework & Language**: Angular 9, TypeScript 3.7, RxJS 6, Angular Material
- **Canvas & Interaction**: Paper.js, Hammer.js, `undo-redo-stack`, `ngx-color-picker`
- **Realtime**: Socket.IO (`ngx-socket-io`), Mediasoup Client (WebRTC)

## 디렉터리 구조

```text
src/app/
├─ Controller/        # WebSocket 매니저, 프로젝트·클라우드 스토리지·인증 API 컨트롤러
├─ DTO/               # 화이트보드 아이템, 칸반, 파일 메타데이터, 소켓/REST 패킷 DTO
├─ Model/
│  ├─ Whiteboard/     # InfiniteCanvas, Whiteboard-Item, CursorTracker, VideoChat, TextChat 등
│  ├─ NormalPagesManager/ # 클라우드 스토리지·사이드바·공통 UI 매니저
│  └─ Helper/         # HTTP/라우터/공통 열거형 유틸리티
└─ View/
   ├─ Whiteboard/     # 화이트보드 메인, 미니맵, 도구 패널, 컨텍스트 메뉴, 화상/텍스트 채팅
   └─ NormalPages/    # 메인/홈, 프로젝트 초대, 칸반, 클라우드 스토리지, 소셜 로그인
```

## 실행 참고

> 본 저장소는 2020년 졸업작품 아카이브로 **Node.js 12 / Angular 9** 환경 기준으로 작성되었습니다.

```bash
npm install
npm start
```

- 백엔드 서버([GachiBoardBackend](https://github.com/Malloc72P/GachiBoardBackend))와 로컬 SSL 인증서(`src/assets/ssl/`) 및 OAuth 설정이 필요합니다.
