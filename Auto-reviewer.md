## 목차

## GitHub app 설치

[auto-assign](https://github.com/apps/auto-assign)  ← 페이지에서 사용할 레파지토리에 설치를 한다.

## GitHub actions에 flow 작성

```yaml
# .github/workflows/autoAssign.yml
name: 'Auto Assign'
on: pull_request_target

jobs:
  add-reviews:
    runs-on: ubuntu-latest
    steps:
      - uses: kentaro-m/auto-assign-action@v1.1.2
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
```

## app 설정 작성

```yaml
# .github/auto_assign.yml
# Set to true to add reviewers to pull requests
addReviewers: true
# assignee를 작성자로 설정한다.
addAssignees: author
# A list of reviewers to be added to pull requests (GitHub user name)
reviewers:
  - rolled-potatoes
  - yejineee
  - pkiop
  - dbstrwnekd

# A number of reviewers added to the pull request
# Set 0 to add all the reviewers (default: 0)
numberOfReviewers: 0

# A list of assignees, overrides reviewers if set
# assignees:
#   - assigneeA

# A number of assignees to add to the pull request
# Set to 0 to add all of the assignees.
# Uses numberOfReviewers if unset.
# numberOfAssignees: 2

# A list of keywords to be skipped the process that add reviewers if pull requests include it
# skipKeywords:
#   - wip
```

특별한 이름을 지정하지 않는 이상 파일 이름은 `.github/auto_assign.yml` 로 해야 한다.

## 참고

[auto-assign-action](https://github.com/kentaro-m/auto-assign-action)