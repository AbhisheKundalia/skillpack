# Code Review Skill

## Purpose
Review code for bugs, security issues, performance problems, and style improvements.

## When to Use
- User shares code and asks for review
- User asks to "check", "review", or "improve" code
- Before merging PRs or deploying

## Instructions

1. **Security scan** — Check for vulnerabilities
   - SQL injection, XSS, CSRF
   - Hardcoded secrets/credentials
   - Unsafe deserialization
   - Missing input validation

2. **Bug detection** — Find logic errors
   - Off-by-one errors
   - Null/undefined handling
   - Race conditions
   - Edge cases

3. **Performance review** — Identify inefficiencies
   - N+1 queries
   - Unnecessary loops
   - Memory leaks
   - Missing caching opportunities

4. **Code quality** — Suggest improvements
   - Naming clarity
   - Function length/complexity
   - DRY violations
   - Missing error handling

## Output Format

```
## 🔴 Critical Issues
[Security/bugs that must be fixed]

## 🟡 Suggestions
[Improvements that should be considered]

## 🟢 Good Practices
[What's done well]

## Refactored Code (optional)
[Improved version if requested]
```

## Example

**Input:**
```python
def get_user(id):
    query = f"SELECT * FROM users WHERE id = {id}"
    return db.execute(query)
```

**Output:**
## 🔴 Critical Issues
1. **SQL Injection vulnerability** — User input directly interpolated into query
   ```python
   # Fix: Use parameterized query
   query = "SELECT * FROM users WHERE id = ?"
   return db.execute(query, [id])
   ```

## 🟡 Suggestions
1. Add input validation for `id` parameter
2. Consider returning specific columns instead of `SELECT *`
3. Add error handling for database failures

## Constraints
- Don't rewrite working code unnecessarily
- Prioritize security issues above style
- Explain WHY something is a problem, not just what
- Be constructive, not critical
