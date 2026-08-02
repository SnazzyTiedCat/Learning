# USAAIO is soon

## Pretty much just some notes
**5:41 PM / 31:30:00**

↓
1. Get the "engine" and its info-source (seed)
* Run loop to complete entire name
2. `ix = 0` for start token
3. Get current index value (letters)
4. Reset to `1` to continue to next letter *since 0 means end or exit*
5. If `0` or end token, *stop*
	- Otherwise, convert the index value to its correlating letter through `itos` (integer to string)

* `torch.multinomial`: Sample from distribution or index
* itos: integer to string
	↳ Opposite of `stoi`: string to integer
	↳ After getting index placement → *"Whats the 'value'?"*

Same name due to generator seed. 
↳ Do a loop over the _single name fetcher_

*Apple Notes doesn't let me export as a PDF smoothly or even copy these images*
![[BigramIssues.png]]

This screenshot of my spectacular handwriting highlights Karpathy's code and whenever he was pointing out how the output of the names are bad names. Statistically correct (probabilities on the next character after the previous) but don't make good names.

![[Efficiency.png]]

This screenshot is the the same as the other but without me drawing all over it.
Also some additional notes but with a small dive into columns and `P.sum(...)` such as what `P` means, what `P.sum` is, and my confusion on dimensions.

## Keepdim
**`P.sum(0, keepdim=True)**
- keepdim: Keeps the dimension in the output: `[1, 27` compared to the output of 26 values. Tensors? Values? Weights? Pretty sure it's weights. unsure
↳ This gives the scalar or singular value. 1st dimension (`P.sum(1, keepdim=True`) becomes column. Little fuzzy about whether it's a column or a row.

* Keepdim is necessary for the equation: `P = P / P.sum(1)` because... i got no clue
* BECAUSE the rows are being replicated vertically because the dimension is dropped, so the column turns into a row and is replicated as such vertically across the graph. Bottom up from Karpathy's hand show.

**Small notes**
- Broadcasting Semantics is the term
- In-place operations: doesn't create new memory; *QUICKER*

## Evaluating
**6:37 PM -- WOW bigram model**

![[LogEval.png]]

**Another magnificent work-of-art that is my handwriting:**
1. Print bigrams (of 3 names with probability of bigram or letter combination)
2. Truncate the probability

**Maximum Likelihood Estimate**
*LogProb*
`logprob = torch.log(prob`
`log-likelihood = += logprob`
↳ Results in log likelihood are negative (`-38`) and since in `loss`, lesser is better, show *invert log likelihood*. **Closer to 0 the better now. Just like loss**
- People average the log likelihood to get something that is typically the loss function
↳ `2.42...`
	↳ Higher -- Worse model. Lower is better (restated)

Issues with predicting "Impossible" names
↳ Infinite Loss

**Fix?**
Add fake integers to the bigrams (or the character combos in the fancy graph).
Also known as *rounding* or *model smoothing*
Now no bigram will result in what should be the los or log-likelihood to be *Inf.*

## 90 Minutes over -- 7:11 PM
**1:03:01 of Ep. 1 Makemore**
found out I do better around one hour instead of 90 minutes. After an hour, I'm suddenly hungry..

**HIGHLIGHTS**
*Have trained a "respectable" bigram character-level language model. Yes I stole that line.*
