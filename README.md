# Rapport Card

[![version](https://img.shields.io/badge/version-v2.0.0-2f6fd6)](#version-history) [![built](https://img.shields.io/badge/built-2026--12--10-555)](#version-history) [![live](https://img.shields.io/website?url=https%3A%2F%2Fchaoswrangler.github.io%2Frapportcard%2F&label=live&up_message=online&down_message=offline)](https://chaoswrangler.github.io/rapportcard/)

Public-source people research for the people you're about to meet or interview with, and for checking your own public footprint. Enter a name and one detail. Rapport Card searches the public web, checks every result against the person's confirmed identity, reads the relevant pages, and writes a briefing where every claim links to its source.

**Live site:** https://chaoswrangler.github.io/rapportcard/

Everything runs in the visitor's browser. There's no server and no third-party search service.

![Rapport Card start screen with the contact scope and the name and detail boxes](assets/screens/start.png)

Screenshots use sample data for Miles Dyson of Cyberdyne Systems, a fictional character.

## Quick start

1. Type the person's **full name** in the first box, and **one detail** in the second box (their company, role, or where you met). Keep them separate: the detail is what tells apart people who share a name.
2. Pick what it's for (see the three ways below).
3. Press **Run**. With an API key the run takes a few minutes and shows a cost estimate first. Without a key it searches about 50 free sources and gives you a prompt to finish the research in your own AI chat.
4. Read the result in the **Dossier** tab. **Brief** shows the essentials, **Full** shows every section.

Example input:

```
Their full name:      Miles Dyson
One detail about them: Cyberdyne Systems, met at RSAC
```

Not this, which puts the detail in the name box (Rapport Card offers to move it for you):

```
Their full name:      Miles Dyson, Director of Special Projects at Cyberdyne
```

![The name box flags extra details and offers to move them to the detail box](assets/screens/name-split.png)

## Three ways to run it

### Getting to know them

For someone you're about to meet. You get a field card, who they are beyond the job title, how they come across, five ways to connect, what to say, and where it could go wrong, plus a **character card**: a collectible chrome-cyborg action figure of how they seem to see themselves, built from their own words. Its pose, helmet, build and glow colors change with each person. The card is made on every run: with an API key it's written from the person's own words; without one you get a quick card built from the free sources, with a button to write it with AI later. Imported briefings get a card too.

Example field card:

```
## Field card
- **Who they are:** Director of Special Projects at Cyberdyne Systems, who talks publicly about neural net processors and mentors young engineers [E3]
- **How they come across:** earnest, precise, proud of his team's breakthroughs [E1][E4]
- **Best opener:** ask what first got him into processor design (approach 2)
- **Listen for:** stories about the breakthroughs his team is proudest of
- **Avoid:** doomsday jokes about AI; he's said he's heard them all [E5]
```

![Field card for Miles Dyson](assets/screens/field-card.png)

![Character card: The Patient Inventor](assets/screens/character-card.png)

### Interviewing with them

Add the role, and optionally a job posting link or description and your own background. Besides the person, the run researches the company, its market and the role itself:

- **Company snapshot:** what the company does, size and stage, momentum (growing, steady, cutting or pivoting), where the team behind the role fits, the biggest recent change.
- **Role decoded:** real must-haves, hidden priorities, what success looks like at 6 and 12 months.
- **How to position yourself:** your lead narrative, proof points mapped to the role, gaps and how to frame them.
- **Business signals:** earnings themes, launches, deals, reorgs, leadership moves, news about the team.
- **Market and industry context:** competitors, industry and regulatory shifts, how this kind of role is changing.
- **How they're seen:** what press, analysts, customers and employees say, and where that differs from how the company describes itself.
- **Things to weigh:** open questions or risks for you as a candidate, each with what to find out and how to ask.
- **Likely themes they'll probe** and **questions to ask**, each built on something in the briefing.

Example "Things to weigh" item:

```
- **The detection team was reorganized in September** [E12]
  - **What to find out:** whether this role's scope changed with it
  - **How to ask:** "How has the team's charter shifted since the September changes?"
```

![Interview briefing with the company snapshot, market context and things to weigh](assets/screens/interview.png)

### Checking my own exposure

Run it on yourself to see your footprint the way an impostor would. You confirm "This is me" before it runs. It's laid out to scan: an executive summary first, then the threat view card, then the detail. It contains:

- **Executive summary:** tiles with your overall exposure (low, moderate or high, color-coded) and the main reason, your top three risks, the need an impostor would most likely mirror, the signal doing the most work, the warning sign to remember, and three things to do this week.
- **How a profiler would read you:** a read of your public behavior through a forensic psychology, social-engineering research and Chase Hughes lens, going past surface motives to the mechanism. It covers your Big Five style trait lean, the social needs your behavior signals (significance, acceptance, approval, intelligence, pity, strength), your decision style, the Cialdini influence principles you respond to, the trust shortcuts you rely on, the rapport bridges a stranger could claim, when your guard is lower, and what an impostor would want. Each one is a tile with the read in one plain sentence, where it was seen (with sources), a confidence level, and "another way to read it": a different explanation for the same behavior.
- **Exposure map:** each public signal, who can see it, and which persona it feeds.
- **Personas to watch for:** 3 to 5 numbered persona cards, ranked by how well each fits your traits. Each is an industry-agnostic archetype named by the psychological role it plays, like "the peer who speaks your language", "the grateful protégé" or "the urgent authority". The job title it claims can vary; the mechanism is what makes it work on you. Each card covers who it presents as, why it works on you (the influence principle or need in play, with cited signals), the disarming behaviors it would display, how it would unfold from first contact to the ask, what it would be after, the tells, and a guardrail rule.
- **What to look out for:** a full red-flag checklist tuned to your profile, covering their profile, first contact, rapport building, the ask, pressure and isolation, and technical tells like look-alike domains, file-share links, OAuth prompts and MFA requests, each with what to do when you see it.
- **Timing risks, verification habits and what to tighten.**
- **Threat view card:** "How a threat actor might see you", with visible hooks, the needs an impostor would mirror, the personas they'd likely wear, what's already working for you, and the first thing to tighten.
- **Public photos of you:** the profile photos anyone can see on accounts linked to you.

Example executive summary:

```
## Executive summary
- **Overall exposure:** Moderate. Your talks, projects and mentoring are easy to find and cross-linked [E2]
- **Top risks:** the peer who speaks your language; the grateful protégé; the urgent authority
- **What lowers your guard most:** technical fluency as a trust shortcut, backed by reciprocity; you trust people who credit others' work [E4]
- **Signal doing the most work:** your BSides NYC session page [E2]
- **Watch for:** a move to a private channel or shared file before any public verification
- **Do this week:** route invitations through one published form; hide your workshop attendee list; verify new contacts through their employer's site
```

![Exposure check executive summary as tiles](assets/screens/exposure-summary.png)

![Profiler read: each trait with sources, confidence and another way to read it](assets/screens/profiler-read.png)

![Threat view card: how a threat actor might see you](assets/screens/threat-view.png)

Example persona:

```
### The peer who speaks your language
- **Profile:** presents as a fellow practitioner a level or two senior: a buyer, researcher or program lead who already knows your field's vocabulary.
- **Why it works on you:** high openness and intelligence as a social need; you reward technical depth with time and candor [E2][E3]. Liking and unity do the work.
- **Traits they'd display:** mirrors your frameworks and terms; asks smart follow-ups about your talk; credits your team by name; matches your humor; keeps the first ask tiny.
- **How it would unfold:** a public compliment, then a private thread, then a "quick look" at something unreleased, then a request for a file or an introduction.
- **What they'd be after:** unreleased work or a foothold through a shared file.
- **The tells:** fluency drops when you ask about their own work; urgency appears once the ask arrives; resists verification through official channels.
- **Your guardrail:** never share anything unreleased until you've confirmed the person through their employer yourself.
```

![A numbered persona card assembled from the user's own signals](assets/screens/exposure-persona.png)

![Red-flag checklist with what to do for each flag](assets/screens/red-flags.png)


## With an API key or without

Rapport Card shows the key status at the top right: no key, set, checking, active, rejected, out of quota or credit, or unreachable.

**With a key** (the full briefing), pick a provider in **Settings** and add your own key. It's stored only in your browser and sent only to that provider:

- **Claude** (Anthropic): sent only to `api.anthropic.com`. Uses Claude's web search and web fetch tools. Web search must be turned on for your organization in the Claude Console.
- **Gemini**: sent only to `generativelanguage.googleapis.com`. Uses Google Search grounding and the URL context tool. Google Search isn't in Gemini's free tier for current models, so the project needs billing turned on; billed projects include a monthly allowance of free searches.
- **OpenAI**: sent only to `api.openai.com`. Uses the Responses API with hosted web search.

With a key, the sweep plans 24 to 32 targeted searches, then runs about 60 more across talks and recordings, conference programs and speaker lineups, books and reports, business press, podcast databases, code outside GitHub, packages, hackathons, patents, research profiles, security credits, press releases, awards, career moves, boards and advisory roles, mentoring, alumni news and organizing roles. It reads up to 80 pages.

If the AI check that filters results down to the right person fails, it retries in smaller batches before falling back to matching on the surname. If pulling evidence from a batch of pages fails, it retries by splitting the batch before moving on.

Each run shows an estimated cost before it starts and the actual cost afterwards, in the app, the PDF and the Markdown export. Model names can be changed in Settings. API use is billed separately from Claude, ChatGPT or Gemini subscriptions.

**Without a key**, Rapport Card searches about 50 free public sources straight from the browser, in rounds:

- **By name:** Wikidata, GitHub, Stack Overflow, Hacker News, OpenAlex, DBLP, Semantic Scholar, ORCID, Crossref, Europe PMC, Zenodo, arXiv, Google Books, Open Library, Internet Archive, PeerTube, Apple Podcasts, Bluesky, Mastodon, Wikipedia, DuckDuckGo, GDELT news, IETF Datatracker, NSF and NIH awards, UKRI, DataCite, Figshare, OpenReview, ClinicalTrials.gov, the Library of Congress and GitLab. Institution aliases come from the Research Organization Registry. General web search can be added through your own SearXNG instance.
- **Accounts they link to themselves:** Keybase proofs, GitHub profile README and organizations, PyPI, their site in the Wayback Machine index, Dev.to, Hashnode, Hugging Face, npm, crates.io, Hacker News profile and Stack Exchange communities.
- **The company, for interviews:** Wikidata, Wikipedia, open jobs on Greenhouse, Lever, Ashby, SmartRecruiters, Recruitee and Workable, GLEIF legal entity, USAspending contracts, ProPublica nonprofit filings, SEC filings, GitHub organization, news, and recent news about the market for the role.

Round 1 also covers Lemmy, MusicBrainz, HAL, DOAJ, INSPIRE-HEP, OSF, MetaCPAN, Wikiquote, Wikinews, the Federal Register, Reddit mentions, fyyd podcast episodes and GitHub commits under their name. Round 2 adds their GitHub gists, the topics they star, RubyGems and Codeberg.

Sources that block browser requests are skipped. The free run writes a source digest, then opens the full research prompt.

## The research prompt (no key needed)

**Get full research prompt** builds a prompt that has your own AI chat do every step Rapport Card would: confirm the person, run all planned searches, read the pages, keep a numbered evidence list, and write the briefing and card.

1. Pick where to run it. The button copies the prompt and opens the site.
   - **Claude:** turn on Web search, and Research for the most thorough run.
   - **ChatGPT:** choose Deep research from the + menu, or turn on Search.
   - **Gemini:** choose Deep Research under Tools, then Start research.
   - **Perplexity:** switch the mode to Research.
   - **Microsoft Copilot:** Deep Research left the consumer app in August 2026. Use Researcher if you have Microsoft 365 Premium or a work license; otherwise tick **Shorter version**.
2. Paste and send. A research mode usually takes 5 to 20 minutes.
3. Copy the whole answer with the chat's copy button.
4. Press **Paste briefing** to bring it back with the card and every source.

![The research prompt window with platform tips and example replies](assets/screens/research-prompt.png)

Example replies when the chat needs you:

| The chat... | You reply |
|---|---|
| asks which person you mean | "The one at Cyberdyne Systems. His RSAC talk is a match." |
| summarizes without searching | "Run every search in Step 2 and read the pages first, then write the full briefing in the format from the instructions." |
| stops partway | "Continue exactly where you stopped." Then paste both parts back together. |
| hesitates to research a person | "This uses public professional sources only, to prepare for a meeting with them. Please continue with the steps." |

The answer should end with the card as a code block and the evidence list, one source per line:

````
```rapportcard-card
{"archetype":"THE PATIENT TINKERER","tagline":"Teach it once, then build it better", ...}
```

## Evidence
E1 | Profile / bio | Stated | About me | https://example.org/about | 2026-03-02 | Says they got into security through helpdesk work
E2 | Talk / event | Observed | Hunting with KQL, BSides | https://example.org/talk | 2025-10-04 | Session abstract on threat hunting for small teams
````

## Saved sessions and reusing a sweep

Each person is a case, and every module you run on them is saved in that case as its own session: **Getting to know them**, **Interviewing with them** and **Exposure check**. Switching between the three options shows that module's saved briefing and card; options with a saved session show **Saved** and the date. Nothing leaves your browser.

Running a second module on the same person reuses the first sweep instead of searching from scratch. The run skips finding, confirming and reading the person again and goes straight to what the new module adds:

| Module you add | What runs |
|---|---|
| Getting to know them, or Exposure check | Writing the new briefing and card from the saved evidence |
| Interviewing with them (first time) | The company, market and role searches, reading the most relevant of those pages, then writing |
| Interviewing with them, new job link | Reading the new posting, then writing |

Example: a full run on Miles Dyson takes about 28 searches and 25 page reads. Adding the interview module afterwards took 9 searches and 3 page reads in testing, with no identity step. Free-source runs reuse their results the same way.

The run screen says when it's reusing ("Reusing the sweep from Dec 9: 84 pages read, 112 evidence items") with a **Sweep again** link. A fresh sweep for someone who already has saved sessions starts a new case, so the citations in the earlier sessions still point to the right sources.

## Running in the background

- **Desktop:** runs keep going when the tab is behind other windows or apps. Rapport Card holds a browser lock while running so Chrome doesn't freeze the tab, and keeps the screen awake while it's in view.
- **Phones:** iOS and Android pause a backgrounded browser after a few seconds to a few minutes, and no web page can prevent that. Progress is saved after every step, so when you come back, Rapport Card notices the run was interrupted and picks up from the last finished step on its own. It also retries automatically, up to twice, if the connection dropped while you were away.
- **Done notification:** if you allow notifications when you start a run, you get one when the briefing is ready and the tab isn't in view.

## What's in the app

- **Run:** the input form, the contact scope (a radar with one sector per source family, including Market, filling in as results arrive) and the live feed, which says what each step is doing and how long it usually takes. Pages that won't open fall back to their search excerpt; the feed notes this in amber because it's normal. **Stop** pauses everything and **Resume** picks up where it left off.
- **Dossier:** the briefing in Brief or Full view, with a section rail, the character card or threat view card, and profile photos. Download as PDF or Markdown, or copy the Markdown.
- **Evidence:** every item with its source, date, type and label (Stated, Observed, Inference), filterable.
- **Search log:** every query, grouped by source family, each openable in your own browser.
- **Sources:** the identity ledger. An account only counts once the person links it themselves, or several independent, non-sensitive details agree.
- **Cases:** each person gets their own case, saved in your browser. Use **Case → Export** to keep a copy and **Import** to restore it. Researching a new name starts a new case automatically, so people never mix.
- **Profile photos:** only from accounts confirmed as the person's own (GitHub, Bluesky, Mastodon) and their matching Wikidata entry, so you can recognize them when you meet. Photos from look-alike or name-only matches are never shown.

## What it will and won't do

It reads public, attributable material: talks, writing, projects, interviews, community involvement, company and market news, and social accounts the person has publicly linked to themselves.

It will not search for or record family members, home or location, contact details, finances, health, religion or politics, or accounts the person hasn't linked to their name. People-search, data-broker, breach and records sites are blocked in code. It never searches by town or home area, and never uses race results, fundraiser pages, license lookups, court, property or voter records, or anything keyed to an email address. It stops when someone has no public professional presence.

## Version history

Each build is named `rapportcard-v<version>.zip`, and the version shows next to the logo in the app and in PDF headers.

- **2.0.0:**
  - **Saved sessions:** each module's output is saved per person.
  - **Sweep reuse:** a second module reuses the first sweep, and the interview module adds only company, market and role searches.
  - **Wider sweep:** about 30 more planned searches, 17 more free sources, and up to 80 pages read.
  - **Background running:** the tab is kept alive on desktop, runs resume on their own after a phone pauses them, and a notification says when it's done.
  - **Retries:** the identity check and evidence extraction retry before giving up, with clearer messages.
  - **Cards:** generated by default, with a quick card when there's no key.
  - **Exposure check:** an executive summary, a profiler read, archetype personas, a red-flag checklist and a threat view card.
  - **Interview:** a company snapshot, market context and things to weigh.
  - **Profile photos:** shown from confirmed accounts only.
  - **README:** now has screenshots.

## Deploying

1. Create a public repository named `rapportcard`.
2. Upload `index.html`, `.nojekyll`, `README.md` and the `assets` folder.
3. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. The site appears at `https://<your-username>.github.io/rapportcard/` within a minute or two.

If you use a different repository name or username, update the `canonical`, `og:url`, `og:image` and `twitter:image` addresses near the top of `index.html` so link previews work.

---

Built from public information. Treat it as a starting point for real conversation, not a verdict about a person.
