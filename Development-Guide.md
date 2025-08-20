# Conventions
### coding convention

[Google Java Style](https://google.github.io/styleguide/javaguide.html) 적용, 들여쓰기/탭 크기 4

### commit message convention

`작업 타입`

- **feat:** 기능 구현
- **fix:** 오류 해결
- **refactor:** 코드 개선/구조 변경
- **set:** 설정 수정

`{jira 티켓넘버} {작업 타입}: {작업 내용}` 형식으로 커밋 메시지 작성

### git branch convention

**main**: 제품 출시 브랜치

**develop**: 개발 브랜치

**feat/{jira 티켓넘버}**: 새로운 기능 브랜치

**fix/{jira 티켓넘버}**: 오류 해결 브랜치

**refactor/{jira 티켓넘버}**: 리팩토링 브랜치

**setting/{jira 티켓넘버}**: 설정 브랜치

---
# Development Workflow

1. jira에서 이슈를 등록한다. 
2. jira에서 작업할 이슈에 대한 브랜치를 생성한다. 
3. 해당 브랜치에서 작업을 수행한다. 
4. jira에서 PR을 생성한다. 
5. github에서 PR을 검토하고 병합한다.