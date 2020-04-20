# 그라운드 룰

## 스크럼

- 시간 : 11 ~ 12시 언저리
- 회고는 따로 하지 않음.
- 전날 회고와 스크럼을 겸함.
- HackMD에서 같이 작성하고, Wiki에 저장

## Git Flow

- `develop`이 default branch
- branch rule
    - `master`: 배포 되는 브랜치
    - `develop`: 기능 구현 완료가 되면 PR을 보내는 default branch
    - `feature/{class}/{feature}`
    - ex) `feature/be/xxx`
- Commit Message Convention
    - [이슈 번호] 소문자: 강운님 바보 
    - ex) [#1] feat: feature 내용
    - feat: 새로운 기능 추가
    - refactor: 기능 개선, 코드 리팩토링
    - fix: 버그 수정
    - chore: 코드를 건들지 않는 작업
    - style: indent 수정, 주석제거, 빈 줄 제거, 오타 수정
    - test: 테스트 코드 작성
    - docs: 문서 수정

## GitHub

- Issue 관리
    - [클래스명] Issue 제목
    - Issue Template 사용
- PR 관리
    - [Issue번호] PR 제목
    - PR Template 
    - [Auto Close](https://github.com/codesquad-member-2020/todo-9/pull/147)를 사용할 필요가 있는 경우 PR에 Close Keyword를 적어서 Issue Close가 가능합니다.
- Label
    - Feature
    - iOS / FE / BE
    - iOS 리뷰 요청/ FE 리뷰 요청 / BE 리뷰 요청
    - Suggestion: 제안
    - Team: Team Issue < API 규격이라던지...
    - Test: Test Code 작성
    - Deploy: 배포관련 PR에 작성
