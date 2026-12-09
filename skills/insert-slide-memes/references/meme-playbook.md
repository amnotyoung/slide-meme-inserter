# Meme Selection Playbook

## Hard gates

Apply these gates before scoring, sourcing an asset, or adapting a caption. A searched candidate must pass every gate:

1. **Established format:** The candidate is a recognized meme template, reaction image, or phrase format with documented recurring use. Promotional art, wallpapers, stock photos, fandom art, and unrelated illustrations fail. A `scene-still` (a recognizable broadcast, film, drama, or news moment used for reaction or commentary) is exempt from this gate only; record `established_format: false` and pass every other gate.
2. **Semantic match:** The template's established meaning—not a coincidental word, character, color, or slogan—matches the communicative job.
3. **Audience fit:** The recognition basis is broad recognition, concrete evidence from the intended audience, or explicit user approval. `Assumed` is not sufficient.
4. **Two-second recognition:** The intended audience can recognize both the format and the adaptation within two seconds.
5. **Caption clarity:** The caption completes the familiar format without explaining what the image is or why it was chosen.
6. **Presenter safety:** A context-free screenshot would not falsely imply the presenter's fandom, hobby, politics, identity, or endorsement.
7. **Asset match:** The selected image is the recognizable meme artifact or a faithful template instance. A later promotional derivative does not become the meme's original or its template.

Reject the candidate when any gate fails, except `established_format` for a `scene-still`. Do not let a high score compensate for a failed gate. A user-provided exact asset may bypass only the established-format gate; it still must pass safety, clarity, accessibility, source-honesty, and layout checks.

For a callback, record the earlier slide or moment that introduced the same template, phrase, or joke. Without an earlier setup, classify it as another role or drop it.

## Placement score

Score a candidate from 0–2 on each dimension:

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Narrative value | decoration only | mild emphasis | clarifies a feeling, analogy, or transition |
| Template semantics | format conflicts with message | workable adaptation | template's established meaning matches exactly |
| Audience recognition | obscure or niche | many may know it | immediately recognizable to this audience |
| Novelty and fatigue | stale default or likely eye-roll | familiar but still usable | fresh to this audience without becoming obscure |
| Caption clarity | needs explanation | caption carries it | lands at a glance |
| Layout fit | displaces content | requires rearrangement | fits without weakening hierarchy |
| Safety and rights | concrete unresolved safety or reuse issue | bounded concern after review | no concrete concern under common-use, or documented clearance when claimed |

In common-use, an unverified license alone does not lower `safety_rights`. A score
of 2 describes suitability under this working mode; it does not claim clearance.

Apply an additional `-1` ubiquity penalty when a template repeatedly appears as a generic answer across unrelated presentation topics. Common examples include `Confused Math Lady`, `Drake Hotline Bling`, and `This Is Fine`; treat these as illustrative, not as a permanent blacklist. Keep the penalty even when the template remains the best semantic fit.

Record every dimension separately. Insert only candidates that passed every hard gate, have no zero in narrative value, template semantics, audience recognition, caption clarity, layout fit, or safety/rights, and have an adjusted score of at least 11/14 with no unresolved safety concern.

Score novelty only after semantic precision and audience recognition pass. Freshness never compensates for obscurity, weak meaning, or identity risk.

## Active-humor discovery order

Separate the source roles instead of asking one site to perform every job:

| Source role | Preferred source | What it establishes |
|---|---|---|
| Candidate discovery and comic execution | Imgflip template pages and current caption variants | Active formats, variation, caption rhythm, and fatigue signals |
| Meaning and spread | Know Your Meme or another maintained contextual source | Established semantics, recurring use, and recognition history |
| Original provenance | Creator- or publisher-controlled source | Creator, work, episode, post, and date |
| Asset source | Direct asset page, template host, or actual repost | The exact file used; ownership may remain unknown in common-use |
| Legal evidence, when required | License, permission, terms, or statutory-exception record | The documented basis for strict review or a claim of clearance |

Use this discovery sequence:

1. Define the communicative job before opening a meme site.
2. For globally established formats, search Imgflip first using the situation, reaction, and likely template names. Compare several distinct templates when credible options exist; inspect current variants for comic structure without copying their punchlines.
3. Record `discovery_route: "imgflip-first"`, the direct Imgflip page as `discovery_source`, and a concrete `humor_evidence` note explaining why the format supports a concise joke for this slide.
4. Write a new slide-specific caption. Do not reproduce a distinctive user caption verbatim unless the user supplied it or its use is separately justified and attributed.
5. Verify the shortlisted template's conventional meaning and origin with Know Your Meme or a comparably maintained contextual source. Do not use Know Your Meme's example gallery as the default humor pool.
6. Use `regional-first` when the target culture or language has a recognizable format that Imgflip represents poorly. Use `fallback-other` when Imgflip is unavailable or returns no credible semantic match. Record `discovery_fallback_reason` for either route.
7. Apply hard gates and scoring after discovery. Active popularity is evidence of use, not proof of audience fit, quality, permission, or legal reuse.

Imgflip-first is a discovery default, not a source monopoly. Honor a user-provided template or asset, and drop an Imgflip candidate when a regional or professional-community format is demonstrably funnier and more recognizable to the audience.

## Cross-language search

Treat language as a search dimension, not a selection rule.

1. Define the precise communicative job: reaction, dilemma, reversal, escalation, false confidence, shared pain, or transition.
2. Search current sources using:
   - Imgflip in the deck language and English or globally common meme terminology
   - relevant regional or professional-community vocabulary when the audience is likely to know it
3. Explore globally common, regional or language-specific, and workplace, professional, or relevant community ecosystems when they plausibly fit the audience. This is coverage, not a quota.
4. Record a concrete template name and semantic source for every candidate. Do not count an unnamed category such as “Korean reaction image” as a candidate.
5. If an ecosystem has no credible candidate, record that result and move on. Do not replace it merely to fill a category, and do not treat an empty or fully rejected slate as failure.
6. Do not add a new visual format, generated image, or unrelated original illustration to the candidate slate unless the user explicitly requests one. A new slide-specific caption on an established template is an adaptation, not a new visual format.
7. Eliminate candidates that depend on a niche community, untranslated wordplay, fandom, or cultural knowledge without audience evidence or explicit user approval.
8. Apply the hard gates, then score only the survivors and apply the ubiquity penalty.
9. Break ties by semantic precision, audience recognition, demonstrated comic execution, novelty/fatigue, caption brevity, rights clarity, and asset quality—in that order.

Do not prefer a Korean meme for Korean slides or an English meme for English slides merely because the languages match. A globally known template with a localized caption can outperform a same-language reference, and a regional meme can win when the audience clearly recognizes it.

## Korean meme source hierarchy

Use these levels in order. Keep semantic history, original provenance, asset location, and reuse permission separate. A page found at one level is evidence for that level only; an official downloadable asset does not prove meme status, semantic fit, originality, or reuse permission.

1. **Discover candidates**
   - Search the communicative job with Korean terms such as `상황 + 짤`, `감정 + 밈`, `직장 + 짤`, and exact remembered phrases.
   - Use current trend indexes such as Careet and search results from Korean communities only to discover concrete candidate names and phrases.
   - Do not treat an image-search thumbnail, anonymous repost, community hotlink, or generic “짤 모음” page as provenance or permission.
2. **Verify meaning and spread**
   - Confirm the candidate's established meaning, audience, and usage with at least one contextual source such as a trend publication, reputable news report, or maintained wiki.
   - Prefer two independent contextual sources when the phrase is recent, disputed, or community-specific.
3. **Trace the original**
   - Find the earliest credible creator-controlled or publisher-controlled page: the creator's official video or post, broadcaster VOD, original webtoon episode, interview, or publication.
   - Record creator or publisher, work or episode, URL, date when available, and timestamp for video.
   - Do not label a later campaign, wallpaper, merchandise page, press image, or promotional derivative as the original merely because the publisher is official.
   - In common-use, trace the original when readily available; use `null` or omit `original_source` when unknown. A source for recurring use and the actual asset is sufficient. Do not turn original-source tracing into a blocker for familiar memes.
4. **Determine asset reuse**
   - In default common-use, a widely circulating TV, film, webtoon, creator-video, or celebrity meme may be selected with `rights_status: common-use-unverified`. Its source genre alone does not trigger a license investigation.
   - Check license or permission details when strict mode is requested or a concrete restriction has been identified. Finding the original does not itself grant permission.
   - In strict mode, keep unresolved rights `provisional` even for internal training. Internal use is not permission.
   - Select only an asset that passes the rights contract for the chosen mode.

### Korean static-image workflow

Use this order only after a Korean candidate passes the hard gates:

1. Run image search with the exact phrase, candidate name, and Korean terms such as `짤`, `이미지`, `PNG`, or `JPG`.
2. Open the strongest contextual result and locate the actual static image URL rather than downloading the search thumbnail.
3. Confirm that the asset is the recognizable meme artifact or a faithful template instance. Reject wallpapers, promotional art, and unrelated images that merely share a slogan or topic.
4. Apply [rights-clearance.md](rights-clearance.md). Default common-use needs the established meme or scene still and a source record, without license proof. Strict requires its review.
5. Record the semantic source, original source when known, contextual page, direct asset URL, rights status, and attribution separately.
6. Audit the selected plan, then download the JPG, PNG, WebP, or GIF locally. Verify its file type and dimensions and visually inspect that the expression and baked-in text match the intended meaning.
7. Do not play or seek through a video to capture a frame; it is too slow and costly for this workflow. Search for an existing static capture of the scene instead. If none is available, use a supplied file or another candidate. Do not ask for license evidence in routine common-use.

Prefer a user-provided local image when the user already has the desired Korean meme. Preserve the input in place. A recognized circulating meme can be selected and copied in common-use with its license still unverified.

Record the result as:

```yaml
discovery_source: "<trend index, search result, or community URL>"
discovery_route: "regional-first"
discovery_fallback_reason: "<why Imgflip is a poor discovery pool for this candidate>"
humor_evidence: "<why the active format supports a concise joke for this slide>"
semantic_source: "<meaning or spread source URL>"
original_source: "<original URL when known; null or omitted in common-use when unknown>"
asset_source: "<direct JPG, PNG, WebP, or GIF URL>"
rights_status: "<common-use-unverified, cleared, exception-reviewed, unclear, or user-provided-unverified>"
use_modes: ["<known planned uses; omit with distribution when unknown in common-use>"]
distribution: "<internal, external-limited, or public>"
```

ZzalBot and similar aggregators can provide discovery and an actual asset source in common-use. Record them as repost/template sources, not as rights authorities.

## Useful roles

- **Reaction:** Release tension after a dense, painful, or surprising fact.
- **Analogy:** Make an abstract system or failure mode memorable.
- **Callback:** Reuse an earlier joke after the audience understands the premise.
- **Transition:** Reset attention before a major section change.

Prefer one role per asset. A callback usually works better than introducing three unrelated meme formats.

## Timing

### Adaptive density

Do not use a fixed whole-deck maximum. Estimate a soft planning ceiling from the audience and setting:

- subtle, formal, executive, or mixed audience: about one meme per 8–12 content slides
- conversational lecture, class, training, or workshop (default): about one meme per 6–10 content slides
- internet-native audience with demonstrated shared references: about one meme per 3–6 content slides

These ranges are ceilings for review, not quotas or instructions to create placements. Select high-value narrative beats first, then use the range to detect a deck that is unusually sparse or crowded. Zero memes remains valid, and a long deck may exceed three when every placement passes the hard gates.

Count substantive content slides rather than title, agenda, section-divider, or meme-only slides. Section dividers, live demonstrations, exercises, and strong visual changes already reset attention and can lower the number of memes needed.

Normally leave at least three non-meme content slides between distinct meme beats. Use a shorter gap only when a justified callback or transition works better and the adjacent slides remain clear. Never add a weak candidate to satisfy a ratio.

Good moments:

- immediately after a difficult truth, not before the evidence
- after a dense run of slides
- at a recognizable “we have all experienced this” moment
- before a section transition when the audience needs a reset

Weak moments:

- every slide or at predictable intervals
- before the audience understands the premise
- during instructions that must be remembered exactly
- on a slide already carrying a chart, code sample, and long explanation

## Tone levels

- **Subtle:** Widely recognized reaction template or dry caption with restrained treatment. Use for executives, clients, and mixed audiences. A generic visual metaphor is not a meme and belongs in the deck's illustration workflow, not this skill.
- **Conversational:** Recognizable workplace situation with a concise caption. Use for internal talks and workshops.
- **Internet-native:** Strong format conventions or niche references. Use only when the audience clearly shares that culture.

Default to conversational when context is missing; this skill targets education and presentation decks. Use subtle when the audience is executive, client-facing, or formal.

## Asset guidance

Prefer a recognizable template whose established meaning does part of the comedic work. Do not generate an original meme by default. Do not attach an arbitrary image to a recognized phrase; the asset itself must preserve the phrase format or template convention.

Add or localize the caption in HTML when practical rather than baking text into the image. This improves accessibility, editing, localization, and rendering quality. Preserve original template text when it is itself the recognized punchline, such as a short catchphrase the audience is likely to understand.

For external assets:

1. Open the source page and verify the actual meme asset.
2. Use common-use by default; record recurring meme use and `common-use-unverified`. Review legal evidence only when strict mode is requested or a concrete asset-use issue arises.
3. Audit the plan before downloading a suitable local copy.
4. Record the source URL, rights status, and attribution location.
5. Do not treat search-result availability, source credit, user provision, or internal use as permission.
6. Imgflip may also supply the template asset and its attribution page in common-use. Do not describe that hosting as a legal license.

## Layout patterns

- **Sidecar:** Main point on one side, meme on the other. Best for reaction and analogy.
- **Punchline reveal:** Evidence first, small reaction visual second. Use only if the slide framework supports deliberate reveals.
- **Section bumper:** Large image with a short caption between content sections.
- **Corner reaction:** Small visual accent that does not compete with a chart or quote.

Never place essential text inside the raster image. Keep captions concise and use the deck's existing spacing, border, shadow, and color tokens.

## Final editorial test

For every meme, ask:

1. Does the slide become clearer or better paced?
2. Will the intended audience understand it within two seconds?
3. Is the joke aimed at a shared situation rather than a person or group?
4. Would the presenter be comfortable if the slide were screenshotted without context?
5. Is the source or generation status honest and recorded?
6. Did a familiar default win because it was truly best after the novelty and ubiquity checks, rather than because it was the first recognizable result?
7. Does the asset read as the intended meme rather than the presenter's fandom, endorsement, or hobby?
8. Did the candidate pass every hard gate before asset availability or source convenience influenced the choice?
9. Does the record match the selected mode: circulating meme or scene still in common-use, or the requested strict review?
10. Is attribution honest, and have any concrete rights-holder objection, restriction, or misleading endorsement issues been addressed?

Remove the meme if any answer is no.
