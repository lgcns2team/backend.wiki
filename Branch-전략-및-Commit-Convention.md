## Branch 전략
### 기본 브랜치
브랜치 | 역할
-- | --
main | 언제나 배포된 상태 또는 배포해도 되는 상태만 유지
develop | 기능(feature)들을 통합하는 개발 브랜치. 안정화 후 main으로 머지

main과 develop은 직접 커밋 금지 — 반드시 PR 머지로만 변경

---
### 기능 개발 브랜치
브랜치 네이밍 예시
```
feature/<기능명>
fix/<버그명>
hotfix/<긴급수정명>
```

feature 브랜치 생성 및 PR 흐름
1. feature 브랜치에서 기능 개발 및 커밋
```
# develop 최신화
git checkout develop
git pull origin develop

# 기능 브랜치 생성
git checkout -b feature/chat
```
2. 원격 저장소 푸시
`git push -u origin feature/chat`
- GitHub에서 feature → develop PR 생성
- 코드 리뷰 후 develop에 머지

---
### Hotfix 흐름
develop에서 직접 분기
```
git checkout develop
git pull origin develop
git checkout -b hotfix/war-bug
```
- 수정 후 PR 생성: hotfix → develop

---
## Commit Convention

| 타입 | 기능 |
|------|------|
| **feat** | 기능 추가 |
| **fix** | 버그 수정 |
| **hotfix** | 긴급 버그 수정 |
| **refactor** | 기능 변화 없이 코드 개선 |
| **docs** | 문서 수정 (README, API 명세 등) |
| **test** | 테스트 코드 추가/수정 |
| **chore** | 빌드/패키지/배포 설정 변경 |
| **revert** | 이전 커밋 되돌리기 |

