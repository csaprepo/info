# AI Agent Instructions

## Repository purpose

이 저장소는 CSAP 공개 저장소 모음의 시작점이다. 프로젝트 소개, FAQ, 공지, 제도 안내와 다른 저장소로 이동하는 링크를 제공한다.

## Start here

1. 전체 구성과 이용 경로는 `README.md`에서 확인한다.
2. 공식 게시물과 원문 출처는 `SOURCES.md`에서 확인한다.
3. 질문 주제에 따라 `faq/`, `notices/`, `docs/system-guide/`를 검색한다.

## Source of truth

- 이 저장소의 Markdown은 검색과 이해를 위한 프로젝트 변환본이다.
- 인증 신청, 평가와 법적 판단에는 `SOURCES.md`가 연결하는 KISA·CSAP 공식 게시물과 최신 원문을 우선한다.
- 프로젝트 설명을 KISA의 공식 입장이나 공식 배포물로 표현하지 않는다.

## Repository map

- `faq/`: CSAP FAQ Markdown
- `notices/`: 주요 공지의 Markdown 변환본
- `docs/system-guide/`: 제도 안내서 Markdown
- `SOURCES.md`: 공식 게시물 URL과 적용 경로

## Reading and answering guidance

- 파일명과 제목을 `rg`로 먼저 검색하고, 관련 Markdown을 찾은 뒤 `SOURCES.md`의 공식 출처를 확인한다.
- 사용자 질문에는 가장 구체적인 Markdown 파일 경로와 공식 게시물 링크를 함께 제시한다.
- 공식 원문에 직접 적힌 내용과 프로젝트의 정리·해석을 구분한다.
- 확인된 사실, 확인할 수 없는 내용과 추론을 구분하며 자료가 없다는 이유로 결론을 만들지 않는다.
- 오래된 공지와 최신 공지가 충돌하면 최신 공식 자료를 우선한다.
- 인증기준은 `csaprepo/controls`, 실무 양식은 `csaprepo/guides`, 인증 서비스 현황은 `csaprepo/services`를 사용한다.

## Editing guardrails

- FAQ, 공지와 안내자료는 Markdown으로 관리한다.
- 동일 내용을 JSON으로 다시 만들지 않는다.
- 변환 문서의 의미를 바꾸는 작업은 대상 파일과 공식 출처를 먼저 제시하고 사용자의 명시적 요청을 확인한다.
- 지속적인 변경은 변환본만 고치지 말고 출처·생성 과정과 관련 저장소에 미치는 영향을 함께 확인한다.
- 사용자가 요청하지 않은 문서의 의미나 링크 구조를 임의로 변경하지 않는다.
- 기존 작업 트리의 관련 없는 사용자 변경사항을 보존한다.

## Instruction scope

- 이 파일에는 지속적으로 적용되는 저장소 전체 규칙만 유지한다.
- 일회성 작업 절차는 `AGENTS.md`에 누적하지 않고 스크립트나 별도 운영 문서로 관리한다.
- 하위 폴더에 별도 `AGENTS.md`가 생기면 해당 파일에 가장 가까운 지침을 우선한다.

## Validation

- Markdown 링크와 저장소 간 이동 링크를 확인한다.
- FAQ·공지 파일이 `SOURCES.md`의 출처와 대응하는지 확인한다.
- 의도하지 않은 JSON이나 생성 산출물이 추가되지 않았는지 확인한다.
- 변경 후 `git diff --check`와 `git status --short`를 확인한다.
