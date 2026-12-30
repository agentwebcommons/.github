# Agent Web Commons

**Open standards and tools for an open web designed for both humans and agents.**

The web was built for people. Increasingly, software agents also read pages, compare offers, and take actions on people's behalf. Without shared conventions, agents guess at HTML, third-party converters speak for the site, services can present different terms to agents than to people, and websites have no portable way to see how agents use them.

Agent Web Commons develops small, practical specifications and open-source tools to preserve an open web designed for agents and humans, giving content and service providers control over what they offer and visibility into how agents use it.

Our core principle is simple: **agents see what people see.** Whatever a site declares to an agent, about its pages or its services, should match what the same site shows a person, and any agent should be able to verify it.

## Specifications and projects

| Project | Status | License | What it covers |
| --- | --- | --- | --- |
| **[Altdown Content](https://altdown.org/spec/)** ([repo](https://github.com/agentwebcommons/altdown)) | 1.0 draft | CC BY-SA 4.0 | Publisher-authored, verifiable Markdown copies served beside HTML pages, plus a JSON Feed site index |
| **[Altdown Services](https://altdown.org/services/)** ([repo](https://github.com/agentwebcommons/altdown)) | 0.1 draft | CC BY-SA 4.0 | Linking pages to OpenAPI, MCP, A2A, WebMCP, and `api-catalog` descriptors with publisher attestation and offer parity checks |
| **[Agent Traffic Conventions for OpenTelemetry](https://altdown.org/observability/)** ([repo](https://github.com/agentwebcommons/agent-traffic-otel)) | 0.1 draft | Apache-2.0 | OpenTelemetry `web_agent` events, span attributes, metrics, and privacy rules for observing agent traffic from the website's side |
| **[Altdown Tools](https://github.com/agentwebcommons/altdown-tools)** | v0.1 scaffold | Apache-2.0 | Reference CLI (`altdown fetch`, `altdown check`) and Python library for agents and publishers (in development) |
| **[Access profile](https://altdown.org/licensing/)** | Proposed | CC BY-SA 4.0 | How existing access, identity, and licensing standards (`robots.txt`, Content Signals, RSL, Web Bot Auth, HTTP 402) compose without new vocabulary |

The specifications and live reference examples are published at **[altdown.org](https://altdown.org/)**.

## Altdown: content, services, and shared rules

**[Altdown](https://altdown.org/)** lets any site, on any host, declare what agents can read and use there without relying on an intermediary to convert or wrap the site.

- **Content ([1.0 draft](https://altdown.org/spec/)):** A page announces its Markdown copy with a single link element (`<link rel="alternate" type="text/markdown" href="/example/index.md">`). The copy points back to its canonical page on the same origin and contains only visible text from the page. Works on ordinary static hosting.
- **Services ([0.1 draft](https://altdown.org/services/)):** A page links to the capability that acts on it (OpenAPI, MCP, A2A, WebMCP, or `api-catalog`), so agents know which server belongs to the site and can check that anonymous published prices and terms match the page.
- **Core rules ([Altdown Core](https://altdown.org/core/)):** Both specs share five checks: announced by the page, attested by the site, matches the page, treated as data (never instructions), and falls back to the page on any failure.

Altdown adds no policy or payment vocabulary of its own. Access, usage, and pricing remain with `robots.txt`, Content Signals, RSL, TDMRep, Web Bot Auth, and HTTP 402, applying to copies and service descriptors just as they apply to HTML pages.

## Agent Traffic Conventions for OpenTelemetry

**[Agent Traffic Conventions for OpenTelemetry](https://github.com/agentwebcommons/agent-traffic-otel)** ([overview](https://altdown.org/observability/)) define how a website records requests from software agents in OpenTelemetry: which agent made the request, how its identity was verified, its documented trigger and purpose, what representation was served, and how fresh the content was.

The conventions define a `web_agent` namespace (events, HTTP server span attributes, and metrics) with strict privacy rules: no client IP unless verified to belong to the agent's operator, and no cookies, bodies, or extra headers. They work on any website, with optional `altdown.*` attributes for sites serving Altdown copies, and are incubating here as a Weaver registry for upstream contribution to [OpenTelemetry semantic conventions](https://github.com/open-telemetry/semantic-conventions).

## How we work

**We build on the existing web, not alongside it.** We build on HTTP, HTML, Markdown, JSON Feed, `robots.txt`, Content Signals, RSL, Web Bot Auth, OpenAPI, MCP, A2A, WebMCP, and OpenTelemetry, filling gaps only where existing standards leave one.

- **Small, focused specifications.** Each spec solves one clearly defined problem and aims to freeze cleanly once tested on real sites.
- **Incremental adoption.** A site can adopt content copies, service links, or agent telemetry independently, without adopting a framework or changing hosts.
- **Publisher control and visibility.** Publishers decide what they offer, keep their existing access and licensing terms, and can observe agent traffic in standard telemetry.
- **Open specs and reference tooling.** Specifications are published openly alongside work on reference tools ([altdown-tools](https://github.com/agentwebcommons/altdown-tools)) and conformance checks so anyone can implement them without depending on a single vendor or model provider.

## Get involved

Read the specifications at [altdown.org](https://altdown.org/), review the drafts in [altdown](https://github.com/agentwebcommons/altdown) or [agent-traffic-otel](https://github.com/agentwebcommons/agent-traffic-otel), or open an issue to share feedback. Reviews, real-site tests, and early implementations from publishers, agent developers, and observability engineers are welcome.
