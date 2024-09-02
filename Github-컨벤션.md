개발 기간 중 준수한 Github 규약입니다.

## Branch

### Fixed Branch
- `main` (default): 개발 서버를 배포하는 브랜치로, 기능 개발 및 버그 픽스가 완료된 코드가 Merge 되는 Target Branch 입니다.

### Category for Temporary Branch
`main` 브랜치로부터 분기되어 개발이 진행되며, 완료 시 `main` 브랜치로 Merge 됩니다. Merge 후에는 해당 브랜치를 삭제합니다.

- `feat/#{issue_number}`: 디자인 포함 기능 개발 브랜치, 기능 개발을 위한 브랜치
- `fix/#{issue_number}`: 버그 픽스 브랜치, 버그 픽스를 위한 브랜치
- `docs/#{issue_number}`: 문서 작성 브랜치, 문서 작성을 위한 브랜치
- `refactor/#{issue_number}`: 리팩토링 브랜치, 리팩토링을 위한 브랜치
- `chore/#{issue_number}`: 기타 작업 브랜치, 기타 작업을 위한 브랜치
- `test/#{issue_number}`: 테스트 브랜치, 테스트를 위한 브랜치

## Commit Message Convention

```
#{issue_number} {title}

{description}
```

## Pull Request Convention

### Format

Title
```
[{category}/#{issue_number}] {title}
```

Description
```md
# 세부 구현
- 한 일 1
- 한 일 2
- 한 일 3
- ...
```

### Code Review Rule
- 코드 리뷰는 3명 이상의 팀원이 리뷰를 진행합니다. 팀장과, 내가 수정한 부분을 먼저 작성한 팀원을 리뷰어로 지정합니다.
- 각 코멘트의 경우 해결 시 Resolve 합니다. (Resolve 는 리뷰어, 리뷰이 둘 다 가능합니다.)

#### Result
> 코드 리뷰 결과는 다음을 나타내며, 각 결과에 따라 다음과 같은 행동을 취합니다

|Result| Description                                                                                        |
|---|----------------------------------------------------------------------------------------------------|
|`Approve`| 모든 코드가 정상적으로 이행되며, 이상이 없고, 수정사항 없음. _(Merge 허용)_                                                   |
|`Comment`| 코드는 이상이 없으나, 주석 누락, 로직 간략화 등 수정 사항을 제안하거나 코드 관련 질문의 경우 사용. _(약한 수정 권고, 다른 사람의 Approve 후 Merge 허용)_ |
|`Request Change`| 코드를 수정하는 것을 강력히 권고함. _(수정 강제, Merge 불가)_                                                           |

## Merge Strategy
- Pull Request 를 통해 `Approve` 수가 **4개 이상**인 경우에 허용합니다. 
- 커밋이 많은 경우 `Squash`, 커밋이 별로 없고, 각 커밋이 의미를 담고 있는 경우 `Rebase`를 기본 전략으로 합니다.
- Target Branch 는 `main` 으로 설정합니다.