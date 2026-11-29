# Agentic Email Competitor Audit


Last modified: 3 November 2026.

**Status: Revision remains partial.** Dedicated email identities, mailboxes and email infrastructure for AI agents, including narrower testing and related workflows. Eight offers are retained: seven generalists and one niche. The SQL contains 124 candidates, including five exclusions and 111 pending qualifications; this is not an exhaustive market claim. Sixty-nine capabilities are researched across the retained offers, 62 are supported by at least one, and 47 meet the three-generalist display threshold. The redundant AI-native group is omitted.

> [!NOTE]
> **NEUTRAL · Market Assessment**
>
> - **Barrier:** low-price hosted alternatives already exist; price alone does not establish an unmet need.
> - **Example:** the comparison includes paid subscriptions and a verified open-source MailKite Server edition, distinct from its hosted Cloud service.
> - **Market access:** an inexpensive, open-source offer remains the owner's sole current positioning hypothesis, not demonstrated demand.
> - **Verdict:** **Neutral.** No tarpit or promising-opportunity classification is inferred.

## 1. Generalists

Specialists whose evidenced core offer is agent email infrastructure. Pending qualification is not exclusion. No comparable current USD MRR is established, so no revenue ranking is implied.

| Product<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [AgentMail](https://www.agentmail.to/) | $16/month equivalent; annual commitment | Undisclosed | Haakam Aujla, Michael Kim, Adi Singh | Capterra: 4.7/5 | Preuves détaillées (privées) |
| [OpenMail](https://openmail.sh/) | ≈$10.07/month (€9) | Undisclosed | Jokūbas Vaičiulis, Armandas Vaičikauskas | SourceForge: 5/5 | Preuves détaillées (privées) |
| [Dead Simple Email](https://deadsimple.email/) | $5/month | Undisclosed | Bridget Burch | Trustpilot: 4/5<br>Capterra: 5/5 (6 Oct 2026) | Preuves détaillées (privées) |
| [Pidgeon](https://pidgeon.ai/) | ≈$22.39/month (€20) | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [MailKite](https://mailkite.dev/) | Undisclosed | Undisclosed | Gabirieli Lalasava | Not verified | Preuves détaillées (privées) |
| [SentFromAI](https://sentfrom.ai/) | 19 dollars/month; currency unverified | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |
| [Agentboxd / Homingbox](https://agentboxd.com/) | Undisclosed; current free beta | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |

### 1.1. Features

| Product<br> | Inbox resource API<br> | Outbound email sending<br> | Inbound email reception<br> | Threaded replies<br> | Attachments<br> | Message search<br> | Webhooks<br> | MCP<br> | Custom domains<br> | Scoped access<br> | IMAP access<br> | SMTP access<br> | OTP / verification-link extraction<br> | Human approval requests<br> | Webhook signature verification<br> | Automatic webhook retries<br> | Manual webhook replay<br> | WebSocket events<br> | Scheduled sending<br> | Drafts<br> | Message labels<br> | Message flags<br> | Recipient allow / block policies<br> | Suppression lists<br> | SDK<br> | CLI<br> | EU data residency<br> | Self-hosting<br> | SPF support<br> | DKIM support<br> | DMARC support<br> | Delivery metrics<br> | Usage consumption metrics<br> | Usage caps<br> | Prompt-injection risk scoring<br> | Agent identity sign-in<br> | Wallet / pay-per-request billing<br> | Attachment text extraction<br> | Webhook delivery log<br> | Coding-agent skills<br> | Framework integration guides<br> | Persistent reply context<br> | Workflow trigger conditions<br> | Human escalation<br> | Workflow decision history<br> | Send email via MCP<br> | Read mailbox via MCP<br> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| AgentMail | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| OpenMail | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| Dead Simple Email | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Pidgeon | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MailKite | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| SentFromAI | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Agentboxd / Homingbox | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

✅ means documented support within the offer, platform and implementation limits in SQL, not universal availability or a hands-on test. ❌ means support is not credited; verified absence, unconfirmed and unresearched remain distinct in SQL. Client-supplied framework integrations can support specific workflows without being built-in hosted agents. “Self-hosting” includes evidenced managed deployments on customer infrastructure; it does not imply an autonomous open-source edition. AgentMail Outposts is Enterprise-only AWS BYOC, operated and maintained by AgentMail with its Cloud control plane, not autonomous software. MailKite Server is separately verified under AGPLv3, with incomplete Cloud feature parity. Historical undated MailKite SSE evidence is retained explicitly; only two generalists support that axis, so it is not displayed.

## 2. Niches

Agent-driven email testing is narrower than a general outbound email service.

| Product<br> | Niche<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [Mailloop](https://mailloop.io/) | Agent-driven email testing | Minimum undisclosed; $12 monthly option | Undisclosed | Not verified | Not verified | Preuves détaillées (privées) |

## 4. Evidence

Detailed canonical SQL evidence records actual searches, native and permitted-fallback outcomes, source dates, original metrics, calculations, identities, all 69 feature definitions and 552 retained candidate/feature assessments. Historical records used in this revision identify their exact Git revision, file and record; the replaced legacy evidence remains recoverable in Git history. The database uses the unchanged mandatory research schema, not legacy or hidden verification tables.

**Prices and financial comparability.** AgentMail's $16 monthly equivalent requires $192 billed annually; its month-to-month option is $20. DSE's $5 monthly Hobby plan is separate from its $1 inbox-creation mode, whose recurrence is not established. OpenMail (€9) and Pidgeon (€20) use the [ECB reference of 23 October 2026](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.eu.html), 1 EUR = 1.1193 USD; these are indicative conversions, not checkout quotes, and usage/other charges remain separate. SentFromAI's published 19-dollar amount is preserved without an unsupported currency conversion. MailKite's primary pricing remains blocked; third-party amounts are not promoted to a verified minimum. Agentboxd / Homingbox is currently in free beta: future Builder/Team prices are not live minimums, and the Enterprise contact does not establish a purchasable subscription amount. Mailloop's Basic monthly option is 12 USD by explicit currency-selector context; its rounded annual discount does not establish an exact annual invoice or cheapest monthly equivalent. Taxes and checkout terms not observed are not assumed.

“Undisclosed” in Revenue means no usable comparable recurring figure, not that every financial statement is absent. AgentMail's attributable GetLatka estimate is 330,000 dollars of annual company revenue, as of September 2025, with currency and economic period unconfirmed; it is not ARR or $27,500 MRR. DSE's founder described three-digit MRR, without a usable exact amount, currency and period. MailKite's attributed 26 August 2026 statement describes MRR as “just under 2K”; no exact amount or currency is established. These observations and actual conditional GetLatka searches stay in SQL, without invented scalar estimates, date precision or USD conversion.

**Identity and ratings.** Founder names are unlinked because no personal X attribution was verified; exact blocked profiles were not retried through aliases. AgentMail's displayed founder list is not established as exhaustive. A director or creator is not automatically a founder: Pidgeon, SentFromAI and Agentboxd founder identities remain unverified. Mailloop's Honza Charamza is an identified creator; legal founder and company identity remain unresolved, and Polar is not assumed to operate the product. OpenMail's official operator is UAB All Systems Operational; a different G2 seller label remains unexplained. Agentboxd and Homingbox are one offer under SynaptrixAI Ltd, not two competitors.

AgentMail's Capterra 4.7/5 comes from an internal-directory result with seven reviews, not a successfully read profile. DSE's current Trustpilot 4/5 has four reviews; its Capterra 5/5 has one review and is explicitly the traceable native observation from 6 October, not a new rating read. OpenMail's supplementary SourceForge 5/5 has one review dated 25 March 2026; it does not replace the mandatory directory checks. Other negative or inconclusive directory results are not zero ratings. MailKite's older browser-only directory score is not presented as current independent evidence. Mailloop's G2 inspection was limited to the first 20 fuzzy results, not proof that no profile exists.

**Material limits and open work.** The audit remains open and partial. MailKite's mobile applicability is unresolved; SDKs, responsive webmail and compatibility with Apple Mail do not establish native store apps. Mobile applicability for several discovery niches is also unknown. Sensor Tower subject searches were preblocked by the existing plan quota, without fictional execution dates or profile checks. Apple access and exact source/profile refusals remain stopped. Technical native failures and empty responses are distinguished; the authorized Worker fallback was unavailable, and ordinary browser retrieval was not substituted. Actual internal directory interaction is recorded separately. Remaining expected-obligation diagnostics, including scope cross-products and compound-name aliases, are adjudicated against real queries rather than erased or represented as new work.

Feature restrictions matter: AgentMail's Armor and approval/payment integrations are bounded, and holding mail does not make it invisible through every access route. OpenMail's published quota descriptions conflict, and its spending stop requires auto-pause; Pidgeon's calendar documentation conflicts with contractual exclusions. Supported client workflows and deduplicated policy histories do not imply a universal hosted agent or exhaustive decision log. Mailloop captures test mail; resend and MCP sending are restricted to an owned, verified address, and its experimental transactional SDK does not establish unrestricted sending.

Robotomail is excluded on current operator/main-activity evidence, not solely because its owner has multiple products. Sendmux remains a qualification reserve: the operator also contracts for another product, but its principal activity is not established. The other pending leads and exact inclusion/exclusion reasons remain in the same canonical candidate list. No attempt is made to fill the 50-competitor ceiling or infer unmet demand from incomplete coverage.
