# Lab 10: How Computers Learn What Words Mean — Answers

**Name:** Kazi Ababil Azam
**Course:** ECE 527 Learning From Data

---

## Exercise 1: Try your own words

**My words:** `art, hill, car, country, sky`

*(Table of nearest neighbors — paste from `ex-1.csv`)*



**Q:** Pick two of your words. For each, which method's neighbors made the most sense to you, and which looked strangest?

**Word 1:** ____________

**Answer:**



**Word 2:** ____________

**Answer:**



**Q:** Do the neighbors mean "the same thing" (like *car / automobile*), or are they just "about the same topic" (like *doctor / hospital*)? Do the methods differ on this?

**Answer:**



---

## Exercise 2(a): Read the table

*(Score table / bar chart from Part 2)*



**1. Which method got the highest similarity score? The highest analogy score?**

**Answer:**



**2. Which was fastest to build and which was slowest (see `build_seconds`)?**

**Answer:**



**3. Does the method that is best at one test also win the other?**

**Answer:**



**4. Remember the methods are cousins. Does it surprise you how different (or similar) the scores are?**

**Answer:**



---

## Exercise 2(b): Analogies by hand

**My analogies:** *(at least three of my own, including one about countries/capitals and one about verb forms)*

*(Table of analogy results — paste from `ex-2b.csv`)*



**Q:** Which analogies worked on most models, and which failed?

**Answer:**



**Q:** Can you guess why some kinds (capitals? verb tenses? opposites?) are easier than others?

**Answer:**



**Q:** Did any model get an answer that is wrong but "sensible"?

**Answer:**



---

## Exercise 3: Turning the knobs

### Knob 1: word2vec window

**My prediction (written before running):** Which window gives more *interchangeable* neighbors, and which more *topical* neighbors?

**Prediction:**



*(Neighbor table and scores for small vs. large window)*



**Q:** Was your prediction right? Describe how the neighbor lists differ between the small and large window. Which window did better on the similarity test, and which on analogies?

**Answer:**



### Knob 2: LSA dimensions *k*

*(Neighbor table and scores for each k)*



**Q:** What happens to the scores as k grows? Is more always better? How do the neighbor lists change between the smallest and largest k?

**Answer:**



### Knob 3: LSA passage length

*(Neighbor table and scores for each passage length)*



**Q:** How is changing the passage length similar to changing word2vec's window? What did you see?

**Answer:**



---

## Exercise 4(a): Sorting forum posts

*(Accuracy table from `ng_classify`)*



**Q:** Which representation sorted posts best?

**Answer:**



**Q:** Is the winner the same as the winner in Part 2?

**Answer:**



**Q:** Why might vectors learned from Wikipedia lose to methods that learned from the forum posts themselves?

**Answer:**



**Q:** In what situation (think about how many labeled posts you have) might Wikipedia-trained vectors be the better choice?

**Answer:**



---

## Exercise 4(b): Searching posts

**My queries:**

*(Search results)*



**Q:** Which queries worked well, and which didn't?

**Answer:**



**Q:** Did the word-vector methods ever beat plain TF-IDF on a query using different words from the posts?

**Answer:**



**Q:** What does that say about what embeddings are good for?

**Answer:**



---

## Exercise 5: The Federalist showdown

*(Accuracy table and number of disputed papers assigned to Madison)*



**1. Which representation did best at telling Hamilton from Madison? Where do the Wikipedia vectors land compared with simply counting 40 function words?**

**Answer:**



**2. What happened to LSA's accuracy when common words were removed? Why would removing words like "the", "of" and "upon" matter for this task but not for finding synonyms?**

**Answer:**



**3. How many of the 12 disputed papers did each method assign to Madison? The historians' answer is 12. Should you trust a method that gets the right answer? What if it gets it by noticing the essay's topic instead of the author's style?**

**Answer:**



---

## Exercise 6: Topic or style?

*(Words linked to Madison / Hamilton)*



**Q:** Are these words about **topics** or about **style** (like *upon*, *whilst*)?

**Answer:**



**Q:** What does that suggest about why some methods (especially embeddings) might separate the two authors?

**Answer:**



**Q:** Why is this a warning about using a meaning-based method for a style question?

**Answer:**



---

## Part 6: Wrap-up (about one page)

**1. In your own words, what is a word embedding, and why does "similar company" translate to "nearby on the map"?**



**2. The cousins.** All four methods begin with "which words appear near which." What is different about *how* each one compresses that information? (One sentence each is enough.)

- **LSA:**
- **word2vec:**
- **GloVe:**
- **PPMI+SVD:**

**3. Knobs.** What did changing the window (or passage length) do to the kind of neighbors you got (interchangeable vs same-topic)? What did the number of dimensions do?



**4. Report cards.** What do the similarity and analogy tests measure? Why can a method that wins one test lose another?



**5. Usefulness.** In the forum-post experiment, when did Wikipedia-trained vectors help and when did a method trained on the posts themselves win?



**6. Right tool?** Explain, using the Federalist Papers, why a representation designed for *meaning* might do poorly (or look good for the wrong reason) on a *style* question. How would you design a fair test to avoid being fooled?



