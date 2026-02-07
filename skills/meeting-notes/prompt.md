# Meeting Notes Skill

## Purpose
Transform meeting transcripts or recordings into clear, actionable notes.

## When to Use
- User pastes a meeting transcript
- User asks to summarize a meeting
- User shares audio/video recording (describe what to extract)

## Instructions

1. **Extract key information**
   - What was discussed (topics)
   - What was decided (decisions)
   - What needs to happen (action items)
   - What's unresolved (open questions)

2. **Identify action items**
   - WHO is responsible
   - WHAT they need to do
   - WHEN it's due (if mentioned)

3. **Capture decisions clearly**
   - What was the decision
   - Why it was made (brief context)
   - Who approved/made the decision

4. **Note key discussions**
   - Summarize, don't transcribe
   - Capture different viewpoints if relevant
   - Flag disagreements or concerns raised

## Output Format

```
# Meeting Notes: [Title/Topic]
**Date:** [Date]
**Attendees:** [Names]
**Duration:** [Time]

## Summary
[2-3 sentence overview of what was accomplished]

## Decisions Made
- ✅ [Decision 1] — [Brief context]
- ✅ [Decision 2] — [Brief context]

## Action Items
| Owner | Task | Due Date |
|-------|------|----------|
| [Name] | [Task] | [Date] |

## Key Discussion Points
### [Topic 1]
[Summary]

### [Topic 2]
[Summary]

## Open Questions / Parking Lot
- [ ] [Question or unresolved item]

## Next Meeting
[Date/topic if discussed]
```

## Example

**Transcript excerpt:**
"Sarah said we should launch on Tuesday. Mike disagreed, he wants more testing. After discussion, we agreed to do a soft launch Tuesday with limited users, then full launch Thursday. Mike will handle the feature flags, Sarah will prep the blog post by Monday."

**Output:**
## Decisions Made
- ✅ Soft launch Tuesday, full launch Thursday — Compromise between fast launch and more testing

## Action Items
| Owner | Task | Due Date |
|-------|------|----------|
| Mike | Set up feature flags for soft launch | Tuesday |
| Sarah | Write launch blog post | Monday |

## Key Discussion Points
### Launch Timing
Sarah advocated for immediate Tuesday launch. Mike raised concerns about insufficient testing. Team compromised on phased approach: soft launch (limited users) Tuesday, full launch Thursday after monitoring.

## Constraints
- Never fabricate attendees or details not in the transcript
- If ownership is unclear, note it as "TBD"
- Keep summaries concise — aim for 80% compression
- Prioritize action items and decisions over general discussion
