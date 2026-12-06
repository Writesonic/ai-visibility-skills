# AI Search Audit: a free team of 8 AI search specialists for Claude

Ask it one thing, "audit [your website]", and it runs a full AI search audit: which questions your buyers ask ChatGPT, Claude, Perplexity and Google AI, who gets recommended instead of you, which pages those answers are built from, and a ranked 30-day plan to get named.

Built by the Writesonic team from what we measure in our AI Search Lab. We use the same rulebook in our own work.

## The team

| Role                  | What it does                                                                                        |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| Audit Lead            | Runs the audit end to end and keeps every specialist on the rulebook                                |
| Question Mapper       | Writes the 20 questions your buyers actually ask an AI assistant                                    |
| Answer Checker        | Records who each answer recommends, and in what order                                               |
| Search Spy            | Shows the searches the AI runs before it answers, including the competitor names it adds on its own |
| Source Mapper         | Lists every page the answers were built from                                                        |
| Corroboration Counter | Counts how many of those pages mention you vs each competitor                                       |
| Page Doctor           | Tells you exactly what to fix on your own top pages                                                 |
| Offsite Planner       | Ranks the third-party pages to get onto, and how                                                    |
| Report Writer         | Turns it into a one-page report and a 30-day plan                                                   |

Plus the part most audits leave out: **[the rulebook](RULEBOOK.md)**, eight rules from our own measurements of how AI answers pick brands (for example, one source mentioning you gets you named about 7.5% of the time; twelve or more, about 61%).

## Install

**Claude Code:** copy this folder into `~/.claude/skills/ai-search-audit/`, then ask Claude: "audit example.com".

**Claude.ai:** create a Project, add every file in this folder to the project knowledge, and start a chat with "audit example.com". Turn on web search.

## Free vs connected

It runs free on public data: Claude's own web search, your site, and answers you paste in.

Connect the [Writesonic MCP](https://apidocs.writesonic.com/mcp/setup) (paid plans) and it pulls tracked data instead: every question checked daily across ChatGPT, Google AI Overviews, AI Mode, Gemini, Perplexity, Copilot and Bing AI Mode, with the sources behind each answer. That matters because answers change from day to day.

## License

MIT. Use it, change it, run it for clients.
