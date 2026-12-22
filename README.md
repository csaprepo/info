# CSAP Open Data

클라우드컴퓨팅서비스 보안인증제(CSAP)의 공개 자료를 목적별로 정리한 저장소 모음입니다. 이 `info` 저장소는 전체 프로젝트의 메인 페이지이자 다른 공개 저장소로 이동하는 시작점입니다.

> 이 프로젝트는 공식 인증기관이 운영하는 저장소가 아닙니다. 실제 인증 신청과 평가에는 KISA 공식 페이지에서 최신 원문과 개정 여부를 확인하세요.

## 저장소 바로가기

| 저장소 | 내용 | 바로가기 |
| --- | --- | --- |
| Controls | 인증기준 해설서, 통제항목별 Markdown | [csaprepo/controls](https://github.com/csaprepo/controls) |
| Guides | 인증 신청 자료, 취약점 점검 가이드, 변경·신고 안내 | [csaprepo/guides](https://github.com/csaprepo/guides) |
| Tools | 수수료 계산기 등 선택형 지원 도구 | [csaprepo/tools](https://github.com/csaprepo/tools) |
| Services | CSAP 인증서 발급현황 JSON·CSV 데이터 | [csaprepo/services](https://github.com/csaprepo/services) |
| Schemas | 저장소 공통 JSON Schema와 데이터 구조 | [csaprepo/schemas](https://github.com/csaprepo/schemas) |

## 무엇을 찾고 있나요?

- 인증기준을 통제번호로 찾기 → [Controls](https://github.com/csaprepo/controls)
- 신청 양식이나 취약점 점검 자료 확인 → [Guides](https://github.com/csaprepo/guides)
- 자산관리대장 작성 항목 확인 → [자산관리대장](https://github.com/csaprepo/guides/tree/main/application/converted/02.%20자산관리대장)
- 인증유형별 보안운영명세서 확인 → [보안운영명세서](https://github.com/csaprepo/guides/tree/main/application/converted/03.%20보안운영명세서)
- 사후 서면평가 증적 확인 → [사후 서면평가 증적 제출 목록](https://github.com/csaprepo/guides/tree/main/application/converted/04.%20사후%20서면평가%20증적%20제출%20목록)
- 수수료 계산기 실행 → [Tools](https://github.com/csaprepo/tools)
- 인증받은 서비스 목록 조회 → [Services](https://github.com/csaprepo/services)
- JSON 필드와 검증 규칙 확인 → [Schemas](https://github.com/csaprepo/schemas)

## Info 저장소 구성

- [`faq/`](faq/): CSAP FAQ Markdown 문서
- [`notices/`](notices/): 주요 공개 공지의 Markdown 변환본
- [`docs/system-guide/`](docs/system-guide/): 보안인증제도 안내서 Markdown
- [`SOURCES.md`](SOURCES.md): 공식 게시물 직접 URL, 적용 경로, 첨부파일 SHA-256

PDF, HWP, ZIP 원문은 저장소에 포함하지 않습니다. 필요한 원문은 `SOURCES.md`의 공식 게시물에서 내려받고 기록된 SHA-256과 비교할 수 있습니다.

## 저장소별 출처

- [Info](SOURCES.md)
- [Controls](https://github.com/csaprepo/controls/blob/main/SOURCES.md)
- [Guides](https://github.com/csaprepo/guides/blob/main/SOURCES.md)
- [Tools](https://github.com/csaprepo/tools/blob/main/SOURCES.md)
- [Services](https://github.com/csaprepo/services/blob/main/SOURCES.md)
- [Schemas](https://github.com/csaprepo/schemas/blob/main/SOURCES.md)

## 공식 페이지

- [KISA CSAP 자료실](https://isms-p.or.kr/ntcn/rcsrm/selectGnrlVrtlRcsrmList.do)
- [KISA CSAP 인증서 발급현황](https://isms-p.or.kr/sttus/vrtl/selectVrtlCrtfctList.do)

## 이용 시 참고

- 구조화 데이터와 변환본은 검색·비교·자동화 편의를 위한 참고 자료입니다.
- 제출 서류, 인증기준, 수수료, 평가 절차는 적용 전에 최신 공식 자료를 다시 확인하세요.
- 각 저장소의 데이터 형식은 [Schemas](https://github.com/csaprepo/schemas)를 기준으로 관리합니다.
