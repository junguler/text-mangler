# text-mangler
a single page that takes some text and messes with it in every way i could think of, shrink it, change its tone, sprinkle typos on it, make it sound like a pirate or just run a boring exact tool on it, built by going back and forth with a few different llms until it stopped breaking, the page has 5 tabs

* shrink / enlarge: cut or pad the text by a percentage, shrinking takes the cheapest edits first (filler, wordy phrases, plain words, trailing clauses, least important sentences, then shortcuts and vowels) and spreads them across the text, enlarging uses fuller words, connectors, doublets and restatements without adding facts, moving the slider only adds or removes edits so the text doesn't reshuffle
* tone: 44 tones in 4 groups, register (formal, casual, simplify, business, academic, eloquent, bureaucratic, objective), manner (polite, blunt, friendly, diplomatic, commanding, persuasive, cautious, evasive), emotion (excited, deadpan, urgent, apologetic, anxious, angry, heartfelt, grateful, affectionate, nostalgic, dramatic, empathetic, reassuring, encouraging) and attitude (confident, hesitant, sarcastic, optimistic, pessimistic, skeptical, condescending, humble, boastful, defensive, dismissive, curious, playful, mysterious), every tone runs the same layers as a personality (word ladders, removals, phrase tables, sentence rewrites, openers and closers) and the slider is how hard it pushes
* typos: add typos by percentage, fix typos (dictionary + american english grammar, works offline) or clean up spacing and capitals
* personality: 88 voices like pirate, wizard, drunk, negative nancy, positive poly, syllable eater and syllable adder, strength slider goes from a light touch to all out
* tools: 115 exact one click tools, case, reverse, encode, sort lines, word counts and so on

a few more things

* it's all rule based and runs on your device, same text + same seed gives the same result, reroll changes the seed
* pipeline: chain steps from different tabs and run them in one go
* show changes highlights what was changed, quotes, links and numbers are left alone unless you untick the box
* load a text file (or drag one in) and save the output as .txt
* english only for now

## ai assist
there is an optional tick box that lets a small language model do the same jobs, it runs inside your browser with [wllama](https://github.com/ngxson/wllama) (llama.cpp as webassembly), you bring your own .gguf file, the page suggests LFM2.5-350M Q4_K_M (229 MB), models are never in this repo (github rejects files over 100 MB) so everyone loads their own

the page works fully without it, the ai engine (about 11 MB) is only fetched when you load a model, the rule based version is faster and does some jobs better

## files
this is a self contained project, nothing to install and nothing leaves your device, keep these files in one folder

* index.html: the whole app, markup, css and every script in one file
* data-dictionary.js: the spelling dictionary used by fix typos, pure data, 1.4 MB
* coi-serviceworker.js: lets the ai use multiple threads on github pages, a service worker has to be its own file so it can't live inside index.html
* wllama.wasm and wllama-wasm.js: the ai engine, only touched when you load a model (wllama-wasm.js is only used when you open the page from a file)

github pages are static, meaning this code runs on your device, you can just make a local copy of the folder if you don't want to always open the site, the only catch is that the ai runs on a single thread when you open it from a file
