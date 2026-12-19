---
layout: single
title: "Circulant Weighing Matrices"
mathjax: true
permalink: /circulant-weighing-matrices/
---


A *weighing matrix* $W = W(n,k)$ with weight $k$ is a square
matrix of order $n$ and entries $w_{i,j}$ in {$-1,0, +1$} such that
$WW^T=kI_n$. For
example, when $k=n$ this is a Hadamard matrix.

A circulant weighing matrix $CW(n,k)$ is a special type of
weighing matrix in which every row except for the first is a right
cyclic shift of the previous row.  Equivalently, the first row viewed
as a sequence has constant autocorrelation $0$.

Let $P$ be the set of locations with a $+1$ in the first
row, and $N$ be the locations with a $-1$.  Then
$|P|+|N|=k$.  It is known that

- $k = s^2$ for some integer $s$,
- $ \|P\| = (s^2+s)/2$,
- $\|N\| = (s^2-s)/2$.

A circulant weighing matrix $W$ is *proper* if the nonzeros in $P$ and $N$
are not all in a coset of a proper subgroup of ${\mathbb
Z}/n{\mathbb Z}$.  The existence of proper matrices is the 
focus of this database.  See
[my paper with Arasu and Zhang](https://link.springer.com/article/10.1007/s12095-021-00492-0)
for some of the methods used to determine existence of these matrices.

As with difference sets, there are numerous results about the
existence of circulant weighing matrices.  Strassler in 1997 gave a
table of results for $n&le;200$ and $s&le; 10$.  This
database attempts to bring together all known results about cases in
Strassler's table, and extend the table further.

The following tables update the lists of known **proper** $CW(n,k)$ from
[my paper with Arasu and Zhang](https://link.springer.com/article/10.1007/s12095-021-00492-0)
and [my more recent paper](https://doi.org/10.1007/s10801-026-01515-w),
using the corrected tables in my current manuscript on circulant weighing matrices
and signed difference sets. The earlier tables extended some product constructions
without the required coprimality conditions. These revised lists exclude the previously claimed
$CW(182,144)$ (still open) and $CW(434,256)$ (shown not to exist in the manuscript).

There are a few new existence results in the table.  A paper of mine to appear gives a proper $CW(146,64)$ construction, and [Théo Nicolas Sitjar](https://doi.org/10.5281/zenodo.24429170) recently gave
$CW(342,49)$, $CW(242,81)$, and $CW(729,81)$, also answering a question in the Arasu, Gordon and Zhang paper, showing that $CW(q^d-1,q^{d-1})$ exist for every prime power $q$ and odd $d \geq 3$.
[Luis Barbier](https://github.com/luixbarbier-ship-it/frontier-circulant-matrices) showed that no $CW(182,144)$ exists.

In the first table, $cm$ denotes the orders $n=cm$ with $n<1000$, $k \leq 19^2$, and $n\geq k$;
for entries marked $^{\ast}$, the additional restrictions on $m$ appear in the
second table. These expressions summarize known orders in this finite range;
they do not necessarily assert that one product construction works for every $m$.

### Known proper circulant weighing matrices

| $k$ | Known orders $n$ for proper $CW(n,k)$ |
|:---:|:---|
| $2^2$ | $2m, 7$ |
| $3^2$ | $13, 24, 26$ |
| $4^2$ | $14m, 21, 31, 62, 63$ |
| $5^2$ | $31, 33, 62, 71, 124, 142$ |
| $6^2$ | $26m, 48m, 91, 168, 182$ |
| $7^2$ | $57, 87, 114, 171, 342$ |
| $8^2$ | $42m, 62m, 73, 127, 146, 217, 254, 434, 511$ |
| $9^2$ | $91, 121, 182, 242, 312, 729$ |
| $10^2$ | $62m, 66m, 142m, 217, 231, 434, 497, 868, 994$ |
| $11^2$ | $133, 665$ |
| $12^2$ | $182m^{\ast}, 273, 336m^{\ast}, 403, 546, 744, 806, 819$ |
| $13^2$ | $183, 549$ |
| $14^2$ | $114m, 174m, 399, 609, 798$ |
| $15^2$ | $403, 429, 744, 806, 858, 923$ |
| $16^2$ | $146m, 254m, 273, 341, 434m^{\ast}, 511, 651, 682, 819, 868, 889$ |
| $17^2$ | $307$ |
| $18^2$ | $182m, 242m, 624m^{\ast}, 847$ |
| $19^2$ | $381$ |

### Infinite families and construction sources

The following table records the families and sources stated in the new paper.
Restrictions in the last column apply in addition to $m \geq 1$ and $n\geq k$.

| $k$ | Orders $n$ | Source | Conditions on $m$ |
|:---:|:---:|:---|:---|
| $2^2$ | $2m$ | Eades and Hain (1976) |  |
| $4^2$ | $14m$ | $CW(7,4)$ |  |
| $6^2$ | $26m$ | $CW(13,9)$ |  |
| $6^2$ | $48m$ | Schmidt and Smith (2013) |  |
| $8^2$ | $42m$ | $CW(21,16)$ |  |
| $8^2$ | $62m$ | $CW(31,16)$ |  |
| $10^2$ | $62m$ | $CW(31,25)$ |  |
| $10^2$ | $66m$ | $CW(33,25)$ |  |
| $10^2$ | $142m$ | $CW(71,25)$ |  |
| $12^2$ | $182m$ | $CW(91,36)$ | no $m=1$ (Luis Barbier) |
| $12^2$ | $336m$ | $CW(7,4) \times CW(48m,36)$ | $\gcd(m,7)=1$ |
| $14^2$ | $114m$ | $CW(57,49)$ |  |
| $14^2$ | $174m$ | $CW(87,49)$ |  |
| $16^2$ | $146m$ | $CW(73,64)$ |  |
| $16^2$ | $254m$ | $CW(127,64)$ |  |
| $16^2$ | $434m$ | $CW(217,64)$ | $m=1$ open |
| $18^2$ | $182m$ | $CW(91,81)$ |  |
| $18^2$ | $242m$ | $CW(121,81)$ |  |
| $18^2$ | $624m$ | $CW(13,9) \times CW(48m,36)$ | $\gcd(m,13)=1$ |

For larger $k$ almost all the entries come from the product or RDS constructions, so presumably many others remain to be found.

<a href="https://doi.org/10.5281/zenodo.10775927"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.15442180.svg" alt="DOI"></a>

