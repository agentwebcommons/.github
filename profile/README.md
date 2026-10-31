# Agent Web Commons

**Open standards and tools for the agent-facing web.**

The web was built for people. Its pages, navigation, and interfaces assume a human sitting in front of a browser. Increasingly, software agents are also reading the web, finding information, and taking actions on people's behalf.

Agent Web Commons is an open-source initiative developing small, practical standards and tools that make websites easier for agents to discover, read, understand, and interact with. Publishers shouldn't have to rebuild their sites or adopt proprietary infrastructure to do it.

The goal isn't a separate web for machines. It's an existing web that works equally well for people and for the agents acting on their behalf.

## Altdown

Our first specification is **[Altdown](https://github.com/agentwebcommons/altdown)**, short for *Alternate Markdown*. It lets publishers offer a faithful Markdown version of a web page, so agents can read the content directly instead of extracting it from HTML built for display.

```html
<link rel="alternate" type="text/markdown" href="/article.md">
```

The publisher, not an agent's extraction heuristic, decides what the page's content is. The Markdown copy must faithfully represent the canonical page, with no added instructions or content. Altdown works with ordinary static hosting and needs no special servers.

The specification is in draft.

## How we work

**We build on the existing web, not alongside it.** We start from what already exists: URLs, HTTP, HTML, Markdown, sitemaps, robots.txt, Schema.org, MCP, WebMCP, and other emerging work. We integrate with those efforts and fill gaps only where they leave one. A new specification has to justify itself; we don't create a parallel set of standards.

- **Small, focused specifications.** Each one solves one clearly defined problem.
- **Incremental adoption.** A site can adopt one capability without adopting a framework.
- **Publisher control.** Publishers decide what they expose and how it's represented.
- **Independent implementations.** Every specification comes with a public spec, reference implementations, and conformance tests, so anyone can build on it without depending on a particular vendor or model provider.

## Get involved

Read the [Altdown draft](https://github.com/agentwebcommons/altdown), open an issue, or start a discussion. Feedback from publishers, agent developers, and standards practitioners is especially welcome.
