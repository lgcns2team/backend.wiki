branch 전략
main
- 언제나 배포된 상태 or 배포해도 되는 상태
- 직접 커밋 금지, 무조건 PR/머지로만 변경

develop
- 각 기능(feature)들이 여기 모였다가, 안정화되면 main으로 올라감

feature/기능명, test/ 등


commit convention
feat: 기능 추가
fix: 버그 수정
hotfix: 긴급 버그 수
refactor: 기능 변화 없이 코드 개선
docs: 문서 수정(README 등)
test: 테스트 코드
chore: 빌드/패키지/배포 설정 변경
revert: 이전 커밋 되돌리기
