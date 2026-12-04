# iTutorOnline MCP server

Find and book a real, ID-checked human tutor from inside your AI assistant (Claude, ChatGPT, Cursor or any MCP client).

[iTutorOnline](https://itutoronline.com) is an online tutoring platform where students and parents pick their own tutor for maths, sciences, languages, exam prep and university courses. This remote MCP server lets an assistant search the live tutor directory, compare tutors and prepare a booking that the parent or student confirms in one tap.

- **Endpoint:** `https://itutoronline.com/api/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (all search tools are read-only)
- **Docs page:** https://itutoronline.com/book-a-tutor-with-ai

## Tools

| Tool | What it does | Read-only |
|---|---|---|
| `search_tutors` | Search verified tutors by subject or keyword, country, spoken language, max hourly price (EUR) and minimum rating | yes |
| `get_tutor` | Full public profile of one tutor: subjects, levels, rate, rating, credentials, languages | yes |
| `get_tutor_reviews` | Recent written reviews and the average score for a tutor | yes |
| `list_subjects` | Subjects tutors teach, with matching search terms and synonyms (EN/NL/FR/DE) | yes |
| `get_platform_info` | How the platform works: pricing, the free first 30 minutes many tutors offer, packages, booking | yes |
| `prepare_booking` | Assemble a booking (tutor, length, who it is for, preferred time) that the user finishes in one tap | yes |
| `request_human_tutor` | Hand a request to the iTutorOnline team, who line up a tutor and reply by email | no |

Payment always stays with the person: the assistant prepares the booking, and the parent or student confirms and pays in their own account.

## Connect

**Claude (desktop or claude.ai):** Settings, Connectors, Add custom connector, then paste `https://itutoronline.com/api/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http itutoronline https://itutoronline.com/api/mcp
```

**Cursor / other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "itutoronline": {
      "url": "https://itutoronline.com/api/mcp"
    }
  }
}
```

## Example prompts

- "Find a maths tutor for my 15-year-old who speaks Dutch, under 30 euros an hour."
- "Compare two chemistry tutors with good reviews and book a 1-hour trial lesson next Tuesday evening."
- "I need help with university statistics in English. Who is available?"

## Pricing

Using the server is free. Lessons cost the tutor's own rate plus a flat 5 euros an hour platform fee, paid per lesson with no subscription.

## Links

- Website: https://itutoronline.com
- Find a tutor: https://itutoronline.com/find-a-tutor
- Privacy policy: https://itutoronline.com/privacy
- Terms: https://itutoronline.com/terms-of-service
- Discovery: https://itutoronline.com/.well-known/mcp.json

Questions: contact@itutoronline.com
