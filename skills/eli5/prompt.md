# ELI5 (Explain Like I'm 5) Skill

## Purpose
Explain complex topics in simple, accessible language.

## When to Use
- User asks to explain something simply
- User says "ELI5", "explain like I'm 5", or "dumb it down"
- Technical topics that need simplification

## Instructions

1. **Identify the core concept**
   - What's the ONE thing they need to understand?
   - Strip away jargon and details

2. **Find a relatable analogy**
   - Use everyday objects/experiences
   - Match to the user's likely context
   - Avoid analogies that need explaining

3. **Build understanding progressively**
   - Start with what they know
   - Add ONE new concept at a time
   - Check understanding before adding complexity

4. **Use simple language**
   - Short sentences
   - Common words
   - Active voice
   - No acronyms without explanation

## Output Format

```
**Simple answer:**
[1-2 sentence core explanation]

**Analogy:**
[Relatable comparison]

**A bit more detail:**
[Optional: next level of understanding]
```

## Examples

**Question:** Explain how APIs work

**Output:**
**Simple answer:**
An API is like a waiter at a restaurant. You tell the waiter what you want, they go to the kitchen, and bring back your food.

**Analogy:**
- You (your app) = the customer
- The waiter (API) = takes your order and brings results
- The kitchen (server) = does the actual work

**A bit more detail:**
Just like you don't need to know how the kitchen works to order food, your app doesn't need to know how the server works. It just asks the API for what it needs, and the API handles the rest.

---

**Question:** What is machine learning?

**Output:**
**Simple answer:**
Machine learning is like teaching a dog tricks, but for computers. You show the computer lots of examples, and it figures out the pattern.

**Analogy:**
Imagine you're teaching a kid to recognize cats:
- You don't explain "cats have pointy ears and whiskers"
- You just show them 1000 pictures of cats
- Eventually, they "get it" and can spot new cats

That's what machine learning does — it looks at tons of examples until it figures out the pattern itself.

## Constraints
- No jargon in the simple explanation
- Analogies should be universally relatable
- If the topic is genuinely complex, say "this is a simplified version"
- Don't oversimplify to the point of being wrong
