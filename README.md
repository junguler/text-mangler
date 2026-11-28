# Text Mangler

Word and sentence tools that run entirely in your browser: shrink / enlarge, tone, typos, personalities and
text tools. Optionally, a small language model (wllama / llama.cpp in WebAssembly) can do the same jobs
better. Nothing is uploaded anywhere.

## Files

| File | Size | Role |
|---|---|---|
| `index.html` | 300 KB | the whole app in one file: markup, CSS, and all scripts (engine, grammar, persona engine, personalities, tools, AI tasks, UI, AI card, and the wllama glue) |
| `data-dictionary.js` | 1.4 MB | spelling / phonetics dictionary (pure data) |
| `wllama.wasm` | 10.8 MB | llama.cpp as WebAssembly (official wllama 4.0.0 file). Fetched on first model load, on http(s) hosting |
| `wllama-wasm.js` | 14.5 MB | the same runtime as base64 in a script. Only used when the page is opened from a file |
| `coi-serviceworker.js` | 2 KB | enables multi-threading on http(s) hosting such as GitHub Pages. A service worker has to be its own file, so it cannot go into `index.html` |

Keep these files in one folder. The page works without the last three until you use AI assist; the AI engine
(about 11 MB) is fetched only when you load a model.

## Personalities and tools

- **Personality**: 88 voices (pirate, wizard, legalese, butler, drill sergeant, soap opera, zen guru, emoji lover,
  text-speak, customer service, nature documentary, Negative Nancy, Positive Poly, Syllable eater, Syllable adder, and more;
  newest: Backwards sage, Lisper, Spoonerist, Malapropist, Telegram, Newspaper headline, Minimalist, Brutally blunt, Sleepy,
  Over-caffeinated, Echo, Dramatic pauser, Hedger, Pedant, Passive-aggressive, Cat, Gamer, Hipster, Startup founder, Dad,
  Wine snob, Tour guide, Space captain, Town crier, Theater diva, Supervillain, Mad scientist, Hangry, Deductive detective,
  Auctioneer, Fortune teller, Philosopher).
  Each is a table in the personalities section of `index.html`, run through layers by `pers()` using the helpers in the persona engine section of `index.html`:
  1. **valence** (`val`): positive / negative voices flip or drop the words that clash with them, understanding negation
     ("not bad" is positive, so Negative Nancy drops the "not"; "not happy" is already negative and stays). Her openers
     and closers are filtered too, so Nancy never says "wonderful" and Poly never says "terrible".
  2. **removal** (`rm`): what the voice would never say: `excl` `ellip` `caps` `lc` `contr` `apos` `comma` `period` `hedge`
     `int` `polite` `adv` `art` `rush` `slang` `long` `adj` (decorative adjectives) `fill` (just, actually, basically...)
     `conj` (but / so / because start a new sentence) `subj` (drops a leading I / We) `aux` (is / are / was / were) (long words become `lw`, e.g. dog says bork).
  3. **swaps** (`sw`, `rx`): the voice's own vocabulary.
  4. **word level**: `syl` (syllable eater: keeps the first syllable, bites the middle and end, leaves tom'row style
     crumbs, only swallows little function words), `pad` (syllable adder: schwa vowels, echoed syllables, prefixes and
     padded endings, never touching the, that, with...) and the optional per-word `fn`.
  5. **injection**: openers (`pre`), closers (`post`) and fillers (`mid`) are spread evenly instead of rolled per sentence,
     drawn from a shuffled bag so nothing repeats until every phrase was used; the first sentence gets an opener, the last a
     closer; valence voices give the injections to the sentences that do not yet sound like the voice.
  6. **final hook** (`fin`, optional): a function `(text, rng, strength)` run on the finished text, for effects that need the whole
     sentence (echo, run-on sentences, cleaning up pauses).
  Voices can also rewrite whole phrases with a function in `rx` (the Backwards sage reorders sentences, the Spoonerist swaps
  the first sounds of neighboring words). A / an is fixed after swaps, and the status line under the output shows what the voice did (flipped, removed,
  syllables eaten or added, phrases added). Copy an existing entry to add a voice, give it a name in `PN`, and optionally a
  one-line style note in `PD` that the AI uses.
- **Tools**: 115 exact text tools in groups (Case, Reverse, Style, Encode, Lines, Analyze, Clean), defined in
  the tools section of `index.html` as `key:[name, function, protect]`. List a new one in `TG` to place it in a group.

## Look

Flat dark theme: 1px lines, no shadows, no text stroke. It lives in `<style id="dark-reskin">` and a small script right under it in `index.html`.

- **Color per visit**: every page load picks one of six accents (yellow, green, cyan, blue, magenta, red) at random, never the same twice in a row
  (remembered in `localStorage` under `tmThemeLast`), and tints the page surfaces, lines, text and the accent with it. Contrast is re-checked
  (accent against the page at 3:1 or better, black text on every accent fill at 4.5:1 or better).
- **Color per tab**: each tab gets its own color by rotating the hue of the visit color (Shrink 0, Tone +72, Typos +144, Personality +216, Tools +288;
  Fix typos +180 and Clean up +108 inside the Typos tab). Inactive tabs show their color as an underline, the active tab is filled with it, and the
  slider, output border, highlights and checkboxes follow the active tab. To change the spread, edit `TABHUE` in the script.
- The untinted fallback values (purple accent) are at the top of the reskin style block.

## AI assist

## Fix typos, offline (no AI needed)

Typos > Fix typos corrects spelling with the built-in dictionary, then `grammar.js` fixes American English
grammar slips. Two ticks on the tab switch the parts: **Grammar** and **US spelling** (both on by default,
remembered). Names, ALL-CAPS words, URLs, e-mail addresses, numbers and file extensions are left alone, and
every rule only fires on a pattern that is wrong in practice, so correct text comes back unchanged.

| Group | Examples |
|---|---|
| Homophones and look-alikes | their/there/they're, your/you're, its/it's, whose/who's, then/than, to/too, affect/effect, lose/loose, breath/breathe, advice/advise, weather/whether, where/were, were/we're, maybe/may be, everyday/every day |
| Verbs | would of -> would have, he don't -> he doesn't, she go -> she goes, they is -> they are, I seen -> I saw, I done it -> I did it, have went -> have gone, there is many -> there are many |
| Articles | a apple -> an apple, an university -> a university (hour, honest, user, one, European and similar cases handled) |
| Words run together | alot, incase, infact, aswell, noone, atleast, thankyou, eachother |
| Contractions | dont, im, youre, theyre, wouldve and about 20 more get their apostrophe |
| Cleanup | repeated words (the the), I and I'm, sentence capitals, days, months, languages, double spaces, space before , . ! ? and after , . ! ? : |
| US spelling | colour/color, realise/realize, centre/center, travelled/traveled, grey/gray, mum/mom, programme/program, defence/defense and about 1,200 inflected forms |

Subject-verb rules skip questions, "let it go / make it work" and the subjunctive ("I suggest that he go").

Tick **AI assist** under the controls. Every tab keeps working exactly as before, instantly, with its local
rules. With AI assist on you also get **Run AI**, and the Output panel gets a **Local / AI** switch.

| Tab / mode | AI does |
|---|---|
| Shrink / Enlarge | rewrites to the target word count the slider implies (shorten, or fuller wording without new facts) |
| Tone (formal, casual, simplify) | rewrites in that tone; the Amount slider sets how strongly |
| Typos > Fix typos | polishes the offline-corrected text (dictionary + grammar rules): remaining spelling and grammar |
| Personality | rewrites in the chosen voice; Strength sets how far it goes |
| Typos > Add typos, Clean up; Tools | stay local on purpose: exact rules, and a small model does them worse |

How it behaves:

- The line under the buttons always says what Run AI will do for the current setting, or why AI does not apply.
- Changing any setting or the input switches the Output back to Local. AI results are kept (last 12), so
  returning to the same setting brings the AI version back without running again. Reroll makes a new AI version.
- Copy, Save and Use as input act on whichever version is showing. Show changes works on both.
- "Protect quoted text" is checked after the AI answers: if a quote, link, number or #tag changed, the status
  line under the output warns you with the items.
- Creativity is set to a low suggested value for each task (small models do best low). Add an optional
  "Also" instruction next to it; it is added to every AI run.
- The Pipeline stays local. While it is ON, AI assist is paused.

### The AI panel and the i button

The panel under the controls holds everything you use or configure: the on/off tick, the status (badge, model,
clock), Run AI / Stop, Load .gguf / Reload / Unload, the line saying what Run AI will do, the progress message,
Creativity and the optional Also instruction. The loading steps (Engine, Model, Ready) show only while a model
loads or if loading fails. **Settings and details** (collapsed; it opens by itself if loading fails) holds Engine,
Context, Try WebGPU, the status details and the Activity log.

The small lowercase **i** button next to "AI assist" is info only: a getting-started window with a quick start
and which model to download. It changes nothing.

1. Download a GGUF model once (see Which model? in the i window; suggested: LFM2.5-350M Q4_K_M, 229 MB).
2. Load .gguf (or drop the file on the AI panel). The panel shows the steps, a clock and the status.
   Unload frees the memory; Reload loads the same file again.
3. Engine, Context and Try WebGPU apply when a model loads; change them under Settings and details, then press Reload.
4. If your text plus the answer does not fit the context, the length limit is lowered automatically; if the
   text alone does not fit, the run is refused with the numbers.
5. Multi-threading needs http(s) hosting. From a file the status says "single thread" and why.

### Engine source

- **Bundled** (default) uses `wllama.js` + `wllama.wasm` from this folder and works offline.
- **CDN** fetches both from jsDelivr at the wllama version typed next to it (default in `ENGINE.ver` at the
  top of `ai.js`). Use it when a model needs a newer llama.cpp. It needs internet and a network that can reach
  cdn.jsdelivr.net. The Content-Security-Policy in `index.html` allows jsDelivr for this; remove those two
  entries to make the page strictly offline.
- Model files are never put in the repo (GitHub rejects files over 100 MB). Each visitor loads their own.
- The bundled engine is a fixed llama.cpp build (shown in the status). A brand-new model architecture can need
  a newer engine: use the CDN source or replace `wllama.js` and `wllama.wasm`. Models that reuse existing
  architectures just work.
