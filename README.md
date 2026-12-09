# Rapport Card

Public-source people research for the people you're about to meet or interview with. Enter a name and one detail. Rapport Card searches the public web, checks every result against the person's confirmed identity, reads the relevant pages, and writes a cited briefing.

**Live site:** https://chaoswrangler.github.io/rapportcard/

## Two modes

- **Get to know someone.** A human-connection backgrounder: field card, who they are beyond the job title, five ways to connect, what to say, and where it could go wrong.
- **Prep for an interview.** Add their company, the role, an optional job posting link or description, and your background. You get the role decoded, how to position yourself, business signals about the company, likely interview themes, and questions to ask.

Both include a character card: a collectible action figure of how the person seems to see themselves, built from their own words.

## How it works

Everything runs in the visitor's browser.

**No key:** Rapport Card searches about 30 free public sources straight from the browser in three rounds: by name (Wikidata, GitHub, Stack Overflow, Hacker News, OpenAlex, DBLP, Semantic Scholar, ORCID, Crossref, Europe PMC, Zenodo, arXiv, Google Books, Open Library, Internet Archive, PeerTube, Apple Podcasts, Bluesky, Mastodon, Wikipedia, DuckDuckGo, GDELT news); plus IETF Datatracker, NSF and NIH awards, UKRI, DataCite, Figshare, OpenReview, ClinicalTrials.gov investigators, the Library of Congress and GitLab, with institution aliases from the Research Organization Registry; optionally general web search through your own SearXNG instance; then accounts and websites the person links to themselves (GitHub profile README and organizations, PyPI, a page list of their site from the Wayback Machine index, Keybase proofs, Dev.to, Hashnode, Hugging Face, npm, crates.io, Hacker News profile, their website via the Internet Archive, Stack Exchange communities); then, for interviews, the company (Wikidata, Wikipedia, open jobs on Greenhouse, Lever, Ashby, SmartRecruiters, Recruitee and Workable, GLEIF legal entity, USAspending federal contracts, ProPublica nonprofit filings, SEC filings, GitHub organization, Hacker News, news). It keeps results that match the name and the detail given, writes a source digest, and builds a full research prompt to run in Claude, ChatGPT, Gemini, Perplexity or Microsoft Copilot. Sources that block browser requests are skipped.

**With a key**, for the full briefing, each visitor picks a provider in **Settings** and adds their own API key:

- **Claude** (Anthropic): key sent only to `api.anthropic.com`. Uses Claude's built-in web search and web fetch tools. Web search must be enabled for the organization in the Claude Console.
- **Gemini**: key sent only to `generativelanguage.googleapis.com`. Uses Google Search grounding to find pages and the URL context tool to read them.
- **OpenAI**: key sent only to `api.openai.com`. Uses the Responses API with OpenAI's hosted web search, which also opens pages. Page text comes back close to the original rather than word for word.

There's no third-party search service and no server. Model names for each provider can be changed in Settings.

- Get a key at console.anthropic.com. Web search must be enabled for your organization in the Claude Console.
- Runs are billed to the visitor's own Anthropic account. Most of the cost is web searches and page reads.
- Cases are saved in the browser. Use **Case → Export** to keep a copy.

## What it will and won't do

It reads public, attributable material: talks, writing, projects, interviews, community involvement, company news, and social accounts the person has publicly linked to themselves. Profile photos come only from those confirmed accounts (GitHub, Bluesky, Mastodon) and Wikidata, so you can recognize the person when you meet.

It will not search for or record family members, home or location, contact details, finances, health, religion, politics, or accounts the person hasn't linked to their name. People-search, data-broker, breach and records sites are blocked in code. It stops when someone has no public professional presence.

## Deploying

1. Create a public repository named `rapportcard`.
2. Upload `index.html`, `.nojekyll`, `README.md` and the `assets` folder.
3. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. The site appears at `https://<your-username>.github.io/rapportcard/` within a minute or two.

If you use a different repository name or username, update the `canonical`, `og:url`, `og:image` and `twitter:image` addresses near the top of `index.html` so link previews work.

---

Built from public information. Treat it as a starting point for real conversation, not a verdict about a person.

## What the free search leaves out on purpose

Rapport Card is for getting to know someone you're about to meet, not for locating a person. It never searches by town or home area, and never uses race results, fundraiser pages, license lookups, court, property or voter records, people-search sites or anything keyed to an email address.

## Three ways to run it

- **Getting to know them:** who someone is, how to connect, what to say and what to avoid.
- **Interviewing with them:** the role decoded, how to position yourself, business signals and questions to ask.
- **Checking my own exposure:** run on yourself. Shows which approach patterns your public footprint makes believable (fake recruiters, speaking or podcast invites, research collaborators, affinity contacts and others), the specific personas to be especially vigilant around and why, the warning signs, verification habits, and what to tighten. It requires confirming the search is about you, and it describes patterns, never scripts for approaching someone.
