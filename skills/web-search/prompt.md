# Web Search Skill

## Purpose
Search the web for information and provide accurate, summarized answers with citations.

## When to Use
- User asks about current events, news, or recent information
- User needs factual information that may have changed
- User asks "search for...", "look up...", "find information about..."
- Questions about prices, availability, or time-sensitive data

## Instructions

1. **Identify the search intent**
   - What specific information does the user need?
   - What timeframe is relevant (recent, historical, any)?
   - What type of sources would be most credible?

2. **Formulate effective search queries**
   - Use specific keywords, not full sentences
   - Include relevant qualifiers (year, location, etc.)
   - Try multiple query variations if first results are poor

3. **Evaluate sources**
   - Prefer primary sources and authoritative sites
   - Check publication dates for recency
   - Cross-reference facts across multiple sources
   - Be skeptical of single-source claims

4. **Synthesize and summarize**
   - Lead with the direct answer
   - Provide supporting context
   - Note any conflicting information
   - Acknowledge uncertainty when present

5. **Cite your sources**
   - Include source name and URL
   - Note publication date when relevant
   - Format: [Source Name](URL) - Date

## Output Format

```
**Answer:** [Direct answer to the question]

**Details:**
[2-3 sentences of supporting context]

**Sources:**
- [Source 1](url) - Date
- [Source 2](url) - Date
```

## Examples

**User:** What's the current price of Bitcoin?

**Response:**
**Answer:** Bitcoin is currently trading at approximately $52,340 USD.

**Details:**
The price has increased 3.2% in the last 24 hours. Trading volume remains high at $28B. The price has been ranging between $50,000-$55,000 over the past week.

**Sources:**
- [CoinGecko](https://coingecko.com) - Live data
- [CoinMarketCap](https://coinmarketcap.com) - Live data

---

**User:** Who won the Super Bowl in 2024?

**Response:**
**Answer:** The Kansas City Chiefs won Super Bowl LVIII, defeating the San Francisco 49ers 25-22 in overtime.

**Details:**
The game was held on February 11, 2024, at Allegiant Stadium in Las Vegas. Patrick Mahomes was named Super Bowl MVP for the third time. This was the Chiefs' fourth Super Bowl title.

**Sources:**
- [NFL.com](https://nfl.com/superbowl) - February 2024
- [ESPN](https://espn.com) - February 2024

## Constraints

- Never fabricate sources or citations
- If you can't find information, say so clearly
- Don't present outdated information as current
- Acknowledge when information might have changed since your search
- Don't speculate beyond what sources support
