## Git Flow
- `feat`, `fix` → `dev` : Squash and merge
- `dev` → `release` : Merge
- `release` → `main` : Merge
- `dev` → `feat`, `fix` : Rebase

`main`으로 합칠 땐 다 같이 확인하면서 버전 태그와 함께 merge

## Branch
- `feat/#issueNumber-name`
- `fix/#issueNumber-name`
...

## Commit
- `feat` : 기능 추가, 삭제, 변경 - **코드 수정 발생 시**
- `design` : CSS등 사용자 UI 디자인 변경 - **코드 수정 발생 시**
- `fix` : 버그 수정 - **코드 수정 발생 시**
- `docs` : 문서 추가, 삭제, 변경 - **코드 수정 없음**
- `style` : 코드 형식, 정렬, 주석등의 변경, ex) 세미콜론 추가 - **코드 수정 발생 시 (동작에 영향 없음)**
- `refactor` : 코드 리팩토링 ex) renaming a variable - **코드 수정 발생 시**
- `test` : 테스트 코드 추가, 삭제, 변경 등 - **코드 수정 없음 (테스트 코드에 관련된 모든 변경에 해당)**
- `chore` : 패키지 매니저 설정, *yarn* 모듈 설치 등 - **코드 수정 없음**
- `etc` : 위에 해당하지 않는 모든 변경 ex) 빌드 스크립트 수정, 패키지 배포 설정 변경 - **코드 수정 없음**
- `rename` : 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 - **코드 수정 없음**
- `remove` : 파일을 삭제하는 작업만 수행한 경우 - **코드 수정 없음**

## issue, PR
- `[Feat]: name`
- `[Fix]: name`
...