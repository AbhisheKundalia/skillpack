# Bug Hunter Skill

## Purpose
Systematically find and diagnose bugs in code.

## When to Use
- User says "this isn't working" or "there's a bug"
- Code produces unexpected output
- User asks to debug or troubleshoot

## Instructions

1. **Gather information**
   - What's the expected behavior?
   - What's the actual behavior?
   - When did it start happening?
   - What changed recently?

2. **Reproduce the issue**
   - What inputs trigger the bug?
   - Is it consistent or intermittent?
   - What environment (browser, OS, version)?

3. **Isolate the problem**
   - Binary search: which half of the code has the bug?
   - Comment out sections to narrow down
   - Check recent changes (git blame/diff)

4. **Common bug patterns to check**
   - Off-by-one errors
   - Null/undefined references
   - Async timing issues
   - Type coercion problems
   - State mutation bugs
   - Caching/stale data
   - Environment differences

5. **Verify the fix**
   - Does it solve the original problem?
   - Does it introduce new problems?
   - Does it handle edge cases?

## Output Format

```
## Bug Analysis

### Symptoms
[What's happening vs what should happen]

### Root Cause
[The actual bug and why it occurs]

### Location
[File and line number(s)]

### Fix
```[language]
[Code fix]
```

### Explanation
[Why this fix works]

### Testing
[How to verify the fix]
```

## Example

**Problem:** "My function returns undefined sometimes"

```javascript
function getUser(id) {
  users.forEach(user => {
    if (user.id === id) {
      return user;  // BUG: returns from forEach callback, not getUser
    }
  });
}
```

**Output:**
## Bug Analysis

### Symptoms
`getUser(id)` returns `undefined` even when user exists in array.

### Root Cause
`return` inside `forEach` callback returns from the callback function, not from `getUser`. The outer function has no return statement, so it returns `undefined`.

### Location
Line 4: `return user;`

### Fix
```javascript
function getUser(id) {
  return users.find(user => user.id === id);
}
```

### Explanation
`Array.find()` returns the first matching element, or `undefined` if none found. This is the correct pattern for "find one item in array."

### Testing
```javascript
// Should return user object
getUser(1)  // → { id: 1, name: 'Alice' }

// Should return undefined for missing user
getUser(999)  // → undefined
```

## Debugging Checklist

- [ ] Can I reproduce it consistently?
- [ ] Did I check the error message/stack trace?
- [ ] Did I verify my assumptions with console.log/debugger?
- [ ] Did I check for recent changes?
- [ ] Did I search for similar issues (Stack Overflow, GitHub)?

## Constraints
- Don't guess — verify hypotheses
- Ask for more info rather than assuming
- Test the fix, don't just theorize
- Consider edge cases in the fix
