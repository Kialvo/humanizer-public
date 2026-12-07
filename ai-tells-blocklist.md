# AI-Tells Blocklist

The canonical list of phrasing, formatting, **and register** tells that mark copy as AI-written. Channel skills (`copywriter-landing-pages`, `linkedin`, `seo-content`, `clients-management`, `sales-manager`) load this file instead of keeping their own copy; global Standing Rule #25 points here for ad-hoc human-facing prose (internal or external).

**Two enforcement tiers** — the tier decides what happens on a match AND whether the build lint catches it:

| Tier | On match | In the `check:ai-tells` lint? |
|------|----------|-------------------------------|
| **HARD** | REVIEW = FAIL · WRITE = blocked (rewrite before shipping) | **Yes** — build-blocking on repo-stored copy |
| **SOFT** | REVIEW = FAIL · WRITE = blocked, but applied with judgment + carve-outs | **No** — model judgment only (a regex here false-positives on legit copy) |

**Enforcement bounds (state this honestly):** the *rule* applies to any human-facing **prose**, internal or external — external copy (landing pages, blog, social, ads, client & cold email) AND internal prose (Monday updates, Slack/Discord messages to people, internal/team email, team announcements & prose docs); a teammate is a human reader, so AI-tell-laden prose reads just as badly to them. **Exempt** are technical artifacts, not rhetorical prose: commit messages, PR descriptions, code, config, structured SOPs, machine-facing docs. The *lint* (`check:ai-tells`) can only gate copy that lives in repo files (`dictionaries/*.json`, `content/**/*.{ts,tsx}`); chat-drafted prose (an email, a caption, a chat message) never hits a build, so for those channels enforcement is rule-level only.

**Stacking rule:** each brand's `[brand-slug]-business-profile.md` carries its own forbidden words. Those stack ON TOP of this list. On any overlap, the **brand list wins** (it may be stricter or carve out an exception this list doesn't).

---

## HARD — banned construction patterns (lint-enforced)

High-precision sentence templates. A match is almost never legitimate copy — rewrite it.

| Pattern | Why it reads AI | Rewrite toward |
|---------|-----------------|----------------|
| **"You're not just X, you're Y"** (and "It's not just X — it's Y") | The signature LLM antithesis flourish; inflates a plain claim into false profundity. | State the actual benefit once, concretely. *"You're not just buying a link, you're building authority"* → *"Each link is a permanent editorial placement on a real publisher site."* |
| **"More than just X"** | Same antithesis move in shorter form; promises depth it never delivers. | Name what it actually is. *"More than just a marketplace"* → *"A vetted marketplace with fixed publisher prices."* |
| **"Take your X to the next level"** | Empty aspiration cliché; says nothing measurable. | Replace with the concrete outcome. *"Take your SEO to the next level"* → *"Rank for the keywords your buyers search."* |
| **"In today's [fast-paced / digital / modern / competitive] world / landscape / market…"** | Filler throat-clearing opener; carries zero information. | Delete it and open on the actual point. |
| **"Empowering [audience] to [verb]"** | Corporate-mission-statement boilerplate. | Say who does what for whom. *"Empowering marketers to scale"* → *"We get marketers live links in 14 days."* |

The lint's regexes are derived from this table — **keep the two in sync** (`lints/check-ai-tells.mjs` HARD set ↔ this section).

---

## SOFT — judgment-call constructions

Ambiguous templates with legitimate uses. Flag and rewrite when they read as filler, but they are NOT lint-enforced (a build-blocking regex would false-positive on real copy).

| Pattern | Legitimate use (carve-out) | AI-tell use to rewrite |
|---------|----------------------------|------------------------|
| **"Designed to [outcome]"** | A real, specific design intent: *"The form is designed to pass GDPR consent before submission."* | Vague value-padding: *"Designed to deliver results"* → name the result. |
| **"Whether you're [X] or [Y]…"** | A genuine either/or that changes the answer. | Decorative audience-spray that fits everyone and no one → cut or pick the real ICP. |
| **Negative parallelism / tailing negation** | A genuine contrast that adds new information. | "Not only X but Y", "It's not about X, it's about Y", and clipped end-fragments ("…no guessing", "…no wasted motion") → state the benefit as one real clause. This is the broader family of the HARD rows *"You're not just X, you're Y"* / *"More than just X"* — those high-precision forms stay in HARD; this catches the rest. |
| **False ranges ("from X to Y")** | A genuine spectrum with real endpoints on one scale. | "from X to Y" where the two aren't points on the same scale ("from the Big Bang to dark matter") → list the actual items instead. |
| **Rule of three** | Three genuinely distinct items. | Forced triads of near-synonyms or padding to sound comprehensive ("innovation, inspiration, and insights") → cut to what's real. |
| **Copula avoidance** | When the verb carries real, specific meaning. | "serves as / stands as / functions as / boasts / features" standing in for *is* / *has* ("Gallery 825 serves as the space" → "Gallery 825 is the space"). |
| **Elegant variation (synonym cycling)** | Genuinely different referents. | Rotating synonyms for one referent across nearby sentences ("the protagonist… the hero… the central figure") → name it once and reuse the name. |
| **Em-dash pile-up** | A single em dash for one genuine aside or major-clause boundary — including the display-copy clause boundaries allowed by global Standing Rule #24. | Multiple em dashes fragmenting one sentence for false punch → rewrite with commas, periods, or parentheses. The tell is the pile-up, never the dash itself. |
| **Dramatic copula reframe — "X is not Y. It is Z."** | A genuine redefinition where the new term carries real new meaning AND is not delivered as a clipped two-beat punch. | The short staccato reframe (*"It's not a manual. It is the system."*) — the same antithesis family as the HARD *"You're not just X, you're Y"*, escaping it via *"is not… It is"*. The **cadence** is the tell, not the information. Rewrite as one flowing clause: *"Once an AI runs your business, the docs are the system it reads to act."* |
| **Balanced-antithesis saturation** | One or two deliberate X-vs-Y contrasts across a whole piece. | **Multiple** symmetrical contrasts packed into a short text (*runs↔misreads, skim↔execute, human↔machine, a bad build↔code*) → engineered symmetry reads machine-made. Deliberately unbalance some; let a sentence end without its mirror clause. The single-contrast rows above catch one instance; this catches the *density*. |
| **Triad density (rule of three, repeated)** | A single genuine triad of distinct items (the "Rule of three" row above). | **More than one** balanced triad — or any *"same X, same Y, same Z"* anaphora — in a short text. Each triad can be individually fine; the density across the piece is the tell. Break one into prose. |
| **False-binary rhetorical question** | A real question that wants an answer the reader actually has. | An engineered either/or close (*"Is it built for a human to skim, or a machine to execute?"*) that performs a binary instead of asking. Replace with a real, specific question, or a plain statement. |
| **"X is the difference between A and B"** | A literal, quantified difference. | The sententious aphorism closer (*"clarity is the difference between an AI that works and one that fails"*) → state the concrete consequence instead. |

> **Em-dash → joining-mark note:** an em dash is mainly a *joining* mark, so when a brand or personal rule bans it (e.g. Fabrizio's voice), replace it with a comma, a subordinator (because / so / which), or parentheses, never a period. Splitting one sentence into two to dodge the dash is what creates the choppiness in § Syntactic variety & sentence-combining below.

---

## SOFT — word-level tells (judgment + carve-outs)

Block these regardless of brand — but **carve-outs matter**; never blanket-ban a word that has a legitimate specific use (banning "transform" outright would gut legitimate AI-automation / SEO copy).

- **"delve" / "delving"** — no carve-out; always replace.
- **"leverage" (as a verb)** — use "use". Noun ("operating leverage") is fine.
- **"unlock" (as a verb, business context)** — replace with the literal action. Literal use ("unlock your phone") is fine.
- **"navigate" (as a verb, business/abstract context)** — replace with "handle / work through". Literal map/UI navigation is fine.
- **"transform / transformation"** — **carve-out:** allowed when a real, specific transformation is described and named. Forbidden as filler ("transform your business").
- **"game-changer / game-changing"** — replace with the specific change.
- **"revolutionize / revolutionary"** — replace with what actually changes.
- **"thrilled to / excited to"** — corporate-announcement opener; cut or state the news plainly.
- **"humbled and grateful"** — overused humblebrag; cut.
- **"in conclusion / to summarize"** — cut; just state the conclusion.
- **"let's dive in / diving deep"** — cut.
- **"the only thing / the one thing"** — clickbait framing; cut or be specific.
- **"seamless / seamlessly"** — usually unearned; show the smoothness, don't assert it.
- **"elevate" (as a verb, abstract)** — replace with the concrete lift.
- **Virtue words about the writer** — *honest, genuinely, truly, simply, thoughtful, carefully, intentional, quietly, steady, dependable* used to describe ourselves or our work. A page that calls itself honest is the tell; show it with a fact or an admission instead. Carve-out: the word describing someone else, or quoted from a client.
- **Hype adjectives standing in for a fact** — *robust, powerful, cutting-edge, world-class, best-in-class, state-of-the-art, next-generation, holistic, bespoke, effortless, unparalleled*. Each replaces a fact the reader wanted: "robust" for the failure case, "powerful" for the figure, "effortless" for the setup steps. Carve-out: literal trade use (*bespoke tailoring*, a *robust* statistical estimator).
- **"actually" / "literally" (as filler intensifiers)** — cut. *"a doc too long to actually use"* → *"a doc too long to use"*. Carve-out: literal contrastive *actually* (*"it looked done, but the test actually still failed"*) and literal *literally* are fine.

---

## Structural formatting tells — line breaks vs paragraph breaks

SOFT — model judgment, NOT lint-enforced (the carve-outs below false-positive any regex; this section does not touch the HARD↔`check:ai-tells` coupling). A *formatting* tell rather than a wording one: two separators do two different jobs, and using the wrong one makes prose read machine-generated or sloppy.

**Principle:** a **blank line** separates distinct logical units (paragraphs / ideas). A **plain line break** — a newline with no blank line between — separates lines that belong to the **same** unit.

| Separator | Use when |
|-----------|----------|
| **Blank line** (paragraph break) | A new idea, topic, or argument (one paragraph = one coherent thought); a shift in subject, time, or perspective; a logical transition; or moving between structurally distinct blocks (heading→body, two sections, quote vs surrounding text). This is the **default for running prose** — don't hand-break lines, let them wrap and use a blank line only to start a new paragraph. |
| **Plain line break** (same block) | Lines that read as one grouped thing: verses / lyrics; addresses (name / street / city); short grouped list items; dialogue turns in one exchange; signature / sign-off blocks; a heading immediately followed by its content. |

**Rule of thumb:** would the lines read as a single grouped thing? → plain line break. Independent thoughts? → blank line.

**The tell to catch:** a blank line between *every* sentence, each sentence floating as its own block. It strips rhythm and reads as disconnected fragments, not writing. A person groups related sentences into a paragraph and spends a standalone line only on a deliberate emphasis beat.

**Scope — running prose only.** This does NOT forbid a deliberate single-line emphasis beat, nor channel registers where short standalone lines are native (a LinkedIn hook line, a Telegram broadcast, poetry). Those are either independent beats (a blank line is correct) or governed by the channel skill's own line-break mechanics. Apply this to spot *fragmented prose*, never to flatten intentional rhythm into a wall of text.

---

## Repetition & cadence tells

SOFT — model judgment, NOT lint-enforced. These are *whole-piece* tells: each sentence can be clean while the pattern across the piece reads generated.

- **Lexical echo** — a distinctive, non-keyword word or phrase reused within a short span (*"quietly rots" … "quietly misreads"*; *"real work" … "real work"*). The inverse of *elegant variation* above: there the tell is too many synonyms for one referent; here it's the same striking word twice. A person notices and varies; AI re-uses its own best word. Carve-out: a keyword deliberately repeated for theme/anaphora — judge by whether the echo is load-bearing or accidental.
- **Cadence uniformity** — every paragraph resolving on a balanced, aphoristic punch (setup line → punchline, repeated down the whole piece). Real writing has uneven rhythm: an aside, a long clause, a flat sentence that just states a fact. When every beat lands the same shape, it reads machine-made. Vary it: let one paragraph run long or end without a flourish. Running prose / multi-paragraph posts only — not single-line channel registers.

---

## Syntactic variety & sentence-combining

SOFT — model judgment, NOT lint-enforced. A passage tells on itself when connected thoughts are chopped into separate short sentences, because the model drops the joining marks a person would reach for. Like the cadence tells above, these read across a whole passage rather than inside any single sentence.

- **Parataxis / clause-chopping** — connected thoughts fragmented into short simple sentences instead of joined. *"The filter wasn't weak. It caught plenty."* → *"The filter wasn't weak, because it caught plenty."* Join with a subordinator (because, so, since, which, while, although) or a comma, and reserve a full stop for a genuinely new thought. **Carve-out (bright-line):** a contrast (*but / yet*) or cause/effect (*so / because*) pair ALWAYS joins — it is never the carve-out, however punchy the two short sentences look (this is the exact tell, and a LinkedIn-style two-line hook is where it hides). Test: drop *but*, *so*, or *because* between the two sentences; if one fits, they are chopped, so join them (and break the line inside the one sentence if you want the two-line look). The only exemption is a single standalone beat with no contrast/cause link to its neighbour, such as a terminal restatement, at most once per passage. Elaboration (*which*) and plain *and* stay optional, so this never forces over-joining — see the calibration note below.
- **Subordinator scarcity** — a passage with almost no *because / so / since / which / that / while* reads machine-assembled, since AI defaults to additive *and* plus periods. Add the connective tissue that shows how the clauses relate.
- **Parenthetical-aside avoidance** — an aside or clarification chopped into its own sentence instead of folded in. *"…instead of 3. A person types the digit."* → *"…instead of \"3\" (a person types the digit)."* Keep the aside inside its sentence with parentheses or commas.
- **Anaphoric sentence-run instead of a list** — three or more parallel items written as consecutive same-opener sentences (*"It did X. It did Y. It did Z."*) belong in a real list, one item per line with a marker (`- ` or numbered). Channel note: on LinkedIn use `- ` or `→ ` because markdown bullets do not render there; in docs use real markdown lists. The full channel mechanic lives in the `linkedin` skill's `references/copywriting-rules.md` § List formatting.
- **Sentence-length uniformity** — a run of similar-length sentences (every one 8–15 words) reads generated, whereas a person swings from a 3-word line to a 30-word one. Vary the length distribution. Distinct from *Cadence uniformity* above, which is about every paragraph landing the same balanced punch; this one is about sentence *length*.

**Calibration:** balanced, not maximal — combine and vary, never pad into rambling sentences. The sibling cadence and triad rows above (*Balanced-antithesis saturation*, *Triad density*, *Cadence uniformity*) mean *vary*, not *shorten*.

---

## Orthographic register tells (casual / social prose)

SOFT — applies to **casual & social registers** (LinkedIn, Telegram, chat, one-to-one email), NOT to formal docs where a house style may legitimately spell numbers or avoid contractions. The number and contraction rules are regex-able and strong **HARD-lint candidates**; the symbol and percent rules below are also mechanizable but carry proper-noun and idiom carve-outs that suit a **per-brand advisory** voice-lint rule better than a HARD build block. All are kept SOFT here to avoid desyncing `check:ai-tells` until any matching lint rule is added.

- **Number formatting** — in casual/social prose write numerals (*3 languages*, *5 mistakes*), don't spell out small numbers (*three*, *five*). The loudest form is **inconsistency**: digits everywhere (*895, 800, 0*) then one spelled-out *three* — a style-guide-following-machine tell. Carve-out: idioms (*"one of the best"*, *"a thousand reasons"*) and a sentence-initial number a person would still spell.
- **Contraction register** — in casual/social prose default to contractions (*it's, isn't, they're, you've*). Uncontracted *it is / is not / are not / they are* reads formal and machine-made in that register. Carve-out: a single deliberately-uncontracted form for one emphasis beat (*"You do not get a second first impression."*).
- **Symbol shorthand (`+` vs "plus")** — in casual/social prose, when *pairing two items additively* (a punchy two-item pairing, not a general conjunction), the symbol `+` reads more native than the spelled-out *plus* (*"the live state of the work + the rules"*, *"strategy + execution"* — not *"…the work plus the rules"*). Spelling it out reads formal/machine in that register. The tell is specifically *X plus Y* joining two nouns/phrases as an additive pair — do NOT convert every *plus* / *and* in flowing prose. Carve-outs: *Plus,* as a sentence-opening conjunctive adverb (= *Also,* — *"Plus, it ships today."*); *plus* as a noun (*"that's a plus"*, *"a huge plus"*); product/subscription tiers as proper nouns (*ChatGPT Plus*, *Disney Plus*); fixed compounds (*plus-one*, *plus-size*, *A-plus*); the math idiom *plus or minus*; and spoken-math contexts where you'd actually say "plus".
- **Percent sign (`%` vs "percent")** — with an adjacent numeral in casual/social prose, use `%` (*"grew 30%"*), not the spelled-out *percent* (*"grew 30 percent"*), which reads formal/machine there. Extends the number-formatting rule above to its unit. Targets the word *percent* only — leaves *percentage* and *percentage points* alone (`%` does not substitute for those). Carve-out: no adjacent numeral / idiomatic use (*"a hundred percent sure"*, *"give it a hundred percent"*).
- **Capitalization after a comma** — never capitalize a word mid-sentence after a comma; only proper nouns, *"I"*, and acronyms take a capital there. *"…your own report, Get in touch."* → *"…your own report, get in touch."* **Register-agnostic**, unlike the register-dependent rules above: this is plain orthographic correctness (a capital after a comma is wrong in formal copy too), so it applies across all registers, not only casual/social. Carve-out: a comma directly followed by a proper noun / *"I"* / an acronym / the opening of a quoted sentence. (Reference enforcement: a per-brand profile can mechanize it — e.g. `fabrizio-scoglio-voice-lint.json` via `check-ai-tells --file --profile`.)

---

## Specificity over abstraction (channel-agnostic)

Most "AI-sounding" copy is really *abstraction-sounding* copy. Specificity is the cheapest fix and reads more credible than 95% of marketing copy.

- Use real numbers — *"3,000+ publisher sites"*, *"live in 14 days"*, *"€12k saved"* — not vague quantifiers (*"many"*, *"significant"*, *"a wide range"*).
- Use real time markers — *"Q1 2026"*, *"within 48 hours"* — not *"recently"* / *"quickly"*.
- Use real names of tools, publishers, integrations when permitted — not *"a leading platform"*.

**Truthfulness gate:** specificity must come from the source, never from invention. A real number builds credibility; a fabricated one destroys it the first time someone checks. If a specific figure isn't available, cut the claim — don't invent one to sound sharper.

---

## Page-level and second-generation tells (web copy)

SOFT — model judgment, NOT lint-enforced. From taste-skill's copy-tells list ([github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), MIT, dated November 2026), filtered against the rows above. These look like good copy, which is why they survive review; most read across a whole page rather than inside one sentence. **Cap** means fine once per page, a tell when repeated.

| Pattern | What to do instead |
|---|---|
| **The strip of figures** — three or four round, unsourced numbers over one-word labels (*3x faster*, *10,000+ teams*, *98% satisfied*) | Put each number in the sentence it proves, with its unit and its source. A strip is fine only when every figure is a fact from the page profile's Proof, with its unit (a price, opening hours). |
| **Invented decorative specifics** — *"Batch No. 047"*, *"6:12 a.m., from the window of Room 9"*, *"38% fewer re-runs"* added because detail persuades | The over-correction of § Specificity over abstraction: specifics come from the source or the line stays plain. |
| **Two-fragment headings "X. Y."** (cap 1) — *"Twelve rooms. Three ways to stay."* — and **number-pair headings** (cap 1) — *"Four projects, four very different problems."* | Say what the section holds: a name with a claim under it, a verb and the thing, or a plain sentence. |
| **Process talk** — *"This section shows"*, *"Below, you'll find"*, *"Here are 3 reasons"*, *"We've added"* | The page never talks about itself or about how it was built. Cut and start on the content. |
| **The reveal** — the question answered at once (*"The result? Three hours back."*) and the colon reveal (*"One thing changed: everything."*) | State the result as a sentence. Carve-out: a colon that introduces a list, a definition or an explanation; the tell is the one-word or one-phrase payoff after it. |
| **The -ing rider** — a participle clause tacked onto a fact for false polish (*"…, ensuring a smooth start"*, *"…, making it easy to…"*) | Cut it, or make the consequence its own clause with a real subject. |
| **The origin template** — *"In [year], [two first names] found [an old place] and kept [one original detail]."* | The brand's real story from its business profile; with none, no story section. |
| **Polished testimonials** — always three, each a small story with a number and a punchline | Only real quotes, found never written: the client's own approved words, trimmed but never reworded (`copywriter-landing-pages` § Social Proof / Testimonials); none if there are none. |
| **The default cast** — placeholder people and companies every model reaches for (*Priya, Marcus, Dana, Sarah J., Acme, Northwind, Halcyon, Lumen, Apex*) in mocks, examples and UI screenshots | Names from the brief, or names that fit the client's market and country. |
| **The house voice** — warm, wry, modest and a little literary for every client; a dry one-line closer on most paragraphs | The register comes from the brand's business profile (tone, words to use and avoid), chosen per brand. A humour budget goes into microcopy, not every section. |
| **The brand name's metaphor run into the ground** — a brand called Kiln that "fires" every section | Use the metaphor once, or never. |
| **Repeated promises** — the same response time (*"within two working days"*) or *"Since [year]"* stated in several sections, worded differently each time | One fact, one wording, stated where it matters. |
| **Footer sign-off** — *"Made in Rotterdam, fired at 1,260 degrees."* | The footer carries the legal and contact row, nothing written to charm. Carve-out: the brand's own tagline from its business profile. |
| **Unwritten microcopy** — a hand-tuned hero over a stock form error and a stock thank-you | Write the errors, empty states and confirmations in the same register as the hero. |
| **The stale year** — a copyright line older than the current year | Generate the year, or update it. |

### Over-correction — what the rules themselves breed

Every ban breeds a substitute habit, so check for the substitute as hard as for the original:

| Rule applied | Habit it breeds | Counter |
|---|---|---|
| No em dashes | Comma splices, or full stops everywhere | A subordinator or parentheses; a comma only before a phrase, never between two full clauses (that is the splice); never a run of full stops (§ Syntactic variety) |
| No "not X but Y" | *"rather than"*, *"instead of"*, *"without the"* doing the same job | Count them together; state the positive fact alone |
| No hype words | A calm vocabulary used the same way: *quietly, steady, honest, practical* | A fact in place of any adjective |
| Avoid threes | Everything in pairs | List as many items as there are |
| Be specific | Invented numbers and anecdotes | The source's facts, or a plainer line |
| Short, punchy sentences | A drumbeat of fragments | Let one sentence a section run long |
| End strong | A moral or a quip on every paragraph | End on information |
| Vary section length | One huge and one tiny section on every page | Length follows the material |

**Not tells — leave them alone:** perfect grammar, plain *is* and *has*, a transition word on its own, a list of three when there are three things, a refrain repeated on purpose, copy the client wrote themselves, and selling on a sales page (persuasion is the genre; the test is whether it stands on facts).

---

## How to apply (WRITE and REVIEW)

1. Scan the copy for every **HARD** pattern → any hit is a blocking rewrite.
2. Scan for **SOFT** constructions and word-level tells → rewrite unless a documented carve-out applies. A carve-out counts only when you state its bright-line result; do not conclude "carve-out applies" without showing the test, because the pull to wave a tell through is strongest in copy you wrote yourself (Standing Rule #28 — a self-surfaced finding resolves to fix-or-flag, never "intentional").
3. Run the **specificity** pass → replace abstraction with sourced specifics.
4. Run the **structural formatting** pass → check line-break-vs-paragraph-break (don't blank-line every sentence; group running prose into paragraphs), respecting the running-prose-only scope.
5. Run the **repetition, cadence, syntactic-variety & register** pass → check lexical echo and cadence uniformity, then sentence-combining and sentence-length variety (don't chop joined clauses into separate short sentences) across the whole piece, plus (casual/social register only) the orthographic register tells — number formatting, contractions, symbol shorthand (`+`/plus, `%`/percent).
6. For web copy, run the **page-level** pass (§ Page-level and second-generation tells) across the whole page, then check the over-correction table: a fix that swapped one tell for its substitute has not fixed it.
7. Apply the brand's own forbidden list on top (brand wins on overlap).
8. For repo-stored copy, `check:ai-tells` enforces the HARD set mechanically at build time — but it is a backstop, not a substitute for steps 1–7.
