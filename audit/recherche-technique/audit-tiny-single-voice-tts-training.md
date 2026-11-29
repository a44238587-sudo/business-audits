# Tiny Single-Voice TTS Training: Technical Research Audit


Last modified: 3 November 2026.

Design a small, single-voice speech model from API-generated text/audio pairs, with one or several languages and a measurable quality target above Ito.

References: Master AGENTS.md · Repository AGENTS.md · Technical review instructions · Code-quality template · [Audit scope](../../README.md).

## 1. Latest Review and Scope

**Recommendation:** build an original, non-autoregressive phoneme-to-acoustics model with explicit duration, pitch, voicing and energy supervision, followed by a small harmonic Vocos-style vocoder. Train from observable teacher audio. Start with one language and approximately **5.3 MB of deployed weights**, then compress toward **3.8 MB**; keep an approximately **6.9 MB** multilingual/quality variant as a controlled alternative. These are calculated design budgets, not trained checkpoints or demonstrated quality results.

The credible improvement opportunities are better teacher output, phonetic coverage, reliable alignment, prosody supervision, vocoder robustness and precision-aware training. Replacing everything with the newest flow or ternary architecture is a higher-risk experiment. Ito already uses several efficient techniques, including a harmonic source, Fourier synthesis, mixed precision, constant style folding and optional int4 GPTQ.

| Scope<br> | Evidence<br> |
| :---: | :---: |
| Schedule | One-time research requested by the owner. Actual research ran on 10 October 2026 from 14:54 to 15:10 Asia/Bangkok. No recurring schedule or paid training was launched. |
| Source revisions | Ito `main` inspected at commit `b0c3daf0137d2f1fc99b30683196ec5454e989d9`. Other inspected source revisions and primary publications are listed in section 5.2. |
| Reviewed coverage | Ito inference architecture, tensor layout, quantization and published host logs; recent tiny-model training approaches; audio-only supervision, multilingual coverage, proposed training/export modules, compute estimates and evaluation gates. |
| Excluded / inaccessible | No student repository or trained student exists in scope. Ito's training recipe and exporter are not public. Its gated weights were not downloaded in the earlier runtime experiment; no complete Ito WASM synthesis or production Worker benchmark was run. The user's teacher API, voice rights, exact languages and output-training terms are unspecified. |
| Deliverable boundary | This is a prospective technical feasibility and implementation-design audit, not a review of existing user code or a commercial competitor audit. Publication completes the research deliverable; it does not establish implementation, licensing clearance, model quality or production readiness. |

**Template application:** retain the technical template's five main sections and evidence/status/impact/correction/verification fields. Findings below describe established constraints and proposed designs. There is no existing user implementation to quote or patch, so “current fragment”, replacement line numbers and defect status are not fabricated. Proposed module paths are new implementation locations, not claims that files already exist. Commercial revenue tables and commercial SQL do not apply.

**Units:** MB = 1,000,000 bytes; MiB = 1,048,576 bytes. A parameter count, serialized weight size, downloadable package and peak runtime memory are four different quantities.

## 2. Score

| Criterion<br> | Weight<br> | Earned<br> | Reason<br> |
| :---: | :---: | :---: | :---: |
| Correctness | 35 | Unassessed | Architecture and training hypotheses have not produced a trained, evaluated student. |
| Maintainability | 25 | Unassessed | Module boundaries and reproducibility contracts are specified; no implementation exists to inspect. |
| Contracts and safeguards | 25 | Unassessed | Teacher rights, language inventory, export validation and runtime resource limits require implementation-time verification. |
| Verification | 15 | Unassessed | Published Ito evidence, prior focused runtime experiments and architecture arithmetic are available; full training/listening/runtime acceptance is not run. |

**Overall score: Pending.** A numeric code-quality score would be misleading for a research design. This does not mean the research report is an unfinished code audit. Feasibility is supported; superior quality within the proposed byte budget remains experimental.

## 3. Findings

### Finding 1 — Use Ito as a precise baseline, not a reproducible training recipe

**Status:** Established source constraint; new design recommendation.

**Evidence:** inspected Ito source separates text encoding, duration prediction, frame expansion, prosody prediction, mel prediction and waveform synthesis. Its deployed configuration is text width 128 with three convolution blocks and a forward GRU of width 96; prosody width 96 with three blocks; mel width 176 with four blocks; 100 mel channels; five vocoder ConvNeXt blocks at width 192/inner width 576. The vocoder uses eight harmonics, 24 kHz output, FFT length 1,200 and hop 300, giving 80 frames/s. [S01–S04]

| Ito quantity<br> | Verified interpretation<br> |
| :---: | :---: |
| Reported model parameters | 3.34 M before deployed simplifications; approximately 2.99 M in the chip graph. |
| Main female host-test blob | 3,803,712 bytes: 2,365,104 int8 weights, 543,936 int16 weights and 84,134 float32 parameters, plus format data. The README describes its released set as 3.81 MB; that displayed value is not the exact byte count of this host-test blob. |
| Main int4 / light blobs | 3,193,152 / 3,051,648 bytes in the inspected female host logs. The light model removes one vocoder block. |
| Fixed voice conditioning | Style FiLM is already precomputed into a table in the deployed design. Do not count folding it again as a new saving from the shipped blob. |
| Published quality evidence | The cited blind tests used one author-listener and four sentences per system. A later 54-prompt automatic benchmark is useful but is not an independent human listening panel. |
| Reproduction gap | Training code, training recipe and GPTQ exporter are not public. Public inference code does not constitute a complete retraining pipeline. |

**Impact:** a plan that says “train Ito again, quantize to int4 and obtain better quality” hides the main engineering work and repeats an optimization Ito already ships. The published quality numbers do not prove an unbeatable limit, but neither do they prove an easy quality win.

**Proposed correction:** use the shipped 192-wide main int8 voice as the primary external baseline. Record exact voice, blob hash and revision before comparisons. Use an original training implementation, or explicitly license any reused implementation. Maintain a float32 student and its own quantized equivalent as a separate controlled comparison.

**Exact edit:** future `configs/baselines.yaml`, `evaluation/baseline_manifest.py` and `docs/model_card.md`; current/replacement fragments are not applicable. Implement the baseline manifest before any tuning. Acceptance requires reproducible samples on frozen test prompts. **Production verification:** not run.

### Finding 2 — An API-only teacher changes which recent techniques are usable

**Status:** Established interface constraint; experimental choices ranked.

The available supervision is text plus final audio. It can supply mel spectra, pitch, voicing, energy, speaker embeddings computed by a separate permitted model, and externally estimated alignments. It cannot supply the teacher's hidden states, attention, codec latents, diffusion velocity field, denoising trajectories or original parameters unless a separate interface explicitly exposes them.

| Technique / recent evidence<br> | Applicable use in this project<br> | Decision<br> |
| :---: | :---: | :---: |
| Waveform-derived duration/pitch/energy supervision | FastSpeech 2 established that these targets can be extracted from speech. Use the idea in a smaller original convolutional/GRU graph; do not import its full architecture or claim its published performance transfers. [S08] | Main path |
| Inflect Nano v2 | 3,966,721 parameters including the waveform decoder; a 15.97 MB FP32 release. Its VITS-style Nano v2 uses text width 72, latent width 128 and initial decoder width 192. Its public audio/text adaptation toolkit stages posterior, linguistic modules and decoder unfreezing; the original training corpus/recipe remains private. Official documentation does not provide validated FP16/INT8/INT4 exports. Use adaptation as an optional control, not proof of an original 4 MB student. [S09] | Useful comparison |
| sanoTTS distillation | Its published recipe extracts teacher durations and a 192-channel generator input, cuts out the teacher decoder as an oracle, and initializes via channel slicing of teacher weights. Those operations are unavailable from a text/audio API. The public French voice is approximately 1.57 M parameters / 3 MB FP16, but its reported French WER is 22.1% on only 16 out-of-domain sentences, without non-English human listening validation. Replacing the hidden representation with mel/F0 is a new experiment. [S10] | Not directly reproducible |
| Vocos / harmonic spectral synthesis | Single-pass spectral prediction plus iSTFT offers a concrete low-frame-rate vocoder foundation. Small widths and harmonic conditioning must be trained and validated; the original Vocos quality result is not proof at 1–3 M vocoder parameters. [S11] | Main path |
| Flow matching / consistency / drifting | Pocket published training code in August 2026 and its drifting update on 28 September 2026. The one-step head predicts a latent inside an autoregressive, approximately 100M-class system with a codec; it is not a complete 3 MB TTS. Audio-only pairs can train accessible latent targets, but its depth-distillation path needs its own accessible teacher. ZipVoice similarly reduces inference evaluations while retaining 123 M parameters plus vocoding. Neither proves this tiny budget. [S12] | Later ablation |
| BitTTS / ternary training | Reports 4.39 MB indexed ternary storage versus 25.66 MB FP32, with MOS 3.09 versus 3.75, a 0.66 decrease (30 sentences, 15 evaluators). Its RTF restores indexed weights and does not prove native ternary kernels or 4.39 MB RAM. No official training-code/weight release was identified. Retain mixed precision first. [S13] | Compression experiment |
| Selective QAT | Train against the exact rounding/clipping and activation rules that the final engine implements. Modern TorchAO exposes QAT components, but its low-bit kernel support is backend-specific; it is not a turnkey WASM export guarantee. [S14] | After float baseline |

**Impact:** picking a method based only on “one-step”, “1.58-bit” or parameter count can create a larger runtime, a weaker voice or a training dependency the API cannot satisfy.

**Proposed correction:** first prove a direct acoustic model. Only then compare a small conditional residual flow/refiner on the same mel target with 1, 2 and 4 inference evaluations, matched total deployed bytes and measured CPU work. Train that refiner using sampled noise and actual mel data; a one-step consistency/drifting objective requires its own verified recipe. If it does not beat the direct model on blind quality at the same resource envelope, remove it.

**Exact edit:** future `experiments/ablation_registry.yaml`; each experiment records its hypothesis, changed component, inference evaluations, parameters, bytes, data version and stopping rule. Current code replacement is not applicable. **Why this helps:** recent research becomes a falsifiable experiment rather than an unearned improvement claim.

### Finding 3 — Three concrete architecture budgets fit the requested scale

**Status:** Calculated proposal; not trained or exported.

Use this inference graph:

```text
text + language -> normalization -> phoneme IDs
  -> embedding + 3 residual conv blocks + forward GRU
  -> duration predictor -> length regulator
  -> frame prosody: log-F0, voiced probability, log-energy
  -> mel predictor -> harmonic source + spectral vocoder -> iSTFT -> PCM
```

The model has one fixed speaker. It does not need a speaker encoder, speaker lookup table, PL-BERT, a large language model or a neural audio tokenizer at inference. One speaker still has variable intonation, tempo and emotion; removing speaker identity machinery is not a reason to flatten prosody.

| Component<br> | Small S<br> | Quality Q, recommended first<br> | Multilingual M<br> |
| :---: | :---: | :---: | :---: |
| Phone embedding / text width | 256 symbols / 128 | 256 / 160 | 256 / 192 |
| Text convolutions | 3 × kernel 5 | Same | Same |
| Forward GRU / projection | 96 → 128 | 128 → 160 | 128 → 192 |
| Duration predictor | 2 × kernel 3, text width; scalar log-duration | Same pattern | Same pattern |
| Length regulation features | Repeated token embedding, within-phone position, log-duration | Same | Same |
| Prosody predictor | Width 96; 3 × kernel 5; 3 outputs | Same | Same |
| Mel predictor | Width 176; 4 × kernel 5; 100 outputs | Width 192 | Width 224 |
| Vocoder | Width 192; inner 576; 5 ConvNeXt blocks | Width 224; inner 672; 6 blocks | Width 256; inner 768; 6 blocks |
| Spectral path | 102-channel mel/F0/voicing input, kernel-7 embedding; harmonic-STFT projection; 1,202-channel spectral output | Same | Same |
| Language conditioning | Reserved table 8 × 32; project to text width and add to tokens | Same | Same |
| Exact proposed parameter count | 2,997,082 | 4,191,930 | 5,395,834 |
| Raw tensor bytes, proposed mixed precision | 3,650,264 | 5,116,840 | 6,593,032 |
| Planning allowance, including 4% format/scales | 3.80 MB / 3.62 MiB | 5.32 MB / 5.08 MiB | 6.86 MB / 6.54 MiB |

**Calculation assumptions:** all layers have bias; residual convolution blocks have affine LayerNorm; GRU has three gates and two bias vectors per gate; ConvNeXt has depthwise kernel 7, affine LayerNorm, two pointwise projections and channelwise layer scale. Text, duration and prosody matrices are provisionally int16; other matrices int8; bias, normalization and layer-scale values float32. The harmonic source and FFT have buffers rather than learned parameters. Eight language slots are a small capacity allowance, not a claim that eight languages will work. No dynamic style predictor is included. Scales, manifests, padding and constants must be counted by the actual exporter; the 4% is an allowance, not an exact serialized file size.

The Q stage counts are text 558,400; duration 154,721; prosody 155,043; mel 790,756; vocoder 2,527,474; language conditioning 5,536. These sum to 4,191,930. Increasing the vocabulary from 256 to 384 adds 128 × text width embedding parameters, plus precision-dependent bytes. The count uses dense convolution matrices `kernel × input × output`, GRU matrices `3 × hidden × (input + hidden)` plus `6 × hidden` biases, affine LayerNorm `2 × width`, and ConvNeXt layer scale `width`; residual connections add no learned parameters. Do not silently discard phonemes to preserve a round size target.

**Design details:** use 24 kHz mono, 100 HTK mel bands, FFT/window 1,200, hop 300 and natural-log mel features. Freeze and version the exact mel filter, window convention, centering, padding, floor and normalization statistics. Eight harmonics with a Nyquist mask and persistent phase are a starting point. A pure Vocos variant without the harmonic projection is a useful ablation: it removes both parameters and source-processing work but may weaken pitch fidelity.

For one default style, omit trainable FiLM or fold constant affine conditioning at export. Optional style tags or a small text-to-prosody residual predictor can be added only after the base model works; account for their weights and their effect on streaming context. Larger models are not automatically better: data and losses can remain the bottleneck.

**Impact:** the plan has an implementable byte envelope instead of equating 3 M parameters with 3 MB. Q is a modest quality-first increase; M is approximately 1.8 times Ito's main blob, an explicit relaxed-size variant. S plus selective int4 can explore approximately 3 MB, but that is a compression target, not a calculated final file or promised quality level.

**Exact edit:** future `models/acoustic.py`, `models/spectral_vocoder.py`, `configs/{s,q,m}.yaml`, `export/count_budget.py`. Enforce the parameter count in tests before training, then replace allowances with exporter measurements. Current fragment/replacement is not applicable.

### Finding 4 — Teacher corpus quality and coverage matter more than unlimited volume

**Status:** Proposed data contract; teacher-specific rights and quality remain unknown.

**Evidence:** audio-derived supervision is feasible [S08], while MFA documents that alignment likelihood alone is not a correctness score [S15]. The API must return faithful, consistent speech in the selected voice and languages. Neither an expensive teacher nor a large synthetic corpus guarantees those properties.

| Stage<br> | Proposed scope<br> | Exit condition<br> |
| :---: | :---: | :---: |
| Teacher audit | 200 diverse prompts per language; 2–3 renditions for selected prompts | Native-listener spot review, speaker consistency, transcript fidelity, pronunciation and controllable settings are acceptable; terms allow the intended training. |
| Pipeline pilot | 2–5 hours, mostly 2–10-second utterances | Alignment, feature extraction, tiny overfit test and export contracts work. Do not infer final quality from this pilot. |
| First monolingual corpus | 30–60 clean retained hours, approximately 18,000–36,000 utterances at six seconds each | Coverage and validation learning curves justify additional data. |
| Expanded corpus | 80–200 retained hours only if errors remain coverage-limited | New samples improve held-out error categories rather than duplicate easy text. |
| Two/three-language start | Approximately 30–60 retained hours per language, with balanced sampling | Each language passes its own pronunciation and identity checks. Equal hours are an initial design choice, not a minimum proven by a paper. |

**Prompt composition:** start with roughly 60% varied natural sentences, 20% difficult phonetic/lexical coverage, 10% numbers/dates/abbreviations/names and 10% questions, contrastive emphasis, emotion and longer contexts. Balance sentence lengths, punctuation and phoneme transitions. Exclude singing and extreme acting from the first target unless they are genuinely required. Use phoneme and diphone counts to select useful new prompts rather than generating unlimited near-duplicates.

Save one manifest record per rendition with original text, normalized spoken text, language/locale, phoneme IDs, speaker/voice identifier, teacher model/version, settings, request identifier, source rights, PCM hash, duration and extraction-tool versions. Never save credentials in that manifest. Track teacher version changes; otherwise a silent API upgrade can change the target distribution mid-training.

**Splits:** partition text before audio generation, approximately 90% train / 5% development / 5% held-out test. Group every rendition of the same text, translated variants, paraphrase families and templated near-duplicates together. Freeze a separate challenge suite of at least 500 prompts per language. Do not use it for quantization calibration or checkpoint selection. The split unit is the sentence family, not an audio file randomly selected from repeated generations.

**Prosody consistency:** one audio target per text is the simplest regression baseline. If multiple renditions differ strongly in speed or emotion, select a faithful representative or attach a reproducible style label. Training a deterministic mel regressor against conflicting renditions encourages average, flattened outputs. Prefer explicit neutral/conversational/question coverage to uncontrolled random emotional prompts. A teacher can be intentionally more expressive than the desired deployed voice, so curate the target rather than imitate every flourish.

**Quality filter:** reject corrupt/empty audio, clipping, repeated phrases, missing words, music, multiple speakers and unexplained identity shifts. Use ASR disagreement and speaker-embedding outliers as review signals, not unquestionable labels. A named entity that ASR gets wrong may be pronounced correctly. Preserve an audit trail of rejected samples and reasons. Normalize channels/sample rate deterministically; avoid aggressive denoising, time-stretching or per-clip loudness flattening that destroys the very prosody being learned.

**Impact:** low-cost API access helps only when the dataset is lawful, diverse and faithful. More copies of the same easy distribution waste GPU hours and can reduce useful expressivity.

**Exact edit:** future `data/manifest.py`, `data/sample_prompts.py`, `data/generate_teacher.py`, `data/filter_audio.py`, `data/split_corpus.py`. Implement deterministic IDs, resume-safe generation and deduplication before requesting volume. No API calls or paid generation were made by this audit.

### Finding 5 — Extract auditable targets and train in stages

**Status:** Proposed reproducible recipe; hyperparameters are starting hypotheses, not Ito's unpublished recipe.

#### 3.5.1. Audio-derived targets

| Target<br> | Concrete extraction<br> | Important check<br> |
| :---: | :---: | :---: |
| Phone durations | MFA with a compatible acoustic model and lexicon for each language; align the normalized spoken transcript; map its native phone labels deterministically to the student inventory. Label remapping does not infer missing sub-phone boundaries. [S15] | Word/phone coverage, OOVs, monotonic boundaries, silence placement and phoneme remapping; no forced alignment of a transcript the teacher did not actually say. |
| Frame durations | Convert phone boundaries to the 80-fps frame grid using monotonic rounding; reconcile the final endpoint exactly with mel length. | Duration sum equals frame count. Handle zero-length optional/silence tokens explicitly; merge/quarantine impossible alignments rather than inventing one frame for every character. |
| Pitch and voicing | Offline torchcrepe full with periodicity, Viterbi decoding and a silence mask; begin with a voice-appropriate range such as 50–550 Hz, then inspect extrema. [S16] | Octave errors, unvoiced gaps, breathy speech and creaky voice. Cross-check a subset with another permitted estimator/manual inspection. |
| Energy | Log RMS or log spectral energy on the same frame grid, with a documented floor. | Separate silence from low-energy voiced speech; use training-only statistics. |
| Mel spectrum | Fixed 24-kHz / 1,200 / 300 / 100-bin transform; preserve original audio for waveform loss. | Time origin and total frames match every duration, pitch and energy target. |
| Statistics | Speaker/language-aware diagnostics; training-only mean/std for log-F0 on voiced frames, energy and each mel bin. | No test leakage; retain physical units in metadata so inverse normalization is exact. |

MFA's remapper keeps the first alternative when a mapping is ambiguous; therefore use an audited deterministic mapping rather than assuming it chooses context-appropriate alternatives. [S15]

MFA's duration deviations, runs of very short intervals and speech likelihood help rank suspect alignments; they are not calibrated universal confidence probabilities. Initially inspect at least 100 alignments per language and every high-risk category. Validate a manually reviewed subset with a proposed median phone-boundary error target below 20 ms; review tail errors and word-boundary correctness separately. This is a project gate, not a published MFA guarantee. Re-align or exclude bad samples before scaling.

Pitch losses apply only to confidently voiced reference frames. Preserve the voicing mask when interpolating; never interpolate across a long unvoiced interval and turn it into a sustained tone. Align extractor timestamps to the chosen mel convention rather than merely resizing vectors to matching lengths.

#### 3.5.2. Losses and schedules

All coefficients below are provisional. Compute each term as a masked mean over its valid elements, normalize targets, log raw and weighted terms, and adjust from gradient scales and development results.

| Stage<br> | Initial setup<br> | Training objective and checks<br> |
| :---: | :---: | :---: |
| Tiny overfit | 32–128 clean utterances; FP32 debug path; fixed seeds | The acoustic model and vocoder must overfit this small set. Failure means inspect targets, masking and implementation before buying a longer run. |
| Acoustic warm-up | AdamW, lr 2e-4, betas (0.9, 0.98), weight decay 1e-4; 2,000-step warm-up, cosine decay; gradient clip 1.0; effective batch 32–64 length-bucketed utterances | Start with `Lmel + 0.2 Lmel_delta + 0.2 Lduration + 0.5 LF0 + 0.1 Lvoicing + 0.1 Lenergy`; evaluate every 2,000 steps. Plan 50k–150k updates, revisable after pilot timing and learning curves. |
| Ground-truth-conditioned vocoder | Separate generator/discriminators; AdamW lr 2e-4, betas (0.8, 0.99); batch 16–32 of 1–2-second crops plus receptive-field margins | Start with multi-resolution STFT and mel reconstruction; enable adversarial/feature-matching after approximately 5k stable updates. Plan 100k–250k generator updates. |
| Predicted-acoustics adaptation | Keep reference durations for frame-aligned supervision; progressively replace ground-truth pitch/energy/mel inputs with detached predicted features on that same grid | Reduce train/inference mismatch without corrupting temporal correspondence. Prefer out-of-fold or a dedicated training-fold set of predicted acoustics; never optimize on development/test outputs. Retain some clean conditioning to avoid forgetting. |
| Joint fine-tuning | lr 1e-5–5e-5; approximately 10k–30k updates; EMA candidate weights | Freeze or slow the discriminator as needed; use reconstruction plus perceptual/adversarial losses; retain duration/prosody supervision. Listen for buzz, consonant loss and pitch collapse. |
| Quantization-aware fine-tuning | Calibrate first, then fake quantization; lr approximately 1e-5; 5k–20k updates | Match exact deployment numerics; keep an unquantized reference and compare exported outputs, not only fake-quant PyTorch outputs. |

`Lmel` is masked L1 on standardized log mel; `Lmel_delta` is L1 on adjacent-frame differences; `Lduration` is Huber loss on log duration for valid phones; `LF0` is Huber/L1 on standardized log-F0 on voiced reference frames; `Lvoicing` is binary cross-entropy; `Lenergy` is Huber/L1 on standardized log energy. The duration target and exponential inverse must use the same convention, either log(d) with a positive-duration mask or log(1+d), never one on each side.

For vocoder training, a proposed initial objective is `Ladv + 2 Lfeature_match + 10 Lmel_wave + LMRSTFT`. Use multi-period discriminators with periods 2, 3, 5, 7 and 11 plus multi-resolution spectral discrimination, all training-only. MR-STFT may use FFT sizes 512, 1,024 and 2,048 with corresponding quarter-window hops; average spectral-convergence and log-magnitude terms. These analysis transforms can differ from the model's 1,200/300 synthesis transform. Their coefficients require ablation; adversarial loss can improve texture while making pronunciation worse.

**Critical alignment safeguard:** predicted durations change the time grid. Do not compare their mel or waveform sample-by-sample with an unwarped reference. Keep ground-truth duration expansion in the reconstruction branch; use a separately evaluated free-running branch for predicted durations. If a later experiment introduces differentiable resampling, phone-local warping or alignment-aware loss, implement and validate that correspondence explicitly. Do not describe scheduled duration substitution as ordinary teacher forcing.

**Critical waveform safeguard:** a harmonic source can have arbitrary initial phase and noise. Raw sample L1 can punish two perceptually equivalent waveforms. Prefer spectral, mel and discriminator feature losses; reserve sample-wise losses for deliberately phase-aligned targets. Evaluate streaming/offline equality separately under an identical seed.

Use BF16 for supported GPU matrix operations, FP32 for numerically sensitive losses, normalization and spectral math, and deterministic float reference tests. Checkpoint model, optimizer, scheduler, EMA, RNG, data manifest hash and exact configuration; retain a best-development checkpoint and recent recovery checkpoint. “Epochs” alone do not specify a comparable training budget across corpus sizes.

**Impact:** bad alignments or mismatched losses can overwhelm any benefit from a more recent architecture. Separating acoustic and vocoder diagnosis makes a failed run repairable.

**Exact edit:** future `data/align.py`, `data/extract_features.py`, `training/{train_acoustic,train_vocoder,finetune_joint}.py`, `training/losses.py`, `tests/test_target_alignment.py`. Current fragments are not applicable. **Production verification:** all student training stages are not run.

### Finding 6 — Multilingual means language coverage, not merely a language embedding

**Status:** Proposed capability; no multilingual student demonstrated.

Use explicit locale identifiers, for example `en-US`, `fr-FR` and `es-ES`, in the manifest and public API. Map these to each phonemizer's own supported voice code, for example `en-us`, `fr-fr` or `es` only after enumerating and testing that build. The API's BCP-47 locale and the phonemizer's implementation-specific name are separate fields. Reject unsupported locales rather than falling back silently to English.

Build a versioned union phoneme inventory, preserving stress, vowel length, word/punctuation boundaries and language-specific contrasts. Do not copy Ito's English symbol set and assume it covers another language; its current text conversion explicitly uses `en-us` and skips unknown symbols. The new implementation should fail a corpus check when a non-ignored phone has no ID. [S05]

| Issue<br> | Required design<br> |
| :---: | :---: |
| French vs English pronunciation | Separate number/date/abbreviation normalization, lexicons, liaison/elision treatment and stress conventions; inspect teacher realizations rather than forcing a dictionary's sole pronunciation. |
| Tonal languages | Preserve lexical tone information in tokens or features and train on tone contrasts. A small language embedding cannot recover information removed by G2P. |
| Non-Latin scripts | Verify segmentation and grapheme-to-phoneme support; include script-specific punctuation, numerals and normalization tests. |
| Shared speaker identity | Confirm the teacher preserves the intended voice across languages. Speaker similarity tools can be accent/language-sensitive; use native listening as well. |
| Training balance | Sample language l with probability proportional to `hours_l^0.5`, then cap large-language domination; compare against uniform-language sampling. Within each language, retain rare-phone and length coverage. |
| Code switching | Treat as a separate capability. Train language-labelled spans and switch-boundary examples; untrained mixing is out of distribution. |

First validate one language, then add a second while retaining a frozen monolingual control. Evaluate both languages separately before a third. If the same byte budget produces negative transfer, compare per-language acoustic front ends with a shared single-voice vocoder, or separate monolingual packages. Report total installed bytes when multiple packages are installed; one downloaded voice pack and the combined package are different products.

**Impact:** adding languages barely increases the embedding table but can substantially increase the learned acoustic/prosodic burden. No fixed “MB per language” law is supported. The choice between S/Q/M should follow measured regression and pronunciation quality.

**Exact edit:** future `text/{normalize,phonemize,inventory}.py`, `configs/languages.yaml`, `data/language_sampler.py`, `tests/test_language_coverage.py`. **Why this helps:** it prevents an apparently small multilingual model from quietly dropping phones or adopting the wrong accent.

### Finding 7 — Quantization and streaming must be designed for the actual runtime

**Status:** Export/runtime plan supported by partial experiments, not an end-to-end deployment.

#### 3.7.1. Quantization sequence

| Step<br> | Concrete choice<br> | Reject when<br> |
| :---: | :---: | :---: |
| Float reference | Train and save full-precision checkpoint; establish baseline audio and intermediate tensors. | Float model already fails quality gates. |
| Mixed int8/int16 | Per-output-channel weights; int8×int8 accumulation in int32 only after proving the dot-product bound. Use safe wider/float or plane-decomposed accumulation for int16 paths; preserve sensitive pitch/duration/GRU and spectral math at higher precision. | Duration rounding, voicing or pitch changes materially. |
| Calibration | 1,000–5,000 training-only utterances, balanced by language, length, rare phones and extreme but supported pitch/energy; deterministic activation capture. | Scale saturation or outlier behavior is hidden by only neutral short prompts. |
| Selective int4 | An Ito-informed ablation starts with large internal vocoder pointwise matrices, group size 32; compare GPTQ/PTQ and QAT. Protect the final spectral projection and pitch path when sensitive; also compare acoustic-only compression. | Bytes saved are offset by unpacking overhead, larger scratch, quality loss or slower CPU execution. |
| Ternary experiment | Only after the working mixed-precision model; apply selectively and retrain. | “1.58-bit” is achieved only in an ideal entropy calculation, or deployment widens all weights and loses the benefit. |

BitTTS found vocoder quantization particularly damaging, so the internal-vocoder int4 path is an Ito-informed hypothesis, not a universally preferred order. Increasing Q's final spectral projection from int8 to int16 adds 269,248 raw weight bytes; to FP32 adds 807,744. Recalculate the deployed total when choosing that protection.

Ito already implements group-32 int4 with metadata/padding and on-the-fly expansion to equivalent int8 arithmetic; it reports approximately 0.53 bytes per weight before row padding, not exactly 0.5. The exporter must count group scales/zero points, alignment, nonquantized tensors and language assets. Weight precision is not activation precision. [S03, S04, S14]

**Accumulator contract:** define weight and activation ranges, dot-product length, bias representation, zero-point corrections and rescaling for every kernel; include bias and correction terms in the overflow bound. For example, a width-160 kernel-5 convolution has 800 products; `800 × 32767 × 127 = 3,329,127,200` exceeds signed int32. An int16-weight path is therefore not automatically safe with int8 activations and int32 accumulation. Use int64/float accumulation, smaller bounded partial sums, or int8-plane decomposition with a safe recombination step; verify extreme-value vectors against an int64 reference. Fake quantization must reproduce that final numerical contract. This changes runtime work even when serialized weight bytes stay unchanged.

Do not assume TorchAO, ONNX Runtime or a CUDA low-bit result supplies matching WASM kernels. A conservative runtime is an original C/C++ kernel set compiled with Emscripten SIMD, with an independently tested scalar fallback. Fuse linear/convolution paths when verified. Implement normalization, GRU state, harmonic phase and FFT explicitly. ONNX Runtime Web is a useful baseline/export probe; verify each operator and stateful streaming behavior before choosing it. [S17–S19]

#### 3.7.2. Streaming contract

Use a bounded per-stream state: GRU hidden state, text-convolution context, frame-convolution rings, duration remainder, oscillator phase, seeded noise generator, FFT overlap and output ring. Reset all of it between unrelated utterances. Preserve it across chunks of the same utterance. Version the state layout.

For the proposed kernels, text convolution right context is 3 × 2 = 6 phones; duration prediction adds 2 more phones, so finalized durations may require up to eight future phones. For audio-frame blocks use right padding one: prosody contributes three frames, mel four, vocoder embedding one plus five/six blocks. S therefore has 13 neural lookahead frames, Q/M 14, before accounting for source/STFT/iSTFT alignment. Reserve approximately another three synthesis frames initially and prove the actual dependency graph. At 12.5 ms/frame, 16–17 frames represent 200–212.5 ms of future acoustic context. This is not a measured latency: when text is already available, future acoustic features can be computed ahead, while streaming text may actually need to wait for future words.

Use an initial 8–12-frame PCM chunk, then 16–24 frames if profiling supports it. Include pipeline fill and playback scheduling in first-audio measurements. A fast first tiny chunk followed by an underrun is not successful streaming. Avoid whole-sentence pooling, bidirectional recurrence or sentence-position features requiring a known final length in the strict incremental mode. Offer sentence-buffered mode separately if its prosody gain justifies waiting for punctuation.

The FFT length 1,200 is not a power of two: choose and test a mixed-radix FFT implementation, or change the training/export/runtime transform together. Do not silently substitute 1,024 at inference. Harmonic phase, F0 interpolation, boundary padding and overlap-add must agree across full and chunked evaluation. Test chunk sizes 1, 2, 3, 5, 8, 16 and 24 with identical noise/phase, including final flush and cancellation.

#### 3.7.3. Memory, package and actual evidence

Cloudflare's current limits page reports 128 MB per isolate including JavaScript and WASM allocations, shared across concurrent requests; a 64 MiB Worker script limit; and 10 ms free-plan CPU versus a paid HTTP default of 30 seconds, configurable up to five minutes. These are separate constraints. A tiny model does not make neural synthesis fit 10 ms. [S20]

| Item<br> | Evidence / proposed budget<br> |
| :---: | :---: |
| Previous text-front experiment | Four English normalization/phonemization/tokenization cases passed in local workerd with Ito's 178-symbol mapping; no unknown symbols in those four cases. This is narrow English coverage only. |
| Previous phonemizer cost | First local test approximately 218 ms; the 101-loop test implies approximately 16 ms per additional call on that host. Its compiled JavaScript eSpeak heap was 16 MiB, plus data and code. |
| Previous synthetic WASM kernel | 2,613,980,160 repeated multiply-accumulates: approximately 0.189–0.203 s SIMD, 2.316–2.451 s scalar, equal checksums. Synthetic repeated-dot work, not a complete model with real memory access and nonlinear/spectral processing. |
| Complete synthesis | Not run in that experiment: no compiled Ito WASM pipeline, no generated Ito audio and no Cloudflare deployment measurement. Earlier full-speed ranges such as 5–20× real time SIMD remain hypotheses and are not acceptance evidence. |
| Known-memory accounting | Prior estimates were approximately 5.08 MiB core buffers and approximately 22 MiB including phonemizer/data. Total isolate peak, initialization copies and concurrent requests were not measured. |
| Q runtime planning | Approximately 5.3 MB packed weights; avoid a full FP32 dequantized copy of roughly 16.8 MB. Allow 16–24 MiB phonemizer heap/assets, 4–12 MiB bounded model scratch/state, and 1–4 MiB PCM/transport buffers; JavaScript/runtime overhead and cold-load duplicates remain additional. |
| Acceptance memory gate | Target measured peak below 96 MiB per isolate at supported concurrency, leaving margin below the platform limit. First validate one active synthesis; test overlapping requests and apply admission control. This is a proposed engineering gate, not an observed footprint. |

Store large versioned voice assets outside application source, verify size and SHA-256 before loading, and publish static binaries through the workspace's permitted static-asset route. Keep source code and manifests in GitHub; do not commit generated model binaries or benchmark artifacts. Account for fetch buffers, decompression and WASM copy peaks. In the browser, run synthesis off the UI thread and feed an AudioWorklet or equivalent bounded playback queue; browser runtime memory is measured independently from Worker memory.

**Exact edit:** future `export/{pack,validate}.py`, `runtime/{engine,quant_kernels,fft,stream_state}.cc`, `bindings/{browser,worker}.ts`, `tests/{test_export_parity,test_streaming,test_memory}.py`. **Production verification:** not run. This audit authorizes neither deployment nor paid hosting.

### Finding 8 — Define “better than Ito” before selecting the winning checkpoint

**Status:** Required future evaluation; no superiority result exists.

**Evidence:** Ito's published human sample is too small to establish a general quality ranking [S01]. Modern TTS listening-study analysis accounts for repeated listeners and repeated prompts rather than treating every rating as an independent experiment. [S21]

Use a frozen diagnostic ladder: teacher audio; vocoder reconstruction from reference mel/F0; student using reference durations; fully predicted float student; exported quantized student; and Ito's shipped main-int8 system. This separates teacher limitations, vocoder reconstruction loss, acoustic-model errors, duration/prosody errors and quantization/export regressions.

| Evaluation<br> | Proposed protocol / acceptance gate<br> |
| :---: | :---: |
| Primary human quality | Blind paired naturalness preference on unseen, identical texts; randomized system/order; native or fluent listeners in the evaluated language. Pre-register a worthwhile target of at least 55% preference for the student, with the lower 95% confidence bound above 50%. If the claim requires evidence of at least a five-point population advantage, require the lower bound above 55% instead. |
| Statistical unit | Account for both listener and prompt clustering, using a crossed-effects preference model or an appropriate two-way bootstrap. Do not calculate a naive binomial CI over correlated votes. Specify treatment of ties in advance. |
| Sample size | Pilot approximately 40 prompts × 6 judgments, then determine definitive size through power simulation. A planning design is 200 prompts × 12 judgments = 2,400 paired judgments per language, spread across approximately 60 listeners; this is not a guaranteed-powered sample. |
| MOS / CMOS | Secondary naturalness MOS with 95% intervals and paired comparison MOS where useful. Analyze ordinal scores appropriately; do not select whichever metric happens to be significant. Correct for planned multiple model/language comparisons. |
| Intelligibility | Freeze ASR version and normalization; report WER and, where appropriate, CER per language on at least 500 challenge prompts. Proposed noninferiority gate: no more than +1 percentage point absolute WER versus the agreed baseline, with a paired interval supporting the margin. Audit ASR disagreements manually. |
| Pronunciation | Native review of names, rare words, numbers, dates, acronyms, stress/tone and minimal pairs. Proposed gate: no new systematic phone omission or language-switch error. Report category failure counts, not only mean WER. |
| Speaker identity | Independent permitted speaker-embedding similarity plus blind identity assessment against the user's teacher voice. Calibrate against within-teacher variation; no universal cosine threshold is assumed. Similarity to Ito's different speaker is not the objective. |
| Prosody | Questions, emphasis, clause boundaries, long-sentence pacing, expressive tags and supported speaking rates; inspect F0 range, voicing error, duration distributions and native-listener preferences. Automatic pitch agreement is diagnostic, not the whole quality score. |
| Robustness | Empty input, unsupported language, rare Unicode, long text, abbreviations, repeated punctuation, short fragments, OOD vocabulary and explicit code-switch cases. Define failures and count omissions, repetition, truncation, silence and nonfinite samples. |
| Quantization regression | Exported model compared with its float parent. Proposed noninferiority margin: no worse than −0.10 MOS with a suitably powered interval, no new systematic pronunciation failures, and duration/pitch diagnostics within predeclared tolerances. Small samples cannot establish this narrow margin. |
| Runtime | Actual weight/package bytes; cold and warm first-audio p50/p95; full-sentence CPU and wall-clock RTF; underruns; peak memory; cancellation and concurrency. Proposed Q target on a named target CPU: warm p95 RTF ≤0.5, cold/warm latency reported separately, isolate peak <96 MiB at supported load. |

Normalize playback gain consistently, with no pitch/time manipulation. Retain native clipping/loudness diagnostics separately. Freeze the primary endpoint, sample size, exclusion rules, model versions and analysis before the definitive test; do not repeatedly inspect a test set until a desired result appears. If an interval is inconclusive, report that result and design a new preregistered study rather than declaring a win.

**Voice and language caveats:** a different speaker is a real confound. The valid external claim is “listeners preferred this deployed voice/system to the specified Ito voice on this test,” not “our architecture is universally superior.” A same-target-voice architectural comparison requires independently trained, rights-compatible controlled baselines. Ito is English: evaluate an English-capable student against Ito in English. For a French-only student, establish quality against its French teacher/reference and an appropriate French baseline; comparing French to Ito's English is not a valid superiority test. Do not coerce Ito into unsupported languages or claim a multilingual win from English results alone.

**Stopping decision:** if Q float quality fails, diagnose teacher/data/alignment/vocoder before compressing. If Q wins but S does not, keep Q rather than advertise an unsupported 3 MB win. If an additional language fails, ship only the languages that passed. A negative result is useful evidence for the next experiment.

**Exact edit:** future `evaluation/{suite,render,metrics,listening,statistics}.py`, `evaluation/preregistered_protocol.yaml`, `tests/test_runtime_acceptance.py`. **Production verification:** all student quality and performance acceptance tests are not run.

### Finding 9 — Budget cash for measured GPU time and storage, not fictitious engineering invoices

**Status:** Official unit prices checked; training-hour quantities are estimates.

The assistant can perform engineering work, so this estimate does not insert a paid development-team fee. It covers GPU rental and storage only, in USD before applicable tax. Teacher API use is assumed to have no additional cash cost under the user's stated premise; that assumption does not establish training rights. Human listening recruitment, if paid, is outside this compute/storage estimate and must be priced separately before spending.

RunPod's official page, updated 27 September 2026 and checked 10 October, lists A100 PCIe/SXM 80 GB at $1.79/hour and RTX 4090 24 GB at $0.89/hour. Availability and actual checkout conditions can differ. Standard network storage below 1 TB is $0.07/GB/month; container/volume disks use different rates and idle volumes can continue to cost money. [S22, S23]

| Experiment envelope<br> | GPU-hour assumption<br> | Cash calculation, excluding API/listeners<br> |
| :---: | :---: | :---: |
| Pipeline pilot | 5–15 hours | A100 $8.95–26.85 or 4090 $4.45–13.35, plus provisioned storage. |
| First serious monolingual candidate | 50–150 hours including feature jobs, training, evaluation and export checks | A100 $89.50–268.50 plus $7–21 for 100–300 GB held one month: approximately $100–300. |
| Two or three controlled trials | 120–320 aggregate hours, reusing corpus, extracted targets and useful checkpoints | A100 $214.80–572.80 plus approximately $14–28 storage: a planning envelope around $250–600. Not three guaranteed full from-scratch runs. |
| Broader multilingual exploration | 150–450 hours, highly dependent on retained hours and re-use | A100 $268.50–805.50 plus storage; approximately $300–850 as a separate scenario, not a promised cost ceiling. |

A 4090 can be economical when batches fit 24 GB, but the same number of GPU-hours is not guaranteed on different hardware. Benchmark complete generator/discriminator steps, feature extraction and data loading. Parameter count alone does not predict training speed or memory; activations and discriminators can dominate.

**A measurable cost formula:** `training hours = sum(stage updates × measured seconds/update) / 3,600`, plus preparation, validation, failed/restarted jobs and export evaluation. For illustration, 330,000 combined updates at an actually measured 0.8 s/update would take 73.3 GPU-hours, or $131.27 on the quoted A100. This 0.8-second number is hypothetical, not a benchmark. Time a 1,000-step pilot after warm-up before projecting a run. Reserve 20–30% cash headroom and stop at the separately approved spend cap.

**Storage arithmetic:** 24-kHz mono PCM16 is 172.8 MB/hour; 50 hours is 8.64 GB and 200 hours 34.56 GB. A 100-channel float32 mel cache at 80 fps adds 115.2 MB/hour, or 5.76/23.04 GB respectively. Add original API files, pitch/alignment data, training snapshots, temporary files and rejected samples. A 100–300 GB allocation is plausible for the first experiments but must be sized from the actual manifest; do not duplicate large uncompressed caches unnecessarily.

**Checkpoint discipline:** retain resumable recent and best checkpoints, stop idle compute, and deliberately decide what persistent storage remains after a trial. A run is not worth extending just because it is cheap: plateauing validation and recurring alignment errors should trigger diagnosis.

**Exact edit:** future `training/profile_step.py`, `ops/budget_plan.json` and `ops/run_manifest.json`; no account setup, GPU rental, paid API call, paid evaluation or recurring charge was authorized or initiated by this research publication. Training remains a separate next action.

### Finding 10 — Licensing and implementation gates determine the usable result

**Status:** Established licensing distinctions; teacher-specific clearance pending.

Ito's source code is GPLv3. Its published voice weights are CC BY-NC-SA 4.0 with additional model terms; those terms explicitly address derived weights and commercial training on Ito outputs. Retraining, pruning or quantizing those weights does not by itself remove their conditions. The project's sample audio is also covered by its stated model/audio licensing. [S06, S07]

An original implementation trained on independently authorized data is a different route from adapting Ito's source/weights. That distinction is not a blanket legal guarantee. If code is copied, translated or adapted from GPL components, applicable obligations require review. A generic architecture idea and a copied implementation are different things. Even a newly trained model still depends on teacher terms, voice/data rights and the licenses of incorporated code and assets. eSpeak/G2P, FFT, alignment models, speaker encoders, pretrained checkpoints and runtime libraries require a separate inventory.

| Gate<br> | Required decision/evidence<br> |
| :---: | :---: |
| Teacher and voice | Identify API provider/model/plan, intended voice and target languages; verify the specific terms allow the intended model training, distillation, distribution and commercial use. “You own the generated audio” alone is not sufficient evidence of all these permissions. |
| Original vs warm-start | Original S/Q/M training preserves the requested own-model path. An optional Inflect adaptation can be a faster experimental control, but it is a fine-tuned existing model with inherited conditions, not an original model from scratch. |
| Code provenance | Record licenses and revisions. If a permissively licensed implementation is desired, implement from the published design and permitted components without copying restricted code; obtain qualified review where distribution obligations are material. |
| Voice consent | Verify authorization for the source voice and use; do not promise that model ownership eliminates impersonation/publicity concerns. |
| Release contents | Publish only supported languages, tested rates/styles, measured footprint and evidence-backed quality statements. Include failure modes and provenance in the model card. |

The selected references demonstrate why license labels cannot be generalized: Inflect states Apache-2.0 for its original code/weights with third-party exceptions; sanoTTS has an explicitly scoped MIT runtime exception while other parts use GPL; Pocket separates code, model and reference-voice conditions. BitTTS's paper is not an identified licensed training-code release. [S09, S10, S12, S13]

#### 3.10.1. Implementation handoff

All paths below are proposed source modules. The implementation task should choose its repository and environment before creating them.

| Work package<br> | Source modules and contract<br> | Completion evidence<br> |
| :---: | :---: | :---: |
| Reproducibility | `configs/*.yaml`, `data/manifest.py`, dependency lock, `docs/model_card.md` | Config/schema validation; immutable data/split hashes; model and dependency revisions; no secrets in source. |
| Teacher corpus | `data/{sample_prompts,generate_teacher,filter_audio,split_corpus}.py` | Resume-safe generation; exact voice/settings; retained/rejected counts; no train/dev/test overlap by text family. |
| Text and targets | `text/*.py`, `data/{align,extract_features}.py` | Per-language phoneme coverage; reviewed alignments; exact frame agreement; train-only normalization statistics. |
| Student training | `models/{acoustic,spectral_vocoder}.py`, `training/*.py` | Exact parameter assertion; tiny-set overfit; float baseline; per-language learning curves; free-running audio review. |
| Compression | `export/{count_budget,pack,validate}.py` | Exact tensor bytes, scale metadata and quantization spec; dequantization checks; exported intermediate/audio parity. |
| CPU runtime | `runtime/*.cc`, `bindings/*.ts` | Scalar reference; SIMD equivalence; bounded streaming state; final flush/cancel tests; no global state shared across voices/requests. |
| Evaluation | `evaluation/*.py`, frozen prompt sets and protocol | Blind paired results with intervals; WER/CER/identity/prosody diagnostics; p95 timing, peak memory and byte accounting. |

**Suggested first implementation order:** lock teacher rights/languages and test text processing; build the 2–5-hour pilot; train Q float and an oracle-conditioned vocoder; fix alignment/prosody errors; test exported mixed precision; compare S and selective int4; add a second language; run the definitive quality/runtime evaluation. The first successful milestone is a reproducible small voice, not a superiority headline.

**Current fragment / replacement:** not applicable throughout this prospective audit. The table supplies concrete new module boundaries and observable tests without inventing existing source locations. No code modification or production release is represented as completed.

## 4. Preserved History

This is the first assessment of this technical research subject. There is no earlier review or user-edited technical report to overwrite. Earlier narrow runtime experiments are incorporated only as bounded evidence in section 5, without turning this document into an activity journal.

## 5. Verification

### 5.1. Checks and remaining validation

| Check<br> | Expected result<br> | Status<br> | Evidence / limitation<br> |
| :---: | :---: | :---: | :---: |
| Read repository rules and technical template | Apply correct scope, publication rules and report structure | Passed | Repository and master AGENTS.md, TECHNICAL-AUDITS.md, technical template and audit README were inspected. |
| Inspect Ito source at recorded revision | Verify baseline graph, sizes, precision and public-training boundary | Passed | Source and host-log evidence listed below; not a rerun of the author's training/board experiments. |
| Read recent primary research and code | Distinguish deployable size, training access and reported quality | Passed | Inflect, sanoTTS, BitTTS, Pocket and ZipVoice claims checked against primary sources; no independent replication is implied. |
| Parameter/byte arithmetic | Stage totals equal proposed graph counts | Passed | A local deterministic formula calculation produced S 2,997,082; Q 4,191,930; M 5,395,834 parameters. Tensor byte totals are specified in Finding 3; a real model/exporter still must match them. |
| Prior local workerd text tests | Match four English normalization/phonemization cases | Passed | Existing local test output reread; four cases pass with no unknown symbols. No broad pronunciation or multilingual validation. |
| Prior local synthetic WASM kernel | Matching scalar/SIMD checksums | Passed | Existing three-run output reread; timings and scope in Finding 7. This is not real model inference. |
| New student training and audio | Reproducible Q/S/M checkpoints and correct synthesis | Not run | No paid training or implementation was performed. |
| Full WASM/browser/Cloudflare synthesis | Complete streamed audio, real latency and RAM | Not run | No full model build, weights-enabled test or deployment from this audit. |
| Blind superiority / noninferiority study | Predefined quality, intelligibility and compression gates | Not run | No listener panel or new student samples exist. |
| Teacher-specific training rights | Identified provider, terms, voice authorization and permitted distribution | Not run | Teacher API and intended voice are not specified; generic output access is not clearance. |
| Official GPU/storage price check | Current unit prices and separately labelled hour assumptions | Passed | RunPod public pricing/documentation; checked 10 October 2026. No purchase. |
| Source read fallback | Record native failures without claiming unperformed recovery | Passed | Primary sources used were available through native web/GitHub reads. One obsolete TorchAO documentation URL returned an internal fetch error; its current official API documentation and repository were read instead. The Pocket blog body was insufficient; retrieved code/configuration and its release PR supplied the substantive evidence. Universal scraper tool/authentication was unavailable and was not attempted. |

No focused pass above implies a full system pass. The open training/evaluation items are clearly specified future validation of the proposed model, not missing commercial research obligations.

### 5.2. Source evidence

Sources were checked on 10 October 2026. Public project metrics are attributed reports, not measurements reproduced by this audit. Code references below point to the inspected revisions where available. Research search results were followed to primary documentation or author repositories; secondary rankings were not used as proof.

| ID<br> | Primary source and exact evidence<br> | Retrieval / interpretation<br> |
| :---: | :---: | :---: |
| S01 | [Ito README, inspected revision](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/README.md): listening tests, parameter/size summary and nonpublic training boundary; [front.py lines 1–137](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/ito/front.py#L1-L137). | Native GitHub read succeeded. Published comparisons are author-reported and voice-specific. |
| S02 | [vocoder.py lines 1–77](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/ito/vocoder.py#L1-L77), [layers.py lines 1–110](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/ito/layers.py#L1-L110), [style predictor](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/ito/stylepred.py). | Native reads succeeded. Source establishes convolutional, harmonic, phase and Fourier behavior; dimensions are taken from the deployed log, not constructor defaults. |
| S03 | [Main host test](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/results/chip/host_test_a8.log), [int4 host test](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/results/chip/int4/host_test_a8_female_int4.log), [light host test](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/results/chip/int4/host_test_a8_female_light.log). | Native reads succeeded. Exact blob sizes/configuration and the author's streaming checks; this audit did not execute those engine tests. |
| S04 | [Blob format lines 1–51](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/esp32/BLOB_FORMAT.md#L1-L51), [ESP32 README lines 81–93](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/esp32/README.md#L81-L93), [portable engine](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/esp32/engine/itofs.c). | Native reads succeeded. Supports constant FiLM precomputation, GPTQ/int4 group layout and the nonpublic exporter. |
| S05 | [Ito English frontend lines 1–77](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/ito/text.py#L1-L77). | Native read succeeded. Explicit English locale, normalization and unknown-symbol handling. The new multilingual design intentionally requires stronger coverage checks. |
| S06 | [Ito code license](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/LICENSE), [weight license](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/models/LICENSE-WEIGHTS). | Native reads succeeded. Code and weight licenses are distinct; no legal clearance is inferred. |
| S07 | [Ito model terms](https://github.com/lokutor-ai/ito/blob/b0c3daf0137d2f1fc99b30683196ec5454e989d9/models/TERMS.md). | Native read succeeded. Relevant restrictions on commercial weights/output use and competing-model training are explicit. |
| S08 | [FastSpeech 2 author project](https://speechresearch.github.io/fastspeech2/), [paper](https://arxiv.org/abs/2006.04558). | Native primary read succeeded. Foundational waveform-derived supervision; the small architecture and numerical schedule here are new proposals. |
| S09 | [Inflect Nano v2 official model card](https://huggingface.co/owensong/Inflect-Nano-v2), [official export limitations](https://huggingface.co/owensong/Inflect-Nano-v2/blob/main/docs/EXPORTS.md), [toolkit scope lines 3–27](https://github.com/owenawsong/Inflect/blob/6dad5382e473a90be8446e42405874937d4f8959/finetune/README.md#L3-L27), [staged trainer lines 250–268](https://github.com/owenawsong/Inflect/blob/6dad5382e473a90be8446e42405874937d4f8959/finetune/inflect_finetune/training.py#L250-L268). | Native reads succeeded. GitHub `main` pinned at `6dad5382e473a90be8446e42405874937d4f8959`; Hugging Face card/export pages checked live, not weight-revision-pinned. Adaptation is public; original training is not reproduced. |
| S10 | [sanoTTS teacher-dependent recipe lines 27–79](https://github.com/Ampixa/sanoTTS/blob/50a9c82235b4faf8d4191b225e3c79f2d9734574/docs/distillation-recipe.md#L27-L79), [adaptation stages lines 98–130](https://github.com/Ampixa/sanoTTS/blob/50a9c82235b4faf8d4191b225e3c79f2d9734574/docs/distillation-recipe.md#L98-L130), [French benchmark](https://github.com/Ampixa/sanoTTS/blob/50a9c82235b4faf8d4191b225e3c79f2d9734574/README.md#L228), [evaluation limits](https://github.com/Ampixa/sanoTTS/blob/50a9c82235b4faf8d4191b225e3c79f2d9734574/README.md#L277-L280), [MIT scope](https://github.com/Ampixa/sanoTTS/blob/50a9c82235b4faf8d4191b225e3c79f2d9734574/LICENSE.MIT#L28-L54), [2026 paper](https://arxiv.org/abs/2608.21378). | Native reads succeeded. `master` pinned at `50a9c82235b4faf8d4191b225e3c79f2d9734574`. Its hidden-latent recipe does not become API-only by changing the teacher's name. |
| S11 | [Vocos official repository](https://github.com/gemelo-ai/vocos), [paper](https://arxiv.org/abs/2306.00814). | Native reads succeeded. Single-pass spectral vocoding and public MIT code/training entry point. The proposed small harmonic variant needs its own tests. |
| S12 | [Pocket training and distillation](https://github.com/kyutai-labs/pocket-tts/blob/41cbc84af539ea78a804ffca5f9c6edc1a22ce44/training/README.md#L109-L184), [drifting objective](https://github.com/kyutai-labs/pocket-tts/blob/41cbc84af539ea78a804ffca5f9c6edc1a22ce44/training/modules/samplers.py#L184-L278), [served configuration](https://github.com/kyutai-labs/pocket-tts/blob/41cbc84af539ea78a804ffca5f9c6edc1a22ce44/pocket_tts/config/english_drifting_26-09.yaml#L1-L34), [28 September release PR](https://github.com/kyutai-labs/pocket-tts/pull/329), [weight card](https://huggingface.co/kyutai/pocket-tts), [ZipVoice paper](https://arxiv.org/html/2506.13053v2). | Native code/config/PR/paper reads succeeded; Pocket `main` pinned at `41cbc84af539ea78a804ffca5f9c6edc1a22ce44`. The [dated blog](https://kyutai.org/blog/2026-09-28-pocket-tts-drifting/) returned insufficient body text; substantive claims use code and PR instead. No scraper fallback was available/attempted. |
| S13 | [BitTTS paper, Table 1 and section 3](https://arxiv.org/html/2506.03515v1), [author institution](https://research.lycorp.co.jp/en/publications/2343), [author demonstration](https://masayakawamura.github.io/bittts-demo/). | Native reads succeeded. Reported storage, MOS trade-off and restored-weight runtime; no official released training code/weights identified in the checked sources. |
| S14 | [TorchAO current QAT API](https://docs.pytorch.org/ao/stable/api_reference/api_ref_qat.html), [QAT workflow source](https://github.com/pytorch/ao/blob/main/docs/source/workflows/qat.md). | Current native reads succeeded. Earlier `https://docs.pytorch.org/ao/stable/qat.html` returned an internal fetch error; no scraper was available/attempted. Tool support is backend-specific. |
| S15 | [MFA alignment-quality measures](https://montreal-forced-aligner.readthedocs.io/en/latest/user_guide/implementations/alignment_analysis.html), [phone remapping contract](https://montreal-forced-aligner.readthedocs.io/en/latest/user_guide/workflows/remap.html). | Native reads succeeded. Relative likelihood and duration-outlier diagnostics; remapping requires deterministic compatible labels. |
| S16 | [torchcrepe primary implementation](https://github.com/maxrmorrison/torchcrepe). | Native read succeeded. Pitch, periodicity, Viterbi, filtering and silence-mask behavior. The proposed voice thresholds still need calibration. |
| S17 | [ONNX Runtime Web](https://onnxruntime.ai/docs/tutorials/web/). | Native read succeeded. Possible runtime baseline, not proof that the proposed stateful model exports without custom work. |
| S18 | [ONNX Runtime quantization](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html). | Native read succeeded. Quantization representations/operators must match backend support; no automatic int4/ternary WASM speed claim. |
| S19 | [Emscripten WebAssembly SIMD documentation](https://emscripten.org/docs/porting/simd.html). | Native read succeeded. SIMD compilation path and platform constraints; no full TTS measurement implied. |
| S20 | [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/). | Native read succeeded; page updated 8 October 2026. Memory, CPU, script size and startup limits are separate. |
| S21 | [O'Mahony, Lai and King, Interspeech 2022, section 3.3.3](https://www.isca-archive.org/interspeech_2022/omahony22_interspeech.pdf). | Native PDF read succeeded. Mixed-effects preference and ordinal MOS analysis account for repeated listener/stimulus observations. Proposed sample sizes and thresholds in this audit are not taken as universal requirements from that paper. |
| S22 | [RunPod official GPU and storage pricing](https://www.runpod.io/pricing). | Native read succeeded; page updated 27 September 2026. Quoted unit rates, not a reservation or guaranteed future total. |
| S23 | [RunPod Pod billing and storage documentation](https://docs.runpod.io/pods/pricing). | Native read succeeded. Storage types and stopped-Pod costs; no subscription or GPU instance created. |

**Non-public experiment provenance:** the earlier workerd test outputs were available in the current execution workspace and were reread for this audit. They cover four text cases, a phonemizer timing loop and a synthetic scalar/SIMD dot-product benchmark. They are not publicly archived or independently reproducible from this report alone, so their evidentiary status remains a local focused experiment. The author-published Ito logs above are separate evidence. No restricted credentials, generated model binaries or local test artifacts are included in this repository publication.
