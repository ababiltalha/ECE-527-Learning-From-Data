# Exercise 05: Step-by-Step Instructions

How to complete `cset_05_exercises.ipynb` by copying cells from `pla_svm_discriminative_models.ipynb`.

The layout follows the earlier assignments:

- one imports cell at the top;
- each solution rebuilds everything it needs, even if an earlier solution already loaded it;
- copy lesson cells and edit a few lines, rather than writing new code from scratch;
- each solution ends with a markdown cell that repeats the question in **bold** and answers it, with numbers in `$...$`.

The "expected output" values were checked by running the code in this repo's `.venv`. The seeds are fixed, so your numbers should match exactly.

## Cell reference

Cell numbers count **code cells only, from the top of `pla_svm_discriminative_models.ipynb`**. Markdown cells are not counted.

| # | First line |
|---|---|
| 1 | `import numpy as np` |
| 3 | `def pla_train(X, y, max_iter=1000):` |
| 4 | `iris = load_iris(as_frame=True)` |
| 5 | `w_pla, b_pla, history_pla, errors_pla = pla_train(X_sep, y_sep)` |
| 6 | `def plot_boundary(ax, X, y, w, b, title):` |
| 8 | `# Keep only the two Iris classes that are NOT linearly separable` |
| 9 | `plt.figure()` / `plt.plot(errors_bad, marker=".")` |
| 10 | `svm_linear = SVC(kernel="linear", C=1e6)` |
| 12 | `fig, axes = plt.subplots(1, 3, figsize=(19, 5.5))` (the C loop) |
| 13 | `X_circ, y_circ = make_circles(...)` |
| 15 | `def plot_decision_regions(ax, X, y, model, title):` |
| 16 | `cancer = load_breast_cancer(as_frame=True)` |
| 17 | `feature_x, feature_y = "mean texture", "mean smoothness"` |

## Setup

Directly under the `## Exercises for PLA and SVM Discriminative Models` title, add a code cell and paste **cell 1** unchanged.

---

## Solution 1

Use the empty cell under Exercise 1, then add cells below it.

1. Paste **cell 3** unchanged.
2. Paste **cell 4**, then:
   - change `[["petal length (cm)", "petal width (cm)"]]` to `[["sepal length (cm)", "sepal width (cm)"]]`;
   - rename `X_sep` to `X_sepal` everywhere in the cell;
   - change the axis labels and title to sepal.
3. Paste **cell 5**, then:
   - change `X_sep` to `X_sepal`;
   - rename the outputs to `w_sepal, b_sepal, history_sepal, errors_sepal`.
4. Paste **cell 9**, then change `errors_bad` to `errors_sepal` and the title to `"PLA errors per pass (sepal features)"`.
5. Paste **cell 6**, then:
   - in the `def`, change the two `ax.set_xlabel` / `ax.set_ylabel` lines to sepal;
   - in the call at the bottom, use `X_sepal, y_sep, w_sepal, b_sepal`.

**Expected output:**

- 721 passes until convergence;
- the errors per pass end with `..., 2, 2, 2, 1, 0`;
- final weights `[-79.8 101.4]`, bias `126.0`;
- the errors curve bounces at low values for hundreds of passes before it hits 0.

**Probable answer:**

> **Is this pair still linearly separable?**
> Yes, it is. PLA does converge to zero errors, but it takes $721$ passes (compared to only a few passes with the petal features). The margin between setosa and versicolor is very thin in sepal space, since a few points sit very close to each other, and the number of PLA updates grows as the margin shrinks. If `max_iter` were capped lower (e.g. $200$), PLA would stop before converging, and the errors curve would look like the non-separable case, even though the data is actually separable.

---

## Solution 2

1. Paste **cell 3**, then make these three edits:
   - change `def pla_train(X, y, max_iter=1000):` to `def pla_train(X, y, max_iter=1000, shuffle=False):`
   - add this as the first line inside `for iteration in range(max_iter):`, right after `n_errors = 0`:
     ```python
             order = np.random.permutation(n_samples) if shuffle else range(n_samples)
     ```
   - change `for i in range(n_samples):` to `for i in order:`
2. Paste **cell 4** unchanged.
3. Paste **cell 6**, and **delete the last 3 lines** (`fig, ax = ...`, `plot_boundary(...)`, `plt.show()`) so only the `def` is left.
4. Add a new cell. It follows the same subplot pattern as cell 7:
   ```python
   seeds = [0, 1, 2, 3]
   fig, axes = plt.subplots(1, 4, figsize=(22, 5))
   for ax, seed in zip(axes, seeds):
       np.random.seed(seed)
       w_shuf, b_shuf, history_shuf, errors_shuf = pla_train(X_sep, y_sep, shuffle=True)
       print(f"seed={seed}: w={w_shuf}, b={b_shuf}, passes={len(errors_shuf)}")
       plot_boundary(ax, X_sep, y_sep, w_shuf, b_shuf, f"PLA shuffled, seed={seed}")
   plt.show()
   ```
5. Paste **cell 10** unchanged. Optionally run it twice to show the output doesn't change.

**Expected output:**

| seed | w | b |
|---|---|---|
| 0 | `[-0.5 -0.5]` | 2 |
| 1 | `[-1.7 -2.2]` | 5 |
| 2 | `[-1.3 -2.4]` | 6 |
| 3 | `[-1.6 -2.9]` | 6 |

The SVM always gives `[-1.294 -0.824]`, `3.788`.

**Probable answer:**

> **Do you get the same final decision boundary every time?**
> No. Every seed gives a different `w` and `b` (e.g. seed $0$: $w=[-0.5, -0.5], b=2$; seed $1$: $w=[-1.7, -2.2], b=5$), although all of them separate the two classes perfectly. PLA stops at the first separating line it finds, and which line that is depends on the order it visits the points.
>
> **Compare this to the SVM solution.**
> The SVM gives the same boundary every time ($w=[-1.294, -0.824], b=3.788$), because it solves a convex optimization problem with a unique max-margin solution. It does not depend on the order of the data.

---

## Solution 3

1. Paste **cell 13** unchanged.
2. Paste **cell 15**. Keep the `def`, but replace everything below it (the `fig, axes = ...` part) with:
   ```python
   gammas = [0.01, 1, 100]
   fig, axes = plt.subplots(1, 3, figsize=(20, 5.5))
   for ax, g in zip(axes, gammas):
       svm_rbf_g = SVC(kernel="rbf", gamma=g).fit(X_circ, y_circ_pm)
       acc_g = accuracy_score(y_circ_pm, svm_rbf_g.predict(X_circ))
       plot_decision_regions(ax, X_circ, y_circ_pm, svm_rbf_g,
                             f"gamma={g} (acc={acc_g:.2f}, SVs={len(svm_rbf_g.support_)})")
   plt.show()
   ```

**Expected output:**

| gamma | Accuracy | Support vectors |
|---|---|---|
| 0.01 | 0.71 | 300 |
| 1 | 1.00 | 45 |
| 100 | 1.00 | 223 |

**Probable answer:**

> **What happens to the boundary's shape as `gamma` grows very large?**
> With `gamma`$=0.01$, the boundary is too smooth, almost linear, and cannot wrap around the inner circle (accuracy $0.71$, underfitting). With `gamma`$=1$ the boundary is a clean circle. With `gamma`$=100$, the boundary breaks into small islands around individual training points. Each point's influence becomes very local, so the model memorizes the training data, including the noise. Training accuracy is still $1.00$, but $223$ of the $300$ points become support vectors. That is overfitting: this boundary would generalize poorly to new points.

---

## Solution 4

1. Paste **cell 16** unchanged.
2. Paste **cell 17** unchanged. This gives the 2-feature baseline to compare against.
3. Paste **cell 17** again, and replace its first two lines with:
   ```python
   X_bc = cancer_df[cancer.feature_names].values
   ```
   Keep everything else the same.

**Expected output:**

| Features | Linear | RBF |
|---|---|---|
| 2 | 0.766 | 0.801 |
| All 30 | 0.982 | 0.977 |

**Probable answer:**

> **Does adding more features close the gap between the linear and RBF kernels, widen it, or leave it about the same?**
> It closes the gap, and the linear kernel even does slightly better. With $2$ features RBF was ahead ($0.801$ vs. $0.766$); with all $30$ features, linear gets $0.982$ and RBF gets $0.977$.
>
> **Why might that be?**
> Two features overlap a lot, so a curved boundary helps. With $30$ features, the classes are almost linearly separable in the higher-dimensional space, so the extra flexibility of RBF isn't needed. It just adds variance, plus a `gamma` value that would need tuning.

---

## Solution 5

1. Paste **cell 3** unchanged. Cell 8 below calls it.
2. Paste **cell 3** again and turn it into the pocket version:
   - rename it to `def pla_pocket(X, y, max_iter=200):`
   - under `history = ...`, add `best_w, best_b, best_errors = w.copy(), b, np.inf`
   - right after `errors_per_pass.append(n_errors)`, add:
     ```python
             predictions = np.sign(X @ w + b)
             predictions[predictions == 0] = -1
             total_errors = np.sum(predictions != y)
             if total_errors < best_errors:
                 best_w, best_b, best_errors = w.copy(), b, total_errors
     ```
   - change the return line to `return best_w, best_b, best_errors, errors_per_pass`
3. Paste **cell 4** unchanged. It defines `iris_df`.
4. Paste **cell 8** unchanged.
5. Add a new cell:
   ```python
   w_pocket, b_pocket, best_errors, errors_pocket = pla_pocket(X_nonsep, y_nonsep, max_iter=200)
   pocket_acc = 1 - best_errors / len(y_nonsep)
   print(f"Pocket PLA train accuracy: {pocket_acc:.3f}")

   svm_c1 = SVC(kernel="linear", C=1)
   svm_c1.fit(X_nonsep, y_nonsep)
   svm_acc = accuracy_score(y_nonsep, svm_c1.predict(X_nonsep))
   print(f"Soft-margin SVM (C=1) train accuracy: {svm_acc:.3f}")
   ```

**Expected output:** pocket gets `0.650` and the SVM gets `0.950`.

The 0.650 isn't a bug in the code. The lesson's "2–3 errors per pass" counts mistakes made *during* a pass, but the weights left at the end of a pass misclassify far more points. If you move the pocket check inside the `if prediction != y[i]:` block (so it checks after every update), you get 0.920, which is still below the SVM.

**Probable answer:**

> **Compare its training accuracy to a soft-margin linear SVM.**
> The pocket algorithm gets $0.65$ training accuracy, and the soft-margin SVM (`C`$=1$) gets $0.95$. The pocket's best weights at the end of a pass are much worse than the "2–3 errors per pass" suggests, because the final updates of each pass push the line too far. Even when checking after every update, the pocket only reaches $0.92$.
>
> **Which approach seems more principled to you, and why?**
> The soft-margin SVM is more principled. It minimizes a well-defined convex objective (a wide margin plus a penalty on margin violations), so it always has a unique solution, and `C` controls the trade-off directly. The pocket algorithm is a heuristic patch on PLA: its result depends on the update order, the number of passes, and when the weights are checked, and nothing guarantees it finds the best line.
