# Lab 10: Word Embeddings — Draft Answers

*Setup used: text8 Wikipedia sample, first 3,000,000 tokens (2,717,408 kept after restricting to the 10,000 most frequent words), 100-dimensional vectors for all four methods.*

*Note: word2vec trains on several CPU threads, so it gives slightly different results each time it is rerun, even with a fixed seed. LSA, PPMI+SVD and GloVe gave identical numbers on every run.*

---

## Exercise 1: Try your own words

Words used: `art, hill, car, country, sky` (table saved to `ex-1.csv`)

| | LSA | word2vec | GloVe | PPMI+SVD |
|---|---|---|---|---|
| **art** | painting, artistic, paintings, aesthetic, aesthetics, sculpture | deco, sculpture, painting, museums, furniture, arts | deco, fine, architecture, baroque, conceptual, gallery | painting, sculpture, artistic, arts, paintings, deco |
| **hill** | town, street, shops, streets, situated, park | avenue, cemetery, erie, heights, spree, chapel | chapel, castle, groom, near, fort, lake | park, mount, near, cemetery, situated, castle |
| **car** | cars, racing, motorcycles, benz, auto, audi | racing, automobile, driver, cars, touring, manufacturer | driver, race, touring, racing, luxury, stock | cars, automobile, audi, racing, benz, auto |
| **country** | burundi, cia, benin, angola, factbook, landlocked | region, populated, economies, nation, neighbouring, landlocked | economy, brazil, europe, america, throughout, africa | economies, botswana, demographics, landlocked, angola, burkina |
| **sky** | stars, aldebaran, brightest, star, constellations, sun | brightest, shining, galaxy, aldebaran, antares, arcturus | deep, visible, leaves, night, fish, mount | brightest, stars, arcturus, constellation, constellations, centauri |

**country.** word2vec made the most sense: *region, nation, populated, neighbouring, landlocked*. *Nation* is close to a true synonym, and *region* is the same kind of thing. LSA looked strangest: *burundi, cia, benin, angola, factbook*. Many Wikipedia country articles were copied from the CIA World Factbook, so in 200-word passages "country" sits next to "CIA", "Factbook" and the names of small African countries. That reflects where the text came from, not what the word means. PPMI shows the same effect (*botswana, demographics, burkina*). GloVe gave continents and country names (*brazil, europe, africa*), which are related but not interchangeable.

**sky.** LSA, word2vec and PPMI all gave **astronomy** words (*stars, brightest, constellations, aldebaran, arcturus, antares*). In Wikipedia, "sky" mostly appears in star articles ("the brightest star in the night sky"), so its neighbors are topical, not synonyms. PPMI's list was the most coherent. GloVe looked strangest: *deep, visible, leaves, night, fish, mount* has no clear theme, which fits GloVe's low test scores in Part 2.

**Same thing vs. same topic.** Most neighbors are *about the same topic*, not the same meaning. The clearest same-meaning case is **car**, where word2vec and PPMI both found *automobile* (and LSA/PPMI found *auto*). GloVe's *car* neighbors were all motor racing (*driver, race, touring, stock*), which is topic only. The methods also differ in another way. word2vec and GloVe pick up fixed phrases from nearby words (*art → deco* from "art deco", *art → fine* from "fine art"). LSA, which looks at whole 200-word passages, gives broader topic words (*art → aesthetic, aesthetics*; *hill → town, street, shops*).

---

## Exercise 2(a): Read the table

| Method | Similarity (WordSim-353) | Analogy accuracy | Build time (s) |
|---|---|---|---|
| LSA (k=100) | 0.601 | 0.261 | 1.2 |
| word2vec (window=5, skip-gram) | 0.573 | 0.220 | 3.4 |
| GloVe | 0.455 | 0.158 | 125.7 |
| PPMI+SVD (k=100) | **0.688** | **0.302** | 7.9 |

1. **PPMI+SVD** had the highest score on both tests: 0.688 similarity and 30.2% of analogies correct.
2. **LSA** was the fastest to build (about 1.2 s). **GloVe** was by far the slowest (about 126 s, roughly 100× slower than LSA).
3. Yes. The ranking is identical on both tests: PPMI > LSA > word2vec > GloVe. That won't always hold, because the two tests measure different things (see Wrap-up Q4).
4. The spread is larger than I'd expect for "cousins": GloVe scored 0.455 and PPMI 0.688. The likely reason is the small corpus (about 2.7 M words). GloVe and word2vec are trained iteratively, so with little data and few passes (25 for GloVe, 5 for word2vec) they are probably undertrained. LSA and PPMI+SVD compute an exact SVD of a count table and don't depend on how long training runs. This matches Levy and Goldberg's finding that count-based PPMI methods are competitive with or better than word2vec on smaller corpora. Also, GloVe's slowest build time didn't buy better quality here.

---

## Exercise 2(b): Analogies by hand

I added three analogies to the five starters: a capital (*tokyo : japan :: beijing*), a verb form (*do : did :: go*) and a family relation (*father : mother :: uncle*). Table saved to `ex-2b.csv`.

| Question (expected) | LSA | word2vec | GloVe | PPMI+SVD |
|---|---|---|---|---|
| man : king :: woman : ? (queen) | burgundy, daughter, heir | castile, daughter, throne | brother, daughter, son | daughter, castile, princess |
| paris : france :: london : ? (england) | macmillan, kent, elizabeth | norway, holland, thailand | kingdom, **england**, wales | **england**, kingdom, scotland |
| good : better :: bad : ? (worse) | despite, **worse**, slow | jobs, pentium, sophisticated | harder, expensive, suited | innovative, keyboard, poor |
| walk : walking :: jump : ? (jumping) | styles, piece, pieces | curve, detector, sliding | splitting, vowel, egg | rotating, moves, whenever |
| france : french :: germany : ? (german) | **german**, karl, prussian | **german**, polish, hungarian | **german**, polish, dutch | **german**, austrian, swiss |
| tokyo : japan :: beijing : ? (china) | **china**, chinese, taiwan | **china**, turkey, iran | **china**, america, india | **china**, taiwan, philippines |
| do : did :: go : ? (went) | had, gave, was | **went**, going, threw | **went**, back, ahead | wanted, decided, came |
| father : mother :: uncle : ? (aunt) | wife, brother, daughter | widow, niece, maternal | cousin, wife, grandfather | cousin, niece, daughter |

**Worked on all four models (top answer):** *france : french :: germany : german* and *tokyo : japan :: beijing : china*. The second and third answers are also the right type (nationalities: *polish, austrian*; Asian countries: *taiwan, philippines*).

**Partly worked:**
- *do : did :: go : went*: word2vec and GloVe got *went* as their first answer.
- *paris : france :: london : england*: PPMI got it first and GloVe second.
- *good : better :: bad : worse*: only LSA (second answer).

**Failed everywhere:** *king → queen*, *walking → jumping* and *uncle → aunt*.

**Wrong but sensible answers:**
- *do : did :: go*: LSA's *had, gave, was* and PPMI's *wanted, decided, came* are all **past-tense verbs**. The models learned the "make it past tense" direction but landed on the wrong verb.
- *uncle → wife, niece, widow, daughter*: mostly **female relatives**. The "male → female" direction worked, but the result missed *aunt*.
- *king → daughter, princess, heir*: female and royal, just not *queen*.
- *london → norway, holland, thailand* (word2vec): wrong, but all countries, so it understood the answer should be a country.

**Why some kinds are easier:** Countries, capitals and nationalities appear constantly in Wikipedia in very regular sentences ("Tokyo, the capital of Japan", "the German army"). That gives a strong, consistent "capital → country" or "country → adjective" direction across many pairs. Verb forms (*walking, jumping*) and family words are much rarer in encyclopedia text, and with only 10,000 words kept, *jumping* or *aunt* may be missing or barely seen. *went* worked better than *jumping* because it is very frequent. The king analogy fails because history articles about kings are dominated by specific dynasties (*castile, burgundy*), so the *king* vector is more "European history" than "male ruler". word2vec's answers also shift between reruns (it got *bad → worse* in an earlier run and lost it here), which shows how fragile analogies are on a small corpus.

---

## Exercise 3: Turning the knobs

### Knob 1: word2vec window

**Prediction:** a small window (2) gives more *interchangeable* neighbors, and a large window (10) gives more *topical* neighbors.

| | window = 2 | window = 10 |
|---|---|---|
| king | darius, alexius, patriarch, alfonso, prince, macedon | vii, macedon, darius, aragon, regent, castile |
| war | wars, wwii, invasion, revolution, rebellion, outbreak | wwii, outbreak, occupation, pact, bombed, invasion |
| music | dance, pop, folk, drama, hip, hop | folk, orchestra, instrumental, pop, orchestral, musical |
| computer | digital, programmer, video, computers, iie, desktop | computers, computing, programmers, interface, graphical, laptop |

| | similarity | analogy |
|---|---|---|
| window = 2 | 0.497 | 0.172 |
| window = 10 | **0.630** | **0.257** |

My prediction was mostly right:
- **war:** window 2 gives other kinds of conflict that could replace *war* in a sentence (*wars, revolution, rebellion, invasion*). Window 10 gives events around a war (*occupation, pact, bombed*).
- **king:** window 2 gives names of individual rulers (*darius, alexius, alfonso*), and *patriarch* has a similar title-like role. Window 10 gives kingdoms (*aragon, castile, macedon*) and *regent*.
- **music:** window 2 gives genres and other performing arts (*dance, pop, folk, drama*) plus *hip, hop* from "hip hop", which only a tiny window picks up. Window 10 turns orchestral and topical (*orchestra, instrumental, orchestral*).
- **computer** went the other way: window 10 gave closer substitutes (*computers, computing, laptop*), and window 2 gave adjectives that come right before the word (*digital, video, desktop*).

The **large window won both tests** (0.630 vs 0.497 similarity, 0.257 vs 0.172 analogy). It even beat the default window = 5 (0.573 / 0.220). WordSim-353 mixes "similar" and "related" pairs, so topical neighbors score well. A large window also sees more context per word, which helps on a small corpus.

### Knob 2: LSA dimensions *k*

| k | similarity | analogy | build time (s) |
|---|---|---|---|
| 10 | 0.406 | 0.029 | 0.28 |
| 100 | 0.601 | 0.261 | 1.21 |
| 300 | **0.651** | **0.280** | 4.29 |

Both scores go up as *k* grows, but with diminishing returns. Going from 10 to 100 added 0.195 similarity and 23 analogy points. Going from 100 to 300 added only 0.05 and 2 points, for three to four times the build time. More wasn't worse in the range I tried, but the gains are flattening; at some larger *k* the extra dimensions would mostly capture noise in this particular text.

The neighbor lists also change. At k = 10 they are vague and broad: *king → alexander, emperor, agnes, naples, ruler* and *computer → windows, software, unix, mouse*. Ten directions can only separate rough topics such as "history" and "computing". At k = 300 they are sharper and closer to the word itself: *king → monarchs, kings, throne* and *computer → computers, computing, computation*.

### Knob 3: LSA passage length

| passage | similarity | analogy |
|---|---|---|
| 20 words | 0.452 | 0.108 |
| 200 words | **0.601** | 0.261 |
| 1000 words | 0.542 | **0.264** |

Passage length plays the same role as word2vec's window: it decides how close two words must be to count as co-occurring. With 20-word passages, LSA's neighbors look like small-window word2vec: specific, interchangeable names (*king → macedon, iii, castile, philip, afonso*; *music → pop, rock, albums, folk*). With 1000-word passages they turn topical (*king → murdered, son*; *music → performances, artists*).

Unlike word2vec, where the larger window was better, LSA peaked in the middle (200 words) on similarity, and analogy accuracy was flat from 200 to 1000. 20-word passages also did badly on both tests. Each 20-word passage has very few words, so the passage-by-word table is extremely sparse and noisy, and the SVD has little to work with.

---

## Exercise 4(a): Sorting forum posts

| Representation | accuracy |
|---|---|
| LSA learned on these posts | **0.812** |
| TF-IDF (no embeddings) | 0.810 |
| average of LSA (Wikipedia) | 0.757 |
| average of PPMI+SVD (Wikipedia) | 0.756 |
| average of word2vec (Wikipedia) | 0.739 |
| average of GloVe (Wikipedia) | 0.691 |

The two methods learned **from the posts themselves** won and are essentially tied (0.812 vs 0.810). All the Wikipedia vectors were 5 to 12 points behind.

This differs from Part 2, where PPMI was the clear winner. Among the Wikipedia vectors, though, the order is roughly the same as in Part 2: PPMI and LSA near the top (0.756 to 0.757) and GloVe last (0.691).

Why the Wikipedia vectors lose:
- **Domain mismatch.** Forum posts use slang, names (hockey players, teams) and technical jargon that are rare in, or missing from, a 10,000-word Wikipedia vocabulary, so those words are simply dropped.
- **Averaging blurs the signal.** Averaging all word vectors into one vector loses the few highly specific words that give a post's topic away. TF-IDF keeps each word as its own feature.
- **Plenty of labeled data.** With 3,397 labeled training posts, TF-IDF plus logistic regression can learn directly which words matter for each group.

**When Wikipedia vectors would be better:** with very few labeled posts (say 10 to 50 per group). Then TF-IDF can't learn which words matter, because most test words were never seen in training. Pretrained vectors already know that *physician* is close to *doctor* or that *astronaut* is close to *shuttle*, so a post can be classified from words the classifier never saw labeled.

---

## Exercise 4(b): Searching posts

Number of the top 10 results from the expected newsgroup:

| Query (expected group) | TF-IDF | LSA (posts) | LSA (wiki) | word2vec | GloVe | PPMI |
|---|---|---|---|---|---|---|
| rocket orbit launch payload (sci.space) | 10 | 10 | 10 | 10 | 6 | 10 |
| astronaut spacecraft (sci.space) | 10 | 10 | 10 | 10 | 2 | 10 |
| physician illness (sci.med) | 9 | 10 | **10** | 6 | 2 | **10** |
| pictures pixels (comp.graphics) | 6 | 5 | 5 | 6 | 6 | 5 |
| religion god (alt.atheism) | 10 | 10 | 10 | 10 | 10 | 10 |
| gun bullet weapon (talk.politics.guns) | 8 | 10 | 8 | 3 | 2 | 5 |
| neighbor society (no single right group) | 7 atheism | 8 atheism | 4 atheism, 3 guns | scattered | 6 space | 4 space |

**Worked well:**
- *religion god*: 10/10 for every method, including GloVe.
- The two space queries: perfect for every method except GloVe.
- *physician illness*: 10/10 for both LSAs and PPMI.

**Worked poorly:**
- *pictures pixels*: 5 or 6 out of 10 for every method, mixed with sci.med and sci.space results, probably from medical imaging and space images.
- *gun bullet weapon* with the Wikipedia embeddings. word2vec returned **7 sci.space** posts and PPMI 4. In Wikipedia, *weapon* and *bullet* sit next to *missile, rocket, ballistic, launch* in military articles, so the Wikipedia vectors connect guns with rockets. The forum's own data (TF-IDF 8, LSA on posts 10) knows that gun talk belongs in talk.politics.guns.
- *neighbor society* is a vague query. The posts-trained methods consistently sent it to alt.atheism (where morality and society are discussed), while the Wikipedia embeddings scattered it across all groups.

**Did embeddings beat TF-IDF on a query with different words?** Only once, and slightly. On *physician illness*, LSA (Wikipedia) and PPMI got 10/10 against TF-IDF's 9/10. None of my queries really used words that are absent from the posts: TF-IDF got 10/10 on *astronaut spacecraft*, so those words do appear there. On *gun bullet weapon*, TF-IDF clearly beat every Wikipedia embedding.

**What this says about embeddings:** they help with **vocabulary mismatch**, where the query and the document say the same thing in different words. When the query's exact words are present, TF-IDF is already very good, and embeddings mostly add noise. They also bring in the *training corpus's* associations (Wikipedia links guns with rockets), which can pull results toward the wrong topic. Bad embeddings (GloVe here) hurt consistently.

---

## Exercise 5: The Federalist showdown

| Representation | balanced accuracy | disputed papers assigned to Madison (of 12) |
|---|---|---|
| Counts of 40 function words | **0.832** | **12** |
| LSA on the papers (keeping common words) | **0.832** | **12** |
| LSA on the papers (common words removed) | 0.791 | 12 |
| average of PPMI+SVD (Wikipedia) | 0.685 | 8 |
| average of word2vec (Wikipedia) | 0.667 | 7 |
| average of LSA (Wikipedia) | 0.660 | 11 |
| TF-IDF (no embeddings) | 0.658 | 7 |
| average of GloVe (Wikipedia) | 0.637 | 8 |

1. **Counting 40 function words** tied for best (0.832) with LSA trained on the papers with common words kept. The Wikipedia embeddings came in at 0.637 to 0.685, 15 to 20 points below the 1963 method, closer to a coin flip than to the winners. A 40-number feature built from 1960s statistics beat 100-dimensional embeddings.

2. **Removing common words** dropped LSA from 0.832 to 0.791. Words like *upon, on, by, there, whilst* carry the authors' habits, the "fingerprint" Mosteller and Wallace used, so removing them throws away the strongest evidence. For finding synonyms these same words are noise: *the* and *of* sit next to every noun, so they tell you nothing about what a particular noun means. That's why meaning-oriented methods discard or down-weight them. LSA still reached 0.791 without them, which suggests topic words alone separate the two authors fairly well. That is a warning sign (see Exercise 6).

3. **Disputed papers assigned to Madison:** function words, both versions of LSA on the papers: 12/12. LSA (Wikipedia): 11. GloVe and PPMI: 8. word2vec and TF-IDF: 7.
   Getting 12/12 is not enough to trust a method on its own. The disputed papers (49–58, 62–63) discuss the structure of government and Congress, the same subjects as Madison's known papers (37–48). A method that only recognizes topics would say "Madison" for topic reasons and still match the historians' answer. The function-word method is more trustworthy because it gets 12/12 using features (*upon* vs *on*) that have nothing to do with subject matter. The "LSA, common words removed" result of 12/12 is the suspicious one, since it is likely relying on topic.

---

## Exercise 6: Topic or style?

> Words linked to **Madison**: on, powers, confederation, congress, by, department, governments, states, federal, form, these, convention, articles, both, among
> Words linked to **Hamilton**: upon, there, would, courts, national, kind, i, community, at, between, those, court, if, men, this

These words are a **mix**:
- **Style or function words:** Madison has *on, by, these, both, among*; Hamilton has *upon, there, would, i, at, if, this, those*. The top pair, *on* vs *upon*, is exactly the marker Mosteller and Wallace found.
- **Topic words:** Madison has *powers, confederation, congress, department, convention, articles* (his essays on past confederacies and on Congress); Hamilton has *courts, court, national* (his essays on the judiciary and the national government).

So a classifier can separate the two men just by noticing **what they wrote about**. This is especially likely for embeddings. Their document vectors are IDF-weighted averages, which down-weight the function words, and the vectors themselves were built to encode *meaning*, so they mostly carry topic. Any success they have is probably topical.

**The warning:** a meaning-based method answers "what is this essay about?", not "who wrote it?". Given a Hamilton essay about Congress, it would probably say Madison. The disputed papers are exactly that kind of case: they are on Madison's usual topics, so a topic detector can look right for the wrong reason. Style questions need features chosen to be topic-free.

---

## Part 6: Wrap-up (about one page)

**1. What is a word embedding?** A word embedding gives every word a list of numbers (here 100) so that each word becomes a point in space, like coordinates on a map. The numbers are chosen so that words used in similar contexts end up close together. "Similar company" becomes "nearby" because each method starts by describing a word through the words around it: a row of co-occurrence counts. If two words have nearly the same neighbors (*car* and *automobile* both appear near *racing, driver, manufacturer*), their rows are nearly the same, and the compressed vectors end up pointing the same way.

**2. The cousins.**
- **LSA** builds a TF-IDF table of words by 200-word passages and compresses it with a truncated SVD.
- **word2vec** (skip-gram) never builds the table. It trains vectors by stochastic gradient descent to predict nearby words, which Levy and Goldberg showed implicitly factorizes a shifted PMI matrix.
- **GloVe** builds the word-by-word co-occurrence table and fits vectors by weighted least squares so that dot products match the *log* counts, with a weight that caps very frequent pairs.
- **PPMI+SVD** turns the same co-occurrence table into "more often than chance" scores (PMI), sets negative values to 0, and compresses it with an exact SVD.

**3. Knobs.** A smaller context (word2vec window 2, or LSA 20-word passages) gave neighbors that could replace the word, such as other conflicts or individual rulers' names. A larger context (window 10, 1000-word passages) gave same-topic neighbors (*war → occupation, pact, bombed*; *music → orchestra, instrumental*). For word2vec the larger window scored higher on both tests (0.630 vs 0.497 similarity). For LSA, 200-word passages were the sweet spot. More dimensions (*k* from 10 to 300) made neighbors sharper and raised both scores (similarity 0.406 → 0.651), but with diminishing returns and growing cost.

**4. Report cards.** WordSim-353 checks whether the model's similarity ranking agrees with human ratings of word pairs. It mixes truly similar pairs with pairs that are only related, so topical vectors do well on it. The analogy test checks whether *relationships* are encoded as consistent *directions* (country → capital, present → past), which is a stricter, more geometric property. A method can place related words close together without making those offsets consistent, so it can win one test and lose the other. In our run the ranking happened to be the same on both tests (PPMI > LSA > word2vec > GloVe), but the gaps differed. For example, LSA at k = 10 had a reasonable similarity score (0.406) but almost no analogy skill (0.029). My own analogies showed the same thing: every model knew *beijing → china*, but only two knew *go → went*.

**5. Usefulness.** For classifying forum posts with about 3,400 labeled examples, methods trained on the posts (TF-IDF 0.810, LSA on posts 0.812) beat every Wikipedia embedding (0.691 to 0.757). The labeled data was enough, and the Wikipedia vocabulary didn't match forum language. In search, the Wikipedia vectors helped only slightly, on *physician illness* (LSA and PPMI 10/10 vs TF-IDF 9/10). They hurt on *gun bullet weapon*, where Wikipedia's link between weapons and rockets sent word2vec to sci.space 7 times out of 10. They would help most when labeled data is scarce or queries use very different words from the documents.

**6. Right tool?** Authorship is about *style*: habits with words like *upon* vs *on*, which carry almost no meaning. Embeddings are designed to ignore exactly those words and to capture *topic*. In the Federalist test the Wikipedia embeddings scored 0.64 to 0.69, while 40 function-word counts scored 0.83. Worse, a method can look right for the wrong reason: the disputed essays share Madison's topics, so a topic detector can "correctly" assign them to Madison. A fairer test would:
- **use only topic-free features**, such as function words or punctuation habits, or mask content words;
- **check performance across topics**, by training on essays about some subjects and testing both authors on essays about *other* subjects, so topic can't give the answer away;
- **keep whole essays together** in cross-validation, as the lab did;
- **include control texts**, known Hamilton writing on "Madisonian" topics and vice versa, to confirm the method follows the author and not the subject.
