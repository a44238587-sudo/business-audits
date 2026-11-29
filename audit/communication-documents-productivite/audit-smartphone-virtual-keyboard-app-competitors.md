# Smartphone Virtual Keyboard Apps Research Audit


Last modified: 3 November 2026.

International comparison of smartphone text-entry keyboards on the App Store and Google Play: 49 candidates examined, 9 retained, 25 excluded and 15 unresolved qualifications. Selection requires a pure or near-pure keyboard-focused publisher; there are no named exceptions. Hardware, desktop-only products and standalone writing assistants are outside scope. [Gboard](https://play.google.com/store/apps/details?id=com.google.android.inputmethod.latin) and [Microsoft SwiftKey](https://play.google.com/store/apps/details?id=com.touchtype.swiftkey) are useful functional baselines, excluded from the specialist-company comparison.

> [!NOTE]
> **Market Assessment**
>
> Free keyboards and established platform alternatives create a strong baseline. The retained specialists differentiate through local-language input, unusual key layouts, customization or integrated writing assistance. Store ratings do not establish typing accuracy, accessibility, privacy or commercial success. No market-opportunity verdict is asserted.

## 1. Generalists

| Product<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [ai.type](https://www.aitype.com/) | — | Undisclosed | Eitan Fitusi; Udi Yehezkel | Google Play: 4.0/5 | Preuves détaillées (privées) |
| [AnySoftKeyboard](https://anysoftkeyboard.github.io/) | — | Undisclosed | Menny Even-Danan (creator) | Google Play: 3.0/5 | Preuves détaillées (privées) |
| [Bobble AI Keyboard](https://www.bobble.ai/) | $7.92/month* | Undisclosed | Ankit Prasad; Rahul Prasad; Mohd Wassem | App Store: 4.6/5<br>Google Play: 4.1/5 | Preuves détaillées (privées) |
| [Kika Keyboard](https://www.kikakeyboard.com/) | $5.00/month | Undisclosed | Bill Hu | App Store: 4.6/5<br>Google Play: 4.6/5 | Preuves détaillées (privées) |
| [Tappa Keyboard](https://www.tappa.com/) | — | Undisclosed | Colin Jeavons; Justin Sherry (Mocha Global predecessor) | App Store: 4.0/5 | Preuves détaillées (privées) |

### 1.1. Features

| Product<br> | AI assistants<br> | Autocorrection<br> | Dictation<br> | Emoji<br> | GIF search<br> | Multilingual<br> | Word prediction<br> | Adjustable layout<br> | Stickers<br> | Word-swipe typing<br> | Themes<br> | Translation<br> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ai.type | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| AnySoftKeyboard | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| Bobble AI Keyboard | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Kika Keyboard | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tappa Keyboard | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |

✅ means documented support on at least one evidenced platform/offer, not iOS/Android parity or an independent test. ❌ means support was not credited; SQL distinguishes unconfirmed support from verified absence. Dictation may use an external speech service. Language coverage, paid restrictions and platform differences remain in evidence.

## 2. Niches

| Product<br> | Niche<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [Desh Keyboard](https://www.deshkeyboard.com/) | Indic transliteration | — | Undisclosed | Saneem Perinkadakkat; Ajnas Kt; Jazeem Basheer | App Store: 4.7/5<br>Google Play: 4.6/5 | Preuves détaillées (privées) |
| [MessagEase](https://www.exideas.com/ME/) | Nine-key gesture entry | Unknown | Undisclosed | Saied Nesbat (creator) | App Store: 4.0/5<br>Google Play: 2.5/5 | Preuves détaillées (privées) |
| [Unexpected Keyboard](https://github.com/Julow/Unexpected-Keyboard/) | Directional symbol entry | — | Undisclosed | Jules Aguillon (maintainer) | Google Play: 4.2/5 | Preuves détaillées (privées) |

## 3. AI-Native

| Product<br> | First paid tier/month<br> | Revenue<br> | Founders / X<br> | Customer ratings<br> | Evidence<br> |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [CleverType](https://www.clevertype.co/) | Unknown | Undisclosed | Anjal Saneen | App Store: 4.1/5<br>Google Play: 4.4/5 | Preuves détaillées (privées) |

## 4. Evidence

Detailed canonical SQL evidence.

22 of 22 researched features have evidence-backed support for at least one retained product; 12 meet the threshold of three confirmed generalists and appear above. The SQL preserves 198 retained-product/feature pairs, plus evidence for excluded products. Directional symbol gestures, clipboard functions and larger-key adaptations are researched separately from word-swipe typing, cloud AI and accessibility permissions.

Prices were read on 18 October 2026. Kika’s $5.00 monthly equivalent requires $59.99 annual iOS billing. *Bobble’s $7.92 equivalent uses the displayed $94.99 annual offer; discount eligibility and renewal terms are unresolved, and $119.99/year is also displayed. Its US iOS app purchase is separately $9.99. ai.type Plus is a €6.49 one-time Android purchase in Germany; Desh advertises a one-time ad-removal purchase without a verified amount. — denotes free/donation-only or one-time-purchase access rather than an established monthly plan; it does not mean a zero paid price. CleverType has an unperiodized $4.99 mobile purchase, and MessagEase’s Android subscription amount is unknown.

MRR and verified Worldwide store revenue remain undisclosed. Recent company-level annual figures were found: ClusterDev/Desh ₹350.2M for the year ended 31 March 2025, and Bobble ₹274M for FY24–25. These are reported company figures, not directly verified accounts, app-specific MRR or store receipts. Undated estimates, old periods, revenue from homonyms and unsupported company claims were rejected. No founder’s personal X account could be verified; project creators and predecessor-company founders are labelled explicitly.

Ratings refer to the exact product and store recorded in SQL, predominantly US listings; Desh’s Android rating is from India. Rounded displayed review counts remain rounded observations, not invented exact totals. Desh compares representative Hindi editions, without transferring their ratings to every regional app. Kika’s iOS and Android publisher entities remain distinct. Tappa’s iOS product is not conflated with the separate CashKey Android app; its original Android listing could not be read, and a third-party source reports removal.

Privacy and cross-app behavior are documented claims, not runtime or network tests. Apple’s archived keyboard guide distinguishes ordinary text fields from secure/phone fields and host apps that reject extensions; open access enables networking, not proof that text is transmitted. Policies describe differing on-device and cloud processing, including invoked AI/audio and, for some products, typing/contact synchronization. Permissions, retention limits and unknown login requirements are recorded in SQL. ai.type, MessagEase and Unexpected policy reads remain inaccessible or unusable. No sensitive text, passwords or private conversations were entered.

The recorded searches and page reads were attempted where permitted, but this audit is not research-complete: 31 Sensor Tower actions were prevented before execution, including 15 identified store-profile/Worldwide checks. No Sensor Tower fetch or workaround was made. ai.type’s current iOS applicability and 15 candidate qualifications remain unresolved. Some directory searches and public pages were inaccessible; no authenticated scraper capability was available, and no Worker call was claimed. App Store reads used the permitted public native route only. Later discovery backfills are recorded honestly rather than presented as an ideal initial step order. The database’s 10 validation views preserve these limitations; successful schema validation is not a completeness certification.
