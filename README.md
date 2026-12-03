# A uniform bound on repeated progression counts for odd lengths

[Original question / 原题](https://doi.org/10.37236/3007)

For x∈{1,…,n}, write c(k,n;x) for the number of strictly increasing arithmetic progressions of k terms in that interval containing x. Conjecture 2 of Ahmed, Dybizbański and Snevily predicts that for fixed odd k a level set of c has at most k² elements, uniformly in n. For every odd k≥3 we prove the stronger upper bound (k²−1)/2. If the literal wording “odd positive” includes k=1, that case is false: each x belongs to its unique singleton and one level has size n. [Original paper, p. 8](https://doi.org/10.37236/3007)

Write k=2s+1, N=n−1 and u=x−1. For each j=0,…,2s the largest possible positive common difference of a progression with j terms before x is the integer part of

    h_j(u) = min(u/j, (N−u)/(2s−j)),

with the quotient having zero denominator omitted. Hence c=∑⌊h_j(u)⌋, including zero when that position is impossible. This count by the position of x is already used in the source paper.

Consider only 0≤u≤N/2, and pair j with 2s−j for 0≤j<s. For j>0, h_(2s−j)=u/(2s−j) throughout this half. Until u=jN/(2s), h_j=u/j; afterwards h_j=(N−u)/(2s−j). Thus the sum h_j+h_(2s−j) increases and then is constant. For j=0 the sum is N/(2s) everywhere. In particular all s paired real sums are nondecreasing. The unpaired h_s is u/s.

For any real a,b, the integer ⌊a⌋+⌊b⌋ is either ⌊a+b⌋ or ⌊a+b⌋−1. Between any two positions u<v in the half interval each paired integer contribution can therefore decrease by at most one. If c(k,n;u+1)=c(k,n;v+1), the increase in the middle contribution obeys

    ⌊v/s⌋ − ⌊u/s⌋ ≤ s.

Taking the first and last occurrence of a count shows that all its occurrences in the half interval lie in at most s+1 consecutive bins of the form {ts,…,ts+s−1}. There are at most s(s+1) such positions. Reflecting the interval proves the total upper bound 2s(s+1)=(k²−1)/2, including the possible common center. For n<k all counts vanish but the same argument still applies. For n=k all k positions have the same count, giving the elementary lower bound k on the best universal constant.

The bound is attained when k=3: for n=5 the counts at the five positions are 2,2,4,2,2. The bound proves the nondegenerate odd-length conjecture without estimating the largest count itself. AI-assisted proof for independent review.
