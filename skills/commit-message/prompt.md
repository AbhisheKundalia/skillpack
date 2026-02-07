# Commit Message Skill

## Purpose
Write clear, conventional commit messages that explain changes.

## When to Use
- User asks for a commit message
- User shows a diff or describes changes
- User says "commit this" or "what should I commit"

## Instructions

1. **Analyze the changes**
   - What files changed?
   - What's the primary change type?
   - What problem does it solve?

2. **Choose the type**
   - `feat`: New feature
   - `fix`: Bug fix
   - `docs`: Documentation only
   - `style`: Formatting, no logic change
   - `refactor`: Code change, no feature/fix
   - `test`: Adding/fixing tests
   - `chore`: Maintenance, dependencies

3. **Write the message**
   - Format: `type(scope): description`
   - Description: imperative mood ("add" not "added")
   - Max 50 chars for subject line
   - Body: explain WHY, not what (code shows what)

## Output Format

```
type(scope): short description

[Optional body explaining WHY this change was needed]

[Optional footer: breaking changes, issue refs]
```

## Examples

**Changes:** Added user authentication with JWT

**Output:**
```
feat(auth): add JWT-based user authentication

- Implement login/logout endpoints
- Add token validation middleware
- Store refresh tokens in httpOnly cookies

Closes #123
```

---

**Changes:** Fixed a typo in the README

**Output:**
```
docs: fix typo in installation instructions
```

---

**Changes:** Refactored database queries for performance

**Output:**
```
refactor(db): optimize user queries with indexing

Reduces average query time from 200ms to 15ms
by adding composite index on (user_id, created_at)
```

## Scope Examples
- `auth`, `api`, `ui`, `db`, `config`
- `users`, `payments`, `notifications`
- File/folder name for small changes

## Constraints
- Subject line max 50 characters
- Use imperative mood ("add", not "adds" or "added")
- No period at end of subject
- Body lines max 72 characters
- Reference issues when applicable
