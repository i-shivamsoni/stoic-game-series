# The Practicing Stoic: Interactive Game Series Plan

## Context
A series of 6 explorable explanations (Nicky Case style) covering all 13 chapters of Ward Farnsworth's "The Practicing Stoic." Each game is a single `index.html` — same architecture as the existing CFAR game series. New addition: inline SVG illustrations per game.

**Source material:** `practicing/chapters/` — extracted chapter text from the PDF.

---

## Status

| # | Game | Chapters | Status |
|---|------|----------|--------|
| 1 | The Inner Citadel (Judgment + Externals) | Ch 1-2 | TODO |
| 2 | The Cosmic View (Perspective + Death) | Ch 3-4 | TODO |
| 3 | The Desire Engine (Desire + Wealth & Pleasure) | Ch 5-6 | TODO |
| 4 | The Reputation Game (What Others Think + Valuation) | Ch 7-8 | TODO |
| 5 | The Stoic Forge (Emotion + Adversity) | Ch 9-10 | TODO |
| 6 | The Daily Practice (Virtue + Learning + Critics) | Ch 11-13 | TODO |

**Build order:** 1 → 2 → 5 → 3 → 4 → 6
(Foundation first, then perspective, then most "game-shaped" forge, then conceptual middle games, capstone last)

---

## Architecture (identical to CFAR series)
- Single `index.html` per game, no external deps (except Google Fonts)
- IIFE-wrapped JS, slide engine with `{build(el), onShow(el)}` lifecycle
- `freshBtn(id, parent)` pattern to prevent addEventListener stacking
- Canvas overlay (`#fx`) for particles/transitions via requestAnimationFrame
- Web Audio API procedural sound (`playTone` + named wrappers)
- 960×540 viewport with responsive scaling
- ~20 slides per game, dot navigation + arrow keys
- Profile/scoring system on penultimate slide (3 archetypes at ≥75% / ≥45% / <45%)
- **NEW: Inline SVG illustrations** (~200-400px, simple paths/shapes, technique colors)

**Folder structure:**
```
stoic-inner-citadel-game/index.html
stoic-cosmic-view-game/index.html
stoic-desire-engine-game/index.html
stoic-reputation-game/index.html
stoic-forge-game/index.html
stoic-daily-practice-game/index.html
STOIC-GAME-SERIES-PLAN.md
```

**Template files:**
- `thinking-gym-game/index.html` — most recent, cleanest pattern
- `proxy-trap-game/index.html` — best multi-level mechanics example
- `crux-finder-game/index.html` — best Canvas animation example

---

## GAME 1: "The Inner Citadel" — Judgment + Externals (Ch 1-2)

**Emoji:** 🏰 &nbsp; **Subtitle:** *"You don't react to events. You react to your judgments about them."*

**Narrative:** You are a **sentinel** guarding an inner citadel. Threats arrive at the gate — but most "threats" are judgments you're adding to neutral events.

**Colors:** judge `#6c5ce7` (purple) · event `#0984e3` (blue) · reaction `#d63031` (red) · control `#00b894` (green) · external `#e17055` (orange)

**Signature mechanic — The Judgment Inserter:** Player sees Event→Reaction as a direct arrow. They physically INSERT a Judgment node between them, breaking the arrow into two segments. Editing the judgment changes the reaction. The spatial mechanic IS the lesson.

| Slides | Section | Mechanic |
|--------|---------|----------|
| 0 | Title | Castle SVG, "enter the citadel" button |
| 1 | The Fish and the Water | Click fish → water becomes visible. "Your judgments are the water." SVG: fish in bowl |
| 2 | The Two-Step Illusion | Event→Reaction arrows. Click examples to see direct connection. "This is how it FEELS" |
| 3 | The Hidden Step | Click "reveal hidden step" — Judgment diamond slides in between. Edit judgment → reaction changes |
| 4 | Level 1: Spot the Judgment | 4 scenarios, pick the hidden judgment from 3 options. Card selection |
| 5 | Level 2: Rewrite the Judgment | 3 scenarios with default judgment shown. Pick alternative → watch reaction morph |
| 6 | Conflicting Judgments | Spider example (know it's safe, still fear). Two overlapping judgment boxes, rational overwrites instinctual |
| 7 | The Dividing Line | Vertical split "UP TO US / NOT UP TO US." Drag items to correct side |
| 8 | Level 3: Sorting Challenge | Harder mixed cases — items split into sub-components when clicked |
| 9 | Preference vs. Attachment | Rate scenarios as preference or attachment based on reaction to loss |
| 10 | The Magnifying Glass | Hover glamorous descriptions → literal truth. "Purple robe = sheep wool + shellfish blood" |
| 11 | The Reversal | Drag energy units from externals bar to internals bar. Peace-of-mind meter responds |
| 12 | The Citadel Blueprint | Castle cross-section SVG. Click zones for recap tooltips |
| 13 | Level 4: Daily Challenge | 4 real scenarios — identify event, judgment, Stoic alternative. Three-step chain |
| 14 | Marcus's Morning | Meditations 2.1 sunrise. Click negative qualities → Stoic counter appears |
| 15 | Seneca's Letters | 5 quotes — heart/star ones that resonate. Chosen quote reappears on profile |
| 16 | The Stoic Test | Rapid-fire timed classification: Up to me/Not + Event/Judgment/Reaction |
| 17 | Summary | Animated framework builds piece by piece |
| 18 | Profile | Sentinel ≥75% / Student ≥45% / Seeker <45% |
| 19 | Credits | |

**SVGs:** Castle/fortress, Three-step arrow (box→diamond→box), Fish in bowl, Dividing line with hands, Magnifying glass, Sunrise citadel

---

## GAME 2: "The Cosmic View" — Perspective + Death (Ch 3-4)

**Emoji:** 🌌 &nbsp; **Subtitle:** *"You will clear ample space by comprehending the scale of the universe."*

**Narrative:** You are an **astronomer of the self** — zooming out with a metaphorical telescope to see problems from vast distances.

**Colors:** time `#6c5ce7` (purple) · space `#0984e3` (blue) · mortal `#e17055` (orange) · reduce `#00b894` (green) · liberate `#f7b731` (gold)

**Signature mechanic — The Zoom Slider:** A continuous range input. As player drags from "Personal" to "Cosmic," their problem shrinks visually and textually. "My boss criticized my report" → "Brief perturbation in neural chemistry on a small rock."

| Slides | Section | Mechanic |
|--------|---------|----------|
| 0 | Title | Telescope SVG |
| 1 | Your Default Lens | Everyday worries at MAXIMUM size. Everything feels huge |
| 2 | The Zoom | First zoom slider use. Worry shrinks as you drag |
| 3 | The Time Telescope | Timeline slider: this week → age of universe. Worry placed in context at each level |
| 4 | The Overhead View | Top-down city (Canvas). Click any dot to see their "devastating" problem. Zoom back out |
| 5 | Reduce to Parts | Click "reduce" on glamorous items → decompose to literal parts. Rate desire before/after |
| 6 | Perishability | "Fast forward" hold-button. Watch empires rise/fall in Canvas animation |
| 7 | Memento Mori | Two doors: "Death as fear" (opens to empty) / "Death as tool" (opens to mirror with clock) |
| 8 | The Death Mask | Scary mask, click to turn. Each turn reveals a Stoic argument. Mask morphs from scary→neutral |
| 9 | You Die Every Day | Life-progress bar (enter age). Grey = "already dead." "How will you spend TODAY?" |
| 10 | Quality vs. Duration | Two life paths. 80yr autopilot vs 50yr fully-lived. Fill years with attention. Shorter lived-life wins |
| 11 | Perspective Toolkit | Match 4 scenarios to best technique (zoom/overhead/reduction/mortality) |
| 12 | The Paradox of Smallness | "Hopeless or liberated?" Two buttons. Marcus was most active emperor DESPITE cosmic perspective |
| 13 | Marcus in the Field | 3 quotes + what Marcus was doing when he wrote them |
| 14 | The Practice | Final scenario: apply all 4 perspective steps. Problem shrinks step by step |
| 15 | The Living Moment | Zoom slider again — zoom out to cosmic, then back to NOW. "Now" is vibrant and golden |
| 16 | Your Telescope Settings | Telescope SVG with 4 dials for each technique |
| 17 | Summary | Diamond/quadrant: Time / Space / Reduction / Mortality |
| 18 | Profile | Astronomer ≥75% / Stargazer ≥45% / Groundling <45% |
| 19 | Credits | |

**SVGs:** Telescope on tripod, Concentric zoom rings, Death mask (morphing), Overhead city grid, Diamond of perspective

---

## GAME 3: "The Desire Engine" — Desire + Wealth & Pleasure (Ch 5-6)

**Emoji:** ⚡ &nbsp; **Subtitle:** *"Getting what we want tends not to produce the satisfaction we imagined."*

**Narrative:** You are a **test subject** in a "Desire Lab." Scientists (the Stoics) show you how your desire machinery malfunctions.

**Colors:** desire `#e84393` (pink) · sated `#00b894` (green) · adapt `#f7b731` (gold) · wealth `#6c5ce7` (purple) · moderate `#0984e3` (blue)

**Signature mechanic — The Satisfaction Meter:** Fills when player "gets" desires — but drains automatically. Keeps draining no matter how fast you acquire. Only choosing "enough" stabilizes it.

| Slides | Section | Mechanic |
|--------|---------|----------|
| 0 | Title | Treadmill + dangling carrot SVG |
| 1 | The Promise | Pick a desire, click "Get it." Meter fills to 100% then drains. "Why is it draining?" |
| 2 | The Treadmill | Canvas treadmill. Click to run faster. Distance counter stays at zero. Only "stop" works |
| 3 | The Fever Drink | Thirst meter game. Each drink makes next thirst worse. Find the pattern. "Cure the fever" option |
| 4 | Succession of Desires | Fulfill desire → spawns 2 more. Exponential growth fills screen. "Stop" button |
| 5 | Before and After | Predict satisfaction at 1wk/1mo/6mo/1yr. Reveal hedonic adaptation curve |
| 6 | The Comparison Trap | Life satisfaction meter responds to comparisons, not reality. Nothing actually changed |
| 7 | Hidden Costs of Wealth | Interactive ledger. Acquire wealth, hidden costs auto-populate. Net benefit shrinks |
| 8 | Pleasure-Pain Cycle | Canvas sine wave. Adjust amplitude. Higher highs = lower lows. Moderate = stable positive |
| 9 | Natural vs. Artificial | Sort 8 desires into buckets. Natural: bounded, satisfiable. Artificial: unbounded, insatiable |
| 10 | Moderation as Enhancement | Two eating simulations. Glutton: declining bars. Moderate: steady high bars. Moderate wins total |
| 11 | Detachment with Use | Grip strength slider. Max grip = anxiety. Zero = nothing. Moderate = enjoy without fear of loss |
| 12 | The Real Wealth | Two paths to contentment. Acquire more (chase) vs Want less (move target). B is faster |
| 13 | Would a Stoic...? | Fun quiz with surprising answers. Stoics enjoy parties, drink wine, have fun |
| 14 | The Desire Audit | 5 desires: classify, predict adaptation, identify hidden costs, Stoic response |
| 15 | The Enough Line | Drag horizontal line on vertical axis. Below = needs (green). Above = traps (pink) |
| 16 | The Quiet Pleasures | External vs Internal pleasures. Click for "durability rating." Internal wins |
| 17 | Summary | Treadmill + adaptation curve + "enough" solution |
| 18 | Profile | Sage of Enough ≥75% / Moderate ≥45% / Thirsty <45% |
| 19 | Credits | |

**SVGs:** Treadmill with carrot, Satisfaction meter with crack/leak, Branching desire chain, Three hand positions (clenched/releasing/cupping), Enough line

---

## GAME 4: "The Reputation Game" — What Others Think + Valuation (Ch 7-8)

**Emoji:** 🎭 &nbsp; **Subtitle:** *"How much trouble he avoids by not looking to see what his neighbor does or thinks."*

**Narrative:** You are an **actor** performing roles written by others. The Stoics show you behind the curtain — the audience's opinion is noise.

**Colors:** fame `#e84393` (pink) · conform `#e17055` (orange) · insult `#d63031` (red) · value `#00b894` (green) · time `#f7b731` (gold) · mirror `#6c5ce7` (purple)

**Signature mechanic — The Hidden Integrity Meter:** An audience applause meter is visible. A hidden integrity meter is tracked secretly. Conventional choices → audience cheers, integrity drops. Stoic choices → audience boos, integrity rises. Revealed midway: "Which meter were you playing for?"

| Slides | Section | Mechanic |
|--------|---------|----------|
| 0 | Title | Theater masks SVG with strings being cut |
| 1 | The Sheep | Canvas flock. Player dot follows by default. Click to break away — elastic tether pulls back |
| 2 | Who Said That? | 5 quotes: Stoic philosopher or modern conformist? Tests anti-conformity stance |
| 3 | The Praise Trap | Click praise sources to reveal who they actually are. Rate how much their praise matters |
| 4 | Going Against | Canvas river of opinions. Flow with current (comfort pts) or push against (clarity pts) |
| 5 | Insult Immunity | Insult appears, 3 Stoic response options. 4 rounds with different insult types |
| 6 | The Response Lab | Complex criticism: classify as just/unjust/noise, choose appropriate response |
| 7 | The Present Moment | Clock face. "Now" is thin sliver. Click to shrink past/future worry zones back to now |
| 8 | Where Your Time Goes | Two budgets: money (careful) vs time (careless). Allocate 24 hours. Reveal waste |
| 9 | Invisible Prices | Opportunity cards with visible/hidden prices. Flip to see hidden costs. Re-evaluate |
| 10 | The Double Standard | Rate annoyance at others' behavior. Same scenario with YOU as actor. Gap revealed |
| 11 | The Mirror | Select a criticism you make of others. Mirror reflects it back as self-insight |
| 12 | The Audience Reveal | Hidden integrity meter shown. All choices replayed. Which meter guided you? |
| 13 | What Actually Matters | Drag-to-rank 6 items. Compare with Stoic ranking |
| 14 | Seneca's Portfolio | 3 stories of Seneca's detached enjoyment of wealth |
| 15 | Write Your Own Script | Life scenario: choose Stoic vs conventional. Audience applauds conventional; integrity rewards Stoic |
| 16 | Marcus at the Games | Marcus reading documents at gladiator games. Duty without enslavement |
| 17 | Summary | Dual framework: release others' opinions + revalue time |
| 18 | Profile | Free Agent ≥75% / Backstage Observer ≥45% / Player <45% |
| 19 | Credits | |

**SVGs:** Theater masks with strings, Flock with breakaway dot, Standing mirror, Clock with thin "now" sliver, Hidden-price card, Two meters side-by-side

---

## GAME 5: "The Stoic Forge" — Emotion + Adversity (Ch 9-10)

**Emoji:** 🔥 &nbsp; **Subtitle:** *"What stands in the way becomes the way."*

**Narrative:** You are a **blacksmith** at the Stoic Forge. Emotions and setbacks arrive as raw materials. Your job is to work them — not reject them.

**Colors:** anger `#d63031` (red) · fear `#6c5ce7` (purple) · grief `#0984e3` (blue) · forge `#e17055` (orange) · steel `#00b894` (green) · gold `#f7b731` (gold)

**Signature mechanic — The Forge Animation:** Raw adversity arrives as ore on a Canvas anvil. Player applies Stoic techniques as forge operations: delay (cooling), reframing (reshaping), acceptance (quenching). Too much heat = shatter. Correct tempering = useful tool with a name (green glow).

| Slides | Section | Mechanic |
|--------|---------|----------|
| 0 | Title | Anvil + hammer SVG |
| 1 | Feeling vs. Emotion | Small wave → add judgment ("terrible!") → tsunami. Or observe → manageable wave |
| 2 | The Physical First | Unexpected visual startle. "You flinched. That's natural. What you do NEXT matters" |
| 3 | The Anger Lab | 3 stages of anger. Intervene at stage 2 with delay (literal 10s timer). 4 scenarios |
| 4 | The Delay Tactic | Anger words flash rapidly. Do NOT click for 5 seconds. Timer counts down. Wait = words slow |
| 5 | Fear Dissection | Fear as locked box. Open → decompose: probability, severity, what's controllable. Box shrinks |
| 6 | Grief and the Stoic | Blue grief circle. Unhelpful self-talk inflates it. Stoic self-talk keeps it natural size |
| 7 | The Humor Reversal | Dramatic situations → "reframe with humor" button → absurd but liberating perspective |
| 8 | The Veteran's Response | Two responses: first-timer (dramatic) vs veteran (calm, effective). Which actually helps? |
| 9 | Adversity Arrives | Forge visual. Ore arrives. Three options: reject (piles up), be crushed, work it (anvil) |
| 10 | Obstacle Becomes the Way | 4 adversity scenarios. Choose interpretation: terrible / could be worse / opportunity to... |
| 11 | Anticipation | Morning meditation. Pre-write responses to 3 possible problems. Day plays out. Prepared = calm |
| 12 | The Bathhouse | Canvas bathhouse. Random events splash at you. "Complain" (0 pts) or "continue" (progress) |
| 13 | The Full Forge | Comprehensive: identify feeling → delay → decompose → reframe → forge. Canvas anvil animation |
| 14 | Friendly Avoidance | Sparring ring. Fight (waste), flee (they follow), sidestep (Stoic move) |
| 15 | Seneca's Earthquake | Read-through of real fear → real Stoic response. Humanizes the philosophy |
| 16 | The Forge Gallery | All forged "tools" on the wall. Click each to see original adversity + technique used |
| 17 | Summary | Raw Material → Technique → Product framework |
| 18 | Profile | Master Smith ≥75% / Apprentice ≥45% / Kindling <45% |
| 19 | Credits | |

**SVGs:** Anvil with hammer and glowing metal, Wave vs tsunami, Three stages of anger flow, Fear box (locked→open→small), Grief circle, Forge gallery wall

---

## GAME 6: "The Daily Practice" — Virtue + Learning + Critics (Ch 11-13)

**Emoji:** 📜 &nbsp; **Subtitle:** *"Stoicism is a demanding martial art. It takes practice."*

**Narrative:** You are a **Stoic apprentice** who has completed training (Games 1-5). Build a daily practice and face the critics.

**Colors:** virtue `#00b894` (green) · practice `#6c5ce7` (purple) · serve `#0984e3` (blue) · critic `#d63031` (red) · review `#f7b731` (gold) · honest `#e17055` (orange)

**Signature mechanic — The Nightly Review:** A simulated day plays out. Player applies Stoic principles, then self-assesses: "Which wrongs did I correct?" Self-assessment compared to objective scoring. The gap between self-perception and reality is the lesson.

| Slides | Section | Mechanic |
|--------|---------|----------|
| 0 | Title | Scroll + candle SVG |
| 1 | Virtue is Right Reason | Rules (rigid) vs reasoning (flexible). Examples where each fails/succeeds |
| 2 | The Byproduct | Two paths: chase happiness (dead end) vs pursue virtue (happiness found along the way) |
| 3 | Virtue Identification | 5 scenarios, match to 4 virtues (honesty, consistency, kindness, service) |
| 4 | Service | Overhead city from Game 2. Click dots to HELP them. City brightens as service spreads |
| 5 | Consistency | 4 pairs: same principle in easy vs hard situation. Does player respond the same way? |
| 6 | The Progress Model | Two students: A reads 100 texts, B reads 10 + practices. B overtakes A over time |
| 7 | The Epictetus Tracker | 10-day streak. Daily provocation. Stoic calm = streak +1. Lose it = reset. Reach 5+ |
| 8 | The Imagined Watcher | Scenario + "summon the watcher" button. Silhouette appears. Options re-evaluated |
| 9 | The Nightly Review | Simulated day replayed. Self-assess each event. Game reveals its assessment. Gap highlighted |
| 10 | Critic 1: Heartlessness | Debate format. Critic's case → pick best Stoic counter from 3 options |
| 11 | Critic 2: Impossibility | Same format. "Perfection is the direction, not the destination" |
| 12 | Critic 3: Hypocrisy | Same format. Seneca as student, not sage. Held wealth lightly |
| 13 | Integration Challenge | 5 complex scenarios requiring techniques from ALL previous games |
| 14 | The Full Day | 12-hour simulation: 3 morning + 3 afternoon + 3 evening events. Apply all principles |
| 15 | The Martial Art | Belt progression. White → black based on performance. "Even a white belt has begun" |
| 16 | The Personal Scroll | Compiled best moments. Generated personal Stoic toolkit |
| 17 | The Continuity | Modern parallels: CBT, resilience research, mindfulness |
| 18 | Profile | Practicing Stoic ≥75% / Earnest Student ≥45% / Philosopher <45% |
| 19 | Credits + Series Finale | All 6 games listed. Attribution to Farnsworth, Marcus, Seneca, Epictetus |

**SVGs:** Scroll with candle, Two diverging paths, Watcher silhouette, Belt progression, Daily cycle (morning→day→night circle)

---

## Implementation Plan per Game

Each game follows this build sequence:

1. Copy slide engine boilerplate from `thinking-gym-game/index.html`
2. Define colors, state object, audio wrappers
3. Build slides 0-2 (title + intro + first concept)
4. Build SVG illustrations inline (simple paths, technique colors)
5. Build interactive mechanics (levels 1-4)
6. Build profile scoring + archetypes
7. Build credits
8. Test: all slides, keyboard nav, dot nav, Canvas FX, audio, responsive scaling

## Verification Checklist (per game)
1. Open `index.html` — responsive scaling at various window sizes
2. Click through all ~20 slides — no addEventListener stacking
3. Test all interactive mechanics
4. Profile scoring produces correct results for different paths
5. Keyboard navigation (arrows) + dot navigation
6. Web Audio plays, sound toggle works
7. Canvas particles/transitions render
8. SVG illustrations display correctly at all scales
9. `overflow-y:auto` handles tall content
