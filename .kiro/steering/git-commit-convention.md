---
inclusion: always
---

# HauntIDE Git Commit Convention

This document defines Git commit message rules for the HauntIDE project.
Follows [Conventional Commits](https://www.conventionalcommits.org/) standard.

## Commit Message Structure

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Example

```
feat(editor): Monaco Editor 할로윈 테마 적용

- Spooky 색상 팔레트 정의
- 커스텀 테마를 Monaco에 등록
- 다크 모드 기본 활성화

Closes #12
```

## Type (Required)

Must be lowercase.

| Type | Description | Example |
|------|-------------|---------|
| **feat** | New feature | `feat(ghost): 좀비 귀신 애니메이션 구현` |
| **fix** | Bug fix | `fix(score): 점수 계산 오류 수정` |
| **docs** | Documentation only | `docs(readme): 설치 가이드 업데이트` |
| **style** | Code formatting (no logic change) | `style(editor): ESLint 경고 제거` |
| **refactor** | Code refactoring | `refactor(api): API 클라이언트 구조 개선` |
| **test** | Test code | `test(score): ScoreCalculator 단위 테스트 추가` |
| **chore** | Build, package manager | `chore(deps): React 19.0 업그레이드` |
| **perf** | Performance improvement | `perf(editor): Monaco lazy loading 적용` |
| **ci** | CI/CD configuration | `ci(github): Actions 워크플로우 추가` |
| **build** | Build system | `build(vite): 번들 크기 최적화` |
| **revert** | Revert previous commit | `revert: feat(ghost): 좀비 애니메이션 되돌림` |

## Scope (Optional)

Lowercase only.

### Frontend Scope
- `editor`: Monaco Editor
- `ghost`: Ghost system
- `score`: Score/level system
- `share`: Code sharing
- `gallery`: Gallery page
- `ui`: Common UI components
- `store`: Zustand state
- `hook`: Custom hooks

### Backend Scope
- `lambda`: Lambda functions
- `api`: API Gateway
- `dynamodb`: DynamoDB
- `s3`: S3
- `iam`: IAM permissions
- `cloudfront`: CloudFront

### Common Scope
- `config`: Configuration files
- `deps`: Dependencies
- `deploy`: Deployment

### Scope Can Be Omitted
- Affects entire project
- Spans multiple scopes

## Subject (Required)

- **50 characters or less**
- **Imperative mood** (add, fix, remove)
- **No period at end**
- **No capitalization** (Korean is fine)
- **No issue numbers** (use footer)

### Examples

✅ `feat(editor): Monaco Editor 통합`
✅ `fix(ghost): 귀신 위치 계산 오류 수정`
✅ `docs(api): API 엔드포인트 문서화`

❌ `feat(editor): Monaco Editor를 통합했습니다.`
❌ `Fix(ghost): 귀신 버그 수정.`
❌ `feat: monaco editor integration (#12)`

## Body (Optional)

- Explain **why** changed, not **what**
- Explain **how** solved
- Multiple lines allowed (72 char line wrap recommended)
- Bullet points allowed (`-`, `*`)

## Footer (Optional)

### Issue References

```
Closes #123
Fixes #456
Resolves #789
Related to #321
```

### Breaking Change

Must be specified for API changes.

```
BREAKING CHANGE: API 응답 구조 변경

기존: { data: { code: "..." } }
변경 후: { success: true, data: { code: "..." } }
```

## Good Commit Message Checklist

- [ ] Type correctly selected?
- [ ] Scope clear? (if needed)
- [ ] Subject within 50 chars?
- [ ] Imperative mood?
- [ ] No period?
- [ ] Body explains "why"? (if needed)
- [ ] Issue number in footer? (if needed)
- [ ] Breaking change specified? (if needed)

## Forbidden Commit Messages

❌ `Update code` → Too vague
❌ `fix bug` → Which bug? Need scope and details
❌ `Added new feature for ghosts.` → No past tense, no period
❌ `FEAT: 에디터 추가` → Type must be lowercase
❌ `feat(Editor): Monaco 통합` → Scope must be lowercase
❌ `feat(ghost): 좀비 귀신 추가. (#123)` → Issue number in footer
❌ `wip` → Work In Progress only in personal branches

## Practical Tips

### 1. Commit Small and Often

✅ Multiple small commits:
```
feat(editor): Monaco Editor 통합
feat(editor): 할로윈 테마 적용
feat(editor): 언어 선택 기능 추가
```

❌ One large commit:
```
feat(editor): 에디터 기능 전체 구현
```

### 2. Avoid WIP Commits

❌ `wip`, `temp`, `save`
✅ If working in personal branch, squash later

### 3. Meaningful Merge Commits

❌ `Merge branch 'feature/ghost'`
✅ `Merge branch 'feature/ghost' into main`
```
귀신 시스템 통합:
- 에러 타입별 귀신 매핑
- 애니메이션 효과
- 사운드 시스템
```

## FAQ

**Q: Multiple files modified, one commit OK?**
A: If logically one change, OK. But separate if different features.

**Q: Must I use scope?**
A: Optional, but useful as project grows. Use consistently.

**Q: Can I write in Korean?**
A: Subject, Body, Footer: Korean OK. Type and Scope: English only.

**Q: Made a mistake in commit. How to fix?**
```bash
# Fix last commit message only
git commit --amend

# Add forgotten file to last commit
git add forgotten_file.ts
git commit --amend --no-edit
```

**Q: Want to combine multiple commits.**
```bash
# Combine last 3 commits
git rebase -i HEAD~3
# In editor, change pick to squash
```

## References

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Angular Commit Guidelines](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit)
- [Semantic Versioning](https://semver.org/)
