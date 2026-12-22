# text-mangler
a single page that takes some text and messes with it in every way i could think of, shrink it, change its tone, sprinkle typos on it, make it sound like a pirate or just run a boring exact tool on it, built by going back and forth with a few different llms until it stopped breaking, the page has 6 tabs

* shrink / enlarge: cut or pad the text by a percentage, cheapest edits first and spread over the text, the slider only adds or removes edits so the text doesn't reshuffle
* tone: 52 tones in 4 groups (register, manner, emotion, attitude), each one runs the same layers as a personality, the slider is how hard it pushes
* typos: add typos by percentage, fix typos (an 80k word dictionary cleaned against hunspell, about 900 common misspellings, american english, grammar rules for their/there, to/too, its/it's, me and him, everybody have, fewer/less, whose/who's and more, works offline) or clean up spacing and capitals
* personality: 138 voices like pirate, wizard, drunk, hemingway, vowel thief, gollum, negative nancy, positive poly, syllable eater and syllable adder, strength slider goes from a light touch to all out. voices take away as well as add: terse ones (hemingway, minimal, telegram, zombie, drill sergeant) shrink the text first and cut asides, trailing clauses and whole middle sentences, wordy ones (legalese, bureaucrat, romance novel) stretch it, shy and forgetful ones trail off mid sentence, the vowel thief eats vowels, stream of consciousness drops all punctuation. long sentences get cut first, short ones are left alone. closers react to the sentence they follow (a question gets a different closer than a gloomy sentence), some voices get stronger or weaker towards the end (drunk, stressed, sleepy) and nothing in quotes, links or numbers is ever touched
* tools: 155 exact one click tools, case, reverse, encode, sort lines, word counts and so on. new groups: lookup (define, synonyms, antonyms, rhymes, word forms, word finder like c?t or un*able, anagrams, spelling report), writing (readability scores, filler and hedge words, passive voice, long sentences, cliches) and format (json pretty and minify, markdown to html, lorem ipsum)
* git commit: crams a commit message into a character limit (72 by default, github cuts commit subjects there), it only starts shrinking once the message is over the limit and tries the mildest tricks first, joining lines, tight punctuation, short phrases, symbols, numbers, dropping a/an/the and helper words, dev shorthand (config, repo, deps), sms shortening, syllable eating, dropping inner vowels, camelCase joining and as a last resort a hard cut with an ellipsis, every trick can be ticked off and you can add your own abbreviations, links, #123, hashes, paths, flags and `code` are never touched
* the fun mode got a lot more to play with: input can be one message joined into one line, just the subject (the body stays as is) or one commit per line (paste a git log), wrap reserves room for a start like `fix:` and an end like `(#123)`, spare keeps a few characters of safety margin, keep protects words you never want touched, you can count characters, bytes or width (emoji = 2), and a ruler under the meter shows exactly where the cut falls
* the commit tricks are now sorted in five tiers and always run in that order: lossless (tidy spaces, squashed repeats, github short refs like `owner/repo#12` and 7 character hashes, one character symbols like … and —, no final full stop), tidy (tight punctuation, no oxford comma, joined hyphens, plainer shorter words like utilize -> use), telegraphic (a/an/the, filler, "I" and "this commit", imperative verbs), slang and mangling last. nothing destructive runs while a gentler trick can still do the job
* it also hands back what it didn't need: if a trick overshoots, the most destructive of its edits get undone, so the message lands as close under the limit as it can instead of way below it
* never go over the limit (on by default): if your ticked tricks aren't enough it calls in the unticked ones, mildest first and the odd ones (gitmoji, puns, ligatures, squared units) last, and only then cuts the end with an ellipsis, so the result always fits. untick it if you want only what you ticked to run. the repo box (`owner/name`) turns that repo's own issue, pr and commit links into plain `#12` or a short hash
* the tab shows a one line summary of what happened (saved, hardest tier used, words intact, chips per trick, auto ones marked) and each tier has its own all/none buttons, there is a new lossless mood
* more tricks: acronyms (pull request to PR), tight symbols, units/days/months, and three off by default ones, gitmoji words (fix to a bug emoji), number puns (create to cr8) and ligatures (fi, fl, ff, st as one character), each trick shows how many characters it saved, and the mood buttons (gentle, balanced, savage, everything) tick a ready made set
* copy as can turn the result into a ready `git commit -m` command for bash/zsh or powershell, blank lines become extra -m parts, and the page shows how many of your words survived
* git commit also has a boring mode (the other one is the fun cram mode above), it checks the message like commitlint and fixes what it can: conventional types (feat, fix, docs, refactor ...) picked from the subject or from the type box, lowercase imperative subject with no full stop, no slang or emoji or wip, header limit with the overflow moved into the body, blank lines, wrapped body, tidy footer (closes #12 moves out of the header), every rule can be ticked off, and what can't be fixed is rejected and locks copy until it passes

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

## data files

* data-dictionary.js: the word list for fixing typos, about 80k words ranked by frequency. it was built from the old list cleaned against the hunspell en_US and en_GB dictionaries, so junk words like sned or verry no longer count as real words and steal corrections
* data-lexicon.js: definitions, synonyms and antonyms (WordNet 3.0) plus pronunciations for rhymes (CMU pronouncing dictionary), about 34k words, loaded once the first time a lookup tool runs. keep it next to index.html
* both files were built offline once, the page itself needs nothing but these files

## credits and licenses

* WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved. WordNet is used under the WordNet license https://wordnet.princeton.edu/license-and-commercial-use
* CMU Pronouncing Dictionary, Carnegie Mellon University, BSD style license
* hunspell en_US / en_GB word lists (SCOWL and related projects, permissive licenses) were only used to clean the dictionary at build time
