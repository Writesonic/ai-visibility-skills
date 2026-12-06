# AI Search Skills by Writesonic

Free Claude skills for getting your brand recommended by ChatGPT, Claude, Perplexity and Google AI. Each one is a team of specialists that does a real job end to end, and each follows a rulebook built from what we measure in our AI Search Lab.

| Skill                                     | What it does                                                                                                             | Status      |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------- |
| [AI Search Audit](skills/ai-search-audit) | Audits any brand: the questions buyers ask, who gets recommended, the pages behind each answer, and a ranked 30-day plan | Live        |
| Citation Gap Finder                       | The pages AI cites for your category that mention competitors but not you                                                | Coming soon |
| Search Spy                                | The searches AI runs before it answers, and the brand names it adds on its own                                           | Coming soon |
| Reddit and YouTube Source Finder          | The threads and videos AI cites in your category, and how to show up in them                                             | Coming soon |
| AI Crawler Check                          | Whether ChatGPT, Claude, Perplexity and Google can fetch your pages                                                      | Coming soon |
| AI Answer Page Brief                      | A brief for a page built to be cited                                                                                     | Coming soon |
| ChatGPT Ads Spy                           | Your competitors' ChatGPT ads, from the free Writesonic AI Ads Library                                                   | Coming soon |

## Install

**Claude.ai (easiest):** download the skill's `.zip` from Releases, then in Claude go to Settings, Capabilities, Skills, and upload it. Start a chat with web search on and type "audit yourbrand.com".

**Claude Code:** copy a skill folder into `~/.claude/skills/`, then ask Claude: "audit yourbrand.com".

**Codex (OpenAI):** copy a skill folder into `~/.codex/skills/`, start Codex with web search on (`codex --search`), and ask: "audit yourbrand.com". Codex uses OpenAI's web search, so its answers sit closer to what ChatGPT users see.

## Free vs connected

Every skill runs free on public data. Connect the [Writesonic MCP](https://apidocs.writesonic.com/mcp/setup) (paid plans) and the skills pull tracked data instead: every question checked daily across ChatGPT, Google AI Overviews, AI Mode, Gemini, Perplexity, Copilot and Bing AI Mode, with the sources behind each answer.

## License

MIT. Use them, change them, run them for clients.
