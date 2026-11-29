# Chrome AI Agent Extension Research Audit


Last modified: 3 November 2026.

Thirty-two retained desktop browser extensions cover 27 generalist agents and five narrower workflows. Public documentation and store listings establish the comparison; no extension was installed and no execution, security or reliability tests were performed.

References: Commercial audit procedure · Research template · Detailed evidence.

## 1. Generalists

These products document natural-language browser actions, beyond a chat sidebar. AI is integral throughout, so a redundant AI-native group is omitted. Public source/ZIP distributions are included alongside store listings; availability does not establish production readiness. Legal-operator identity or commercial focus remains unverified for some independently published projects, as qualified in SQL.

| Product<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [Do Browser](https://dobrowser.io) | $25/month | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Nanobrowser](https://nanobrowser.ai/) | — | Undisclosed | Not verified | Chrome Web Store: 3.6/5 | Preuves détaillées (privées) |
| [riru](https://www.riru.app/) | $9.99/month | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [rtrvr.ai](https://www.rtrvr.ai/) | $9.99/month | Undisclosed | Arjun Chintapalli; Bhavani Kalisetty | Not verified | Preuves détaillées (privées) |
| [Browzey](https://www.browzey.ai/) | $10/month | Undisclosed | Collin (surname unverified) | Not verified | Preuves détaillées (privées) |
| [BrowseGPT](https://browsegpt.ai/) | — | Undisclosed | Not verified | Chrome Web Store: 3.2/5 | Preuves détaillées (privées) |
| [dassi](https://dassi.ai/) | $10/month | Undisclosed | Waylon Ming | Trustpilot: 3.7/5<br>Chrome Web Store: 4.9/5 | Preuves détaillées (privées) |
| [Vibe AI Browser Co-Pilot](https://vibebrowser.app/) | $25/month | Undisclosed | Dzianis Vashchuk | Chrome Web Store: 4.5/5 | Preuves détaillées (privées) |
| [Verse](https://useverseai.com/) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Browsergent](https://browsergent.com/) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [peerd](https://peerd.ai/) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [JasprAi](https://jasprai.com/) | — | Undisclosed | Not verified | Chrome Web Store: 5.0/5 | Preuves détaillées (privées) |
| [Buddy](https://github.com/sazima/buddy-ai) | — | Undisclosed | Not verified | Chrome Web Store: 5.0/5 | Preuves détaillées (privées) |
| [Browserfly](https://browserfly.app) | — | Undisclosed | Not verified | Chrome Web Store: 3.5/5 | Preuves détaillées (privées) |
| [Browsentic](https://browsentic.com) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Agentic Workflow](https://awflow.io/) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [OpenSidekick](https://opensidekick.app/) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Browser Agent — AI for This Page](https://browser-agent.theyear.space/) | Undisclosed | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Pi Browser Agent](https://github.com/narumiruna/pi-browser-agent) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Page Agent Ext](https://alibaba.github.io/page-agent/) | — | Undisclosed | Not verified | Chrome Web Store: 4.3/5 | Preuves détaillées (privées) |
| [WebBrain](https://www.webbrain.one/) | $5/month | Undisclosed | Not verified | Chrome Web Store: 4.0/5 | Preuves détaillées (privées) |
| [Browser Agent zxcHolmes](https://github.com/zxcHolmes/browser-agent) | — | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Runbook AI](https://runbookai.net/) | Undisclosed | Undisclosed | Not verified | Chrome Web Store: 5.0/5 (2 ratings) | Preuves détaillées (privées) |
| [Waffy](https://waffy.io/) | — | Undisclosed | Aravind Manoj (self-described founder/developer) | Chrome Web Store: 4.8/5 (10 ratings) | Preuves détaillées (privées) |
| [MyNextBrowser](https://www.mynextbrowser.com/) | $4/month | Undisclosed | Not verified | Trustpilot: 3.7/5 (1 review)<br>Chrome Web Store: 4.2/5 (15 ratings) | Preuves détaillées (privées) |
| [WebAgent Labs](https://github.com/profoncode-debug/WebAgent_Labs) | — | Undisclosed | Not verified | Chrome Web Store: 4.8/5 (10 ratings) | Preuves détaillées (privées) |
| [Invisible Hand](https://invisiblehand.work/) | Undisclosed | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |

### 1.1. Features

✅ means documented support, including usable browser-UI evidence; ❌ means support is not credited, not necessarily absent. The SQL distinguishes absence, uncertainty and research status. Columns meet the canonical three-generalist eligibility rule. Plan, platform and release-version restrictions apply.

| Product<br> | Natural-language actions<br> | Page reading<br> | Page navigation<br> | Form entry<br> | Multi-step tasks<br> | Multi-tab work<br> | File context<br> | File export<br> | Own model/provider<br> | Screenshots<br> | Reusable task instructions<br> | Recorded deterministic replay<br> | Scheduled execution<br> | Sensitive-action confirmation<br> | Local-model connection<br> | Open-source extension<br> | Dictated task input<br> | API or MCP control<br> | Page monitoring<br> | Website file upload<br> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Do Browser | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Nanobrowser | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| riru | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| rtrvr.ai | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Browzey | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| BrowseGPT | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| dassi | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Vibe AI Browser Co-Pilot | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Verse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Browsergent | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| peerd | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| JasprAi | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Buddy | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Browserfly | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Browsentic | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agentic Workflow | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| OpenSidekick | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| Browser Agent — AI for This Page | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Pi Browser Agent | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Page Agent Ext | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| WebBrain | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Browser Agent zxcHolmes | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| Runbook AI | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Waffy | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| MyNextBrowser | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| WebAgent Labs | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Invisible Hand | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Shared team workspace — rtrvr.ai, dassi; niche support: Axiom.ai, Bardeen, HARPA AI.

Separate cloud execution — rtrvr.ai; niche support: Axiom.ai, Bardeen, FillApp.

PDF form filling — no generalist support established; niche support: FillApp.

Mobile browser extension — no generalist support established.

## 2. Niches

Axiom builds editable browser bots; Bardeen focuses on GTM scraping and enrichment; HARPA combines configured commands and monitoring; FillApp focuses on forms, PDFs and data entry; Ui.Vision creates and repairs reusable RPA macros with AI assistance. These narrower workflows have different setup and execution requirements.

| Product<br> | Niche<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [HARPA AI](https://harpa.ai/) | Configured AI commands and monitoring | $12/month | $330,000/year estimated revenue (June 2025) | Not verified | G2: 5.0/5 | Preuves détaillées (privées) |
| [Axiom.ai](https://axiom.ai/) | Editable no-code browser bots | $15/month | Undisclosed | Alex Barlow; Simon Williams; Yaseer Sheriff | Trustpilot: 3.2/5<br>Capterra: 2.0/5 | Preuves détaillées (privées) |
| [Bardeen](https://www.bardeen.ai/) | GTM scraping and enrichment | $10/month | Undisclosed | Pascal Weinberger; Artem Harutyunyan | Trustpilot: 2.7/5<br>G2: 4.8/5<br>Capterra: 4.5/5 | Preuves détaillées (privées) |
| [FillApp](https://fillapp.ai/) | Forms, PDFs and data entry | $14.99/month | Undisclosed | Aram Vardanyan | Chrome Web Store: 4.4/5 | Preuves détaillées (privées) |
| [Ui.Vision](https://ui.vision/) | AI-assisted RPA macros and UI testing | $13.36/month | Undisclosed | Not verified | Trustpilot: 3.3/5 (3 reviews; legacy product) | Preuves détaillées (privées) |

## 4. Evidence

Detailed evidence.

The SQL contains the canonical schema and traceable research, source readings, selection decisions, commercial facts, calculations and restrictions. Earlier versions remain in Git history. All 24 features were researched for the 32 retained products, producing 768 assessments; 23 have documented support for at least one retained product and 20 meet the three-generalist threshold for display. The four below-threshold features remain in SQL. Research and page rows include direct reads and browser-UI operations, not just distinct search queries.

Material limitations:

Monthly prices exclude external model/API, account and compute costs. “—” means no product subscription for the scoped distribution; for zxcHolmes this is an inference from public source/self-installation, not an all-in free guarantee. Runbook AI, Invisible Hand and Browser Agent — AI for This Page pricing remains unknown. MyNextBrowser's $4 equivalent requires $48/year; $5 month-to-month is available, and “Founder Pass” is not a lifetime purchase. Ui.Vision AI PRO is introductory €11.90/user/month, normally €23.80: approximately $13.36/$26.72 at the captured 19 October 2026 ECB rate of $1.1225 per euro, before applicable tax. Its separate $299/year RPA PRO support offer is not the AI plan. WebBrain's $5 Compass is optional; dassi's $10 Developer plan excludes model costs. FillApp Agent uses purchased credits; HARPA advanced automation starts at $19/month.

No reliable current MRR or ARR was established. HARPA's $330,000 is estimated annual company revenue as of June 2025. Axiom's June 2024 and Bardeen's December 2023 annual estimates are too old for the current comparison. None is converted to MRR; undisclosed is not zero. No revenue from similarly named products was transferred to these actors.

Creators, maintainers and publishers do not substitute for verified founders. Waffy's Aravind Manoj self-describes as founder/developer; his first-party site links a personal X URL, but X profile contents were not verified and the report leaves his name unlinked. Soumik Mahato and Hagen Hoferichter are verified publishers, not established founders. Ui.Vision's verified operator is a9t9 software GmbH; founder identities remain unresolved. Ratings have small samples; Ui.Vision's three Trustpilot reviews predate the current AI assistant. Chrome Web Store observations supplement, rather than replace, applicable review-directory checks.

Release and source branches differ, notably Browsergent v0.6.0 versus main, Pi Store v0.6.0 versus source v0.7.0, and WebBrain Store v38.1.0 versus newer source. Their tab restrictions remain in the feature evidence. zxcHolmes API control is limited to managed API-created tabs; Runbook export/API uses an optional local MCP bridge, whose source does not prove an open-source core extension. Scheduled local tasks do not establish execution after Chrome closes. Waffy's file context is not website upload, and its local helper models do not establish fully offline vision automation. WebAgent Labs has source/Store differences; optional voice recognition sends audio to Google.

Local browser execution may transmit page content or screenshots to remote models. MyNextBrowser uses Vertex AI with server snapshot/log retention; local chat storage is not a fully local service. Invisible Hand's live app requires sign-in and offers ten free messages/month despite no-account marketing; its privacy policy permits OpenAI processing and retains initial task instructions and structured run outcomes for 90 days, not full session transcripts or page content under that retention category. FillApp's local-only marketing conflicts with cloud/privacy documentation. Sensitive-action confirmation is documented, not independently tested.

Failed or empty native reads and successful cloud-browser UI observations remain distinct. Worker availability was checked on 20 October; no Worker request executed, and this does not establish an earlier availability check. WebBrain's recovered Trustpilot, Capterra and G2 checks established no matching profile in their inspected results; native failures remain recorded. Browsergent maintainer site irvingouj.com returned HTTP 502. Axiom's G2 quoted-domain search had no exact match among the first 20 of 69 products reviewed; the page-two cloud-browser snapshot timed out even after recovery, so absence is not established exhaustively. Other directory recoveries likewise retain their exact query and inspected scope. Desktop-only products have no applicable mobile Sensor Tower profile. Nonzero diagnostics retain technical failures, source/identity limits and desktop-app directory coverage mismatches rather than fabricating searches or claiming fully complete research.

The revision records 62 candidates: 32 retained, 27 excluded, 1 duplicate and 2 unresolved. AgentSmith's distribution links remain placeholders; BrowserAgent Cloudcode's linked app redirects to Browser Use, leaving product continuity unverified. Both remain outside the retained comparison. Retriever AI duplicates rtrvr.ai. Private/invite-only, out-of-scope and secondary offers of diversified direct operators remain excluded or explicitly unresolved in SQL. Coverage is not exhaustive.
