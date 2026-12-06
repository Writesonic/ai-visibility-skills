# AI Visibility Skills

Free skills that audit how ChatGPT, Claude, Perplexity and Google AI see your brand. GEO, AEO and AI SEO, built by Writesonic.

![AI Search Audit walkthrough](assets/walkthrough.gif)

The first skill is **AI Search Audit**. Type `audit yourbrand.com` and give it about 3 to 10 minutes.

## The team

![The team](assets/team.png)

| Specialist | What they do |
| --- | --- |
| Question Mapper | Finds 20 questions buyers ask AI. |
| Answer Checker | Lists who each answer recommends, in order. |
| Search Spy | Finds the searches the AI runs before answering, including brand names it adds on its own. |
| Source Mapper | Lists every page the answers came from. |
| Corroboration Counter | Counts how many of those pages mention you and how many mention each competitor. |
| Page Doctor | Checks crawler access, the first 60 words, and missing wording on your top pages. |
| Offsite Planner | Ranks the third-party pages to get onto and explains how to get mentioned. |
| Report Writer | Writes a one-page report and a 30-day plan. |

![The report](assets/report.png)

## What it found for Bansi

On 6 Dec 2026, I ran the audit on Bansi, my AI astrology side project. Claude named Bansi in 0 of 30 answers (20 buyer questions, the top 5 run three times) and mostly answered from memory.

OpenAI's search named it in 5 of 18 answers and ranked it first twice. Same brand, same day, two very different answers.

![Two engines, two answers](assets/bansi-two-engines.png)

The audit also found an unfilled placeholder in `llms.txt`, three horoscope URLs returning 404, and a press release that called a live product "planned".

## Install

I'd run it in ChatGPT Work mode or Claude Cowork with web search on and thinking set to Medium or higher.

### ChatGPT

1. Download `ai-search-audit.zip` from [Releases](https://github.com/Writesonic/ai-visibility-skills/releases).
2. In ChatGPT, go to **Skills → Add → Upload from your computer** and choose the ZIP.
3. In Work mode, type `audit yourbrand.com`.

Admins on Team or Enterprise may need to allow skill uploads.

![Install in ChatGPT](assets/chatgpt-install.png)

![Running the audit in ChatGPT Work](assets/chatgpt-run.png)

### Claude on the web, desktop, or Cowork

1. In **Settings → Capabilities**, turn on **Create and edit files** to enable code execution.
2. Go to **Plugins** or **Customize → Skills**, choose **Add → Upload**, and select `ai-search-audit.zip`.
3. Type `audit yourbrand.com`.

The skill works on Claude Free. Cowork needs a paid plan.

### Claude Code and Codex

- **Claude Code**: Copy `skills/ai-search-audit` into `~/.claude/skills/`.
- **Codex**: Copy `skills/ai-search-audit` into `~/.codex/skills/` and start with `codex --search`.

Then type `audit yourbrand.com`.

## Free vs. connected

| What you get | Free | With Writesonic MCP |
| --- | :---: | :---: |
| 20 buyer questions | ✅ | ✅ |
| Answers from the AI you run it in | ✅ | ✅ |
| Daily tracking of answers from ChatGPT, Google AI Overviews, AI Mode, Gemini, Perplexity, and Copilot | ❌ | ✅ |
| Fan-out searches for ChatGPT | ❌ | ✅ |
| History and trends | ❌ | ✅ |
| Action Center recommendations | ❌ | ✅ |

[Connect Writesonic MCP](https://writesonic.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=ai-visibility-skills)

## Limits

The free audit runs one pass at one moment, with no schedule or history. If you run it in Claude, you get a paste pack to run separately in ChatGPT and Google AI.

You publish the fixes yourself.

## The rulebook

In Nov 2026, we looked at 7,843 ChatGPT answers across 12 companies. ChatGPT named a brand 7.5% of the time when one listed source mentioned it and 61% of the time when 12 or more listed sources mentioned it.

Bigger brands appear on more sources. [Read the 8 rules from Writesonic's AI Search Lab](skills/ai-search-audit/RULEBOOK.md).

## Coming soon

We'll release one skill a week.

- Citation Gap Finder
- Search Spy (standalone)
- Reddit and YouTube Source Finder
- AI Crawler Check
- AI Answer Page Brief
- ChatGPT Ads Spy

## License

MIT. [Built by Writesonic](https://writesonic.com/?utm_source=github&utm_medium=readme&utm_campaign=ai-visibility-skills).

Share feedback in [GitHub Issues](https://github.com/Writesonic/ai-visibility-skills/issues).
