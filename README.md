# PodPast

[![tomdoeswork/podpast-connector-docs MCP server](https://glama.ai/mcp/servers/tomdoeswork/podpast-connector-docs/badges/score.svg)](https://glama.ai/mcp/servers/tomdoeswork/podpast-connector-docs)

PodPast is a hosted connector for Claude and Claude Code. Add the podcasts and YouTube channels you follow, and Claude can answer a question across all of them at once. Each claim in the answer points to the episode and timestamp it came from. There is nothing to install.

Other tools fetch a video. PodPast remembers every show you follow. A transcript tool hands Claude one video for one chat. PodPast keeps a library of your podcasts and YouTube channels, and one question searches all of it.

**Homepage:** https://podpast.ai
**Examples:** https://podpast.ai/examples
**Live demo (no signup):** https://podpast.ai/demo
**Works with:** Claude (web, desktop, mobile) and Claude Code
**Transport:** Streamable HTTP (remote, hosted)
**Connector URL:** `https://api.podpast.ai/mcp`
**Auth:** OAuth (sign in with your PodPast account)
**MCP registry name:** `io.github.tomdoeswork/podpast`

## What it does

- Add a podcast or YouTube channel by name or URL.
- Ask one question and search every episode in your library, across several shows at once.
- Get an answer with numbered sources that link to the episode and timestamp.
- New episodes of the podcasts you follow are checked every day. Add a YouTube channel again to pull in its newer videos.

## Install

**Claude**

1. Create a free account at https://podpast.ai/login.
2. In Claude, open Customize, then Connectors, then Add custom connector.
3. Paste `https://api.podpast.ai/mcp` and sign in with your PodPast account.

**Claude Code (plugin)**

```
/plugin install podpast --marketplace tomdoeswork/podpast-connector-docs
```

On Claude Code versions before 2.1.275, add the marketplace first:

```
/plugin marketplace add tomdoeswork/podpast-connector-docs
/plugin install podpast@podpast
```

The plugin adds the PodPast server and a short skill that tells Claude which PodPast tool fits a question. Run `/mcp` and sign in with your PodPast account.

**Claude Code (server only)**

```
claude mcp add --transport http podpast https://api.podpast.ai/mcp
```

Then run `/mcp` in Claude Code and sign in.

## Tools

These only look things up:

- `search_podcasts` - Find a podcast by name.
- `analyze_podcast` - Check how many episodes are available for a show before adding it.
- `ask_pod` - Ask a question across the shows you follow and get a cited answer. A separate AI model, a Claude model run by Anthropic, writes the answer.
- `search_pod` - Search your Pod and get ranked transcript passages with timestamps.
- `get_pod_info` - See what is in your Pod.
- `get_episode_excerpts` - Get short timestamped excerpts from one episode or video, with a link to the original. It never returns the complete transcript.
- `check_pod_credits` - Check your transcription-minute balance.

These change something:

- `add_to_pod` - Adds a podcast, a YouTube channel or a video to your Pod. If you choose paid transcription, it uses your transcription minutes.
- `refresh_pod` - Checks a podcast for new episodes and adds them.
- `retry_podcast` - Retries a show, or one episode by title, that failed to process. If you choose paid transcription, it uses your transcription minutes.
- `reset_episode` - Deletes the stored transcript of one episode or video and fetches it again from the source. Transcripts are stored once for everyone who follows the show, so it is briefly unavailable to all of them.

No tool can take a payment, send a message, publish anything or change who has access to your account. Plans and transcription minutes are sold only on podpast.ai.

## AI services PodPast uses

- **Anthropic writes the `ask_pod` answer.** PodPast sends your question and the matching transcript passages to Anthropic's API. A Claude model run by Anthropic writes the cited answer there, separately from the Claude you are chatting with, and PodPast returns it to your chat.
- **OpenAI powers the search.** PodPast sends your question or search text to OpenAI's API, which turns it into numbers used to find matching passages. OpenAI does not write any part of the answer.
- **Deepgram transcribes audio.** This happens only when you choose paid transcription for a podcast episode that has no free transcript.

Privacy policy: https://podpast.ai/privacy

## Pricing

- **Free, $0, no card:** 2 podcasts, the last 25 episodes of each, 30 questions a month, up to 50 YouTube videos.
- **Pro, $12 a month or $108 a year:** 25 podcasts, the last 200 episodes of each, 400 questions a month, 100 transcription minutes a month.
- **Transcription packs:** 1,000 minutes for $10 or 3,000 minutes for $30, for episodes with no published transcript. Minutes do not expire.

Paid checkout is United States only. Details: https://podpast.ai/pricing

## Support

support@podpast.ai
