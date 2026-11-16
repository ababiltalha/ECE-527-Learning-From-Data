# Lab 10: Word Embeddings — Draft Answers

*Setup used: text8 Wikipedia sample, first 3,000,000 tokens (2,717,408 kept after restricting to the 10,000 most frequent words), 100-dimensional vectors for all four methods.*

---

## Exercise 1: Try your own words

Words used: `river, doctor, music, war, school`

| | LSA | word2vec | GloVe | PPMI+SVD |
|---|---|---|---|---|
| **river** | rivers, hills, lake, valley, tributaries, flows | rivers, lake, basin, danube, spree, adriatic | danube, mississippi, valley, nile, potomac, lake | lake, rivers, valley, west, tributaries, lakes |
| **doctor** | doctors, dr, appeared, friend, friends, illness | monica, murderer, companion, blessed, kirk, booth | teacher, hat, student, priest, who, wise | doctors, medical, physician, hospital, patient, physicians |
| **music** | musical, musicians, dance, rock, solo, eno | folk, pop, dance, musical, hop, rock | pop, rock, blues, scene, folk, band | musical, folk, musicians, jazz, pop, blues |

**doctor.** PPMI+SVD made the most sense: *doctors, medical, physician, hospital, patient, physicians*. word2vec looked strangest: *monica, murderer, companion, blessed, kirk, booth*. These look like neighbors from TV and fiction (*Doctor Who* companions, *Star Trek*'s Kirk). In Wikipedia, "doctor" often shows up as a character title rather than a profession, and word2vec's small window picks up those exact-phrase contexts. GloVe's *who, hat, wise* points the same way. PPMI mixes both kinds of neighbor: *physician* means the same thing as doctor, while *hospital* and *patient* are only about the same topic.

**river.** Every method did reasonably well, but in different ways. GloVe gave mostly *other rivers* (*danube, mississippi, nile, potomac*), which are interchangeable items of the same kind. LSA gave mostly *topic* words (*hills, valley, tributaries, flows*), the things you find in the same passage as a river. word2vec and PPMI were in between.

**Same thing vs. same topic.** The methods differ. LSA, which uses whole 200-word passages, leans toward same-topic words (*music → musicians, dance, solo*). word2vec and GloVe lean toward interchangeable words of the same type (*music → folk, pop, rock, blues*: genres you could swap into the sentence). PPMI is mixed. None of the methods gives true synonyms consistently. Most neighbors are related rather than synonymous.

---

## Exercise 2(a): Read the table

| Method | Similarity (WordSim-353) | Analogy accuracy | Build time (s) |
|---|---|---|---|
| LSA (k=100) | 0.601 | 0.261 | 1.3 |
| word2vec (window=5, skip-gram) | 0.574 | 0.215 | 3.6 |
| GloVe | 0.455 | 0.158 | 128.2 |
| PPMI+SVD (k=100) | **0.688** | **0.302** | 9.1 |

1. **PPMI+SVD** had the highest score on both tests: 0.688 similarity and 30.2% of analogies correct.
2. **LSA** was the fastest to build (about 1.3 s). **GloVe** was by far the slowest (about 128 s, roughly 100× slower than LSA).
3. Yes, in this run. The ranking is identical on both tests: PPMI > LSA > word2vec > GloVe. That won't always hold, because the two tests measure different things (see Wrap-up Q4).
4. The spread is larger than I'd expect for "cousins": GloVe scored 0.455 and PPMI 0.688. The likely reason is the small corpus (about 2.7 M words). GloVe and word2vec are trained iteratively, so with little data and few passes (25 for GloVe, 5 for word2vec) they are probably undertrained. LSA and PPMI+SVD compute an exact SVD of a count table and don't depend on how long training runs. This matches Levy and Goldberg's finding that count-based PPMI methods are competitive with or better than word2vec on smaller corpora. Also, GloVe's slowest build time didn't buy better quality here.

---

## Exercise 2(b): Analogies by hand

| Question | LSA | word2vec | GloVe | PPMI+SVD |
|---|---|---|---|---|
| man : king :: woman : ? | burgundy, daughter, heir | castile, marriage, lucius | brother, daughter, son | daughter, castile, princess |
| paris : france :: london : ? | macmillan, kent, elizabeth | holland, england, wales | kingdom, england, wales | **england**, kingdom, scotland |
| good : better :: bad : ? | despite, **worse**, slow | **worse**, mad, liked | harder, expensive, suited | innovative, keyboard, poor |
| walk : walking :: jump : ? | styles, piece, pieces | friction, static, beam | splitting, vowel, egg | rotating, moves, whenever |
| france : french :: germany : ? | **german**, karl, prussian | **german**, austrian, polish | **german**, polish, dutch | **german**, austrian, swiss |

> **TODO (mine):** the assignment asks for at least three analogies of my own, including one about countries or capitals and one about verb forms. I need to add them and re-run. Possible ones: `("tokyo","japan","berlin")`, `("go","went","see")`, `("big","bigger","small")`, `("brother","sister","father")`.

- **Worked on all models:** country → adjective (*france : french :: germany : german*). All four methods had *german* as their first answer, and the other answers (*austrian, polish, prussian, swiss*) are all nationalities too.
- **Mostly worked:** capital → country. *England* is the top answer for PPMI and is in the top 3 for word2vec and GloVe. LSA failed (*macmillan, kent, elizabeth*); with 200-word passages it treats "London" as a topic (British publishing and royalty) rather than as a capital.
- **Partly worked:** *good : better :: bad : worse*. word2vec got it first and LSA second. GloVe's *harder* is wrong but sensible because it is also a comparative.
- **Failed everywhere:** *man : king :: woman : queen* (no model said *queen*) and *walk : walking :: jump : jumping*.
- **Wrong but sensible answers:** *daughter, princess, heir* for the king analogy; they are female and royal, just not "queen". *holland* and *kingdom* for the capital question: *holland* is a country, and *kingdom* is probably from "United Kingdom". Also *harder* for bad → ?.

**Why some kinds are easier:** Country, capital and nationality facts appear constantly in Wikipedia, in very regular sentences ("X is the capital of Y", "the German army"), so the "country → adjective" direction is consistent across many pairs. Verb forms are rare in encyclopedic text, and with only 10,000 words kept, forms like *jumping* may be missing or very rare. The king/queen analogy fails because history articles about kings are dominated by specific dynasties (*castile, burgundy, macedon*), so the king vector has more "European history" in it than "male ruler".

---

## Exercise 3: Turning the knobs

### Knob 1: word2vec window

**Prediction:** a small window (2) gives more *interchangeable* neighbors, and a large window (10) gives more *topical* neighbors.

| | window = 2 | window = 10 |
|---|---|---|
| king | iv, grandson, prince, alexius, viii, andronicus | macedon, vii, aragon, regent, castile, viii |
| war | wars, wwii, battles, veterans, rebellion, uprising | outbreak, wwii, allied, uprising, bombed, liberated |
| music | pop, dance, folk, rap, jazz, hop | folk, jazz, pop, dance, orchestra, instrumental |
| computer | software, digital, desktop, programmer, computers, portable | computers, computing, pc, laptop, graphical, interface |

| | similarity | analogy |
|---|---|---|
| window = 2 | 0.499 | 0.172 |
| window = 10 | **0.650** | **0.247** |

My prediction was mostly right. With window = 2, *war* gets other kinds of conflict (*battles, rebellion, uprising*) that could replace it in a sentence, and *music* gets a clean list of genres. With window = 10, *war* gets events around a war (*outbreak, allied, bombed, liberated*), *music* picks up *orchestra, instrumental*, and *king* gets kingdoms (*macedon, aragon, castile*) instead of royal relatives. *Computer* went the other way: the large window gave closer substitutes (*computers, pc, laptop*).

The **large window won both tests** (0.650 vs 0.499 similarity, 0.247 vs 0.172 analogy). It even beat the default window = 5 (0.574 / 0.215). WordSim-353 mixes "similar" and "related" pairs, so topical neighbors score well. A large window also sees more context per word, which helps on a small corpus.

### Knob 2: LSA dimensions *k*

| k | similarity | analogy | build time (s) |
|---|---|---|---|
| 10 | 0.406 | 0.029 | 0.26 |
| 100 | 0.601 | 0.261 | 1.31 |
| 300 | **0.651** | **0.280** | 3.99 |

Both scores go up as *k* grows, but with diminishing returns. Going from 10 to 100 added 0.195 similarity and 23 analogy points. Going from 100 to 300 added only 0.05 and 2 points, for three times the build time. More wasn't worse in the range I tried, but the gains are flattening; at some larger *k* the extra dimensions would mostly capture noise in this particular text.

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
| average of word2vec (Wikipedia) | 0.734 |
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

Number of the top 10 results from the right newsgroup:

| Query | TF-IDF | LSA (posts) | LSA (wiki) | word2vec | GloVe | PPMI |
|---|---|---|---|---|---|---|
| rocket orbit launch payload (sci.space) | 10 | 10 | 10 | 10 | 6 | 10 |
| astronaut spacecraft (sci.space) | 10 | 10 | 10 | 10 | 2 | 10 |
| physician illness (sci.med) | 9 | 10 | 10 | 6 | 2 | 10 |
| pictures pixels (comp.graphics) | 6 | 5 | 5 | 6 | 6 | 5 |

**Worked well:** both space queries, which were perfect for every method except GloVe, and *physician illness* for LSA and PPMI.
**Worked poorly:** *pictures pixels* (5 or 6 out of 10 for every method, with sci.med and sci.space results mixed in, probably from medical imaging and space images) and anything with GloVe. word2vec returned 4 alt.atheism posts for *physician illness*, probably because illness and suffering are discussed in religious threads.

**Did embeddings beat TF-IDF on a query with different words?** Only slightly. On *physician illness*, LSA (both versions) and PPMI got 10/10 against TF-IDF's 9/10. The starter query *astronaut spacecraft* didn't really test this: TF-IDF also got 10/10, so those words do appear in the posts.
> **TODO (mine):** try a query whose words probably aren't in the posts at all, e.g. `"cosmonaut"`, `"goaltender rink"` or `"surgeon"`, to see a real difference.

**What this says about embeddings:** they help with **vocabulary mismatch**, where the query and the document say the same thing in different words. When the query's exact words are present, TF-IDF is already very good and embeddings add little. Bad embeddings (GloVe here) actively hurt, because averaging their noisy vectors pulls in unrelated posts.

---

## Exercise 5: The Federalist showdown

| Representation | balanced accuracy | disputed papers assigned to Madison (of 12) |
|---|---|---|
| Counts of 40 function words | **0.832** | **12** |
| LSA on the papers (keeping common words) | **0.832** | **12** |
| LSA on the papers (common words removed) | 0.791 | 12 |
| average of word2vec (Wikipedia) | 0.690 | 7 |
| average of PPMI+SVD (Wikipedia) | 0.685 | 8 |
| average of LSA (Wikipedia) | 0.660 | 11 |
| TF-IDF (no embeddings) | 0.658 | 7 |
| average of GloVe (Wikipedia) | 0.637 | 8 |

1. **Counting 40 function words** tied for best (0.832) with LSA trained on the papers with common words kept. The Wikipedia embeddings came in at 0.637 to 0.690, 14 to 20 points below the 1963 method, closer to a coin flip than to the winners. A 40-number feature built from 1960s statistics beat 100-dimensional neural embeddings.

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

**1. What is a word embedding?** A word embedding gives every word a list of numbers (here 100) so that each word becomes a point in space, like coordinates on a map. The numbers are chosen so that words used in similar contexts end up close together. "Similar company" becomes "nearby" because each method starts by describing a word through the words around it: a row of co-occurrence counts. If two words have nearly the same neighbors (*doctor* and *physician* both appear near *patient, hospital, medical*), their rows are nearly the same, and the compressed vectors end up pointing the same way.

**2. The cousins.**
- **LSA** builds a TF-IDF table of words by 200-word passages and compresses it with a truncated SVD.
- **word2vec** (skip-gram) never builds the table. It trains vectors by stochastic gradient descent to predict nearby words, which Levy and Goldberg showed implicitly factorizes a shifted PMI matrix.
- **GloVe** builds the word-by-word co-occurrence table and fits vectors by weighted least squares so that dot products match the *log* counts, with a weight that caps very frequent pairs.
- **PPMI+SVD** turns the same co-occurrence table into "more often than chance" scores (PMI), sets negative values to 0, and compresses it with an exact SVD.

**3. Knobs.** A smaller context (word2vec window 2, or LSA 20-word passages) gave neighbors that could replace the word, such as other music genres or other names of kings. A larger context (window 10, 1000-word passages) gave same-topic neighbors (*war → outbreak, bombed, liberated*). For word2vec the larger window scored higher on both tests (0.650 vs 0.499 similarity). For LSA, 200-word passages were the sweet spot. More dimensions (*k* from 10 to 300) made neighbors sharper and raised both scores (similarity 0.406 → 0.651), but with diminishing returns and growing cost.

**4. Report cards.** WordSim-353 checks whether the model's similarity ranking agrees with human ratings of word pairs. It mixes truly similar pairs with pairs that are only related, so topical vectors do well on it. The analogy test checks whether *relationships* are encoded as consistent *directions* (country → capital, singular → plural), which is a stricter, more geometric property. A method can place related words close together without making those offsets consistent, so it can win one test and lose the other. In our run the ranking happened to be the same on both tests (PPMI > LSA > word2vec > GloVe), but the gaps differed. For example, LSA at k = 10 had a reasonable similarity score (0.406) but almost no analogy skill (0.029).

**5. Usefulness.** For classifying forum posts with about 3,400 labeled examples, methods trained on the posts (TF-IDF 0.810, LSA on posts 0.812) beat every Wikipedia embedding (0.691 to 0.757). The labeled data was enough, and the Wikipedia vocabulary didn't match forum language. Wikipedia vectors helped in search when the query used words that differ from the posts' words (*physician illness*: LSA and PPMI got 10/10, TF-IDF 9/10). They would help most when labeled data is scarce.

**6. Right tool?** Authorship is about *style*: habits with words like *upon* vs *on*, which carry almost no meaning. Embeddings are designed to ignore exactly those words and to capture *topic*. In the Federalist test the Wikipedia embeddings scored 0.64 to 0.69, while 40 function-word counts scored 0.83. Worse, a method can look right for the wrong reason: the disputed essays share Madison's topics, so a topic detector can "correctly" assign them to Madison. A fairer test would:
- **use only topic-free features**, such as function words or punctuation habits, or mask content words;
- **check performance across topics**, by training on essays about some subjects and testing both authors on essays about *other* subjects, so topic can't give the answer away;
- **keep whole essays together** in cross-validation, as the lab did;
- **include control texts**, known Hamilton writing on "Madisonian" topics and vice versa, to confirm the method follows the author and not the subject.
