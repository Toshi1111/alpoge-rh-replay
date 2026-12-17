# Local divisibility of a product of Gram determinant ratios

How much divisibility can a single twist contribute at a prime $p$?
The square in the Hecke product and the dimension in the comparison
identity multiply the gain. Two denominators can absorb it. This note
tracks both and gives a conditional test at one place.

## Where the exponent comes from

Fix data $D$, an $m$-fold twist $\tau$, and a lift index $1\le j\le m$.
Write $t_j$ for `τ.powTwist j`, $Q$ for the common modulus norm of these
twists, and $d$ for the dimension of the target forms. The good forms
at each lift have dimension $d$.

Let $Z_j(\tau)$ be [the squared norm determinant of the lift](../src/New/Determinant/Chain/NormOfChain.lean)
(`liftDeterminant`). Let $\Delta_j(t)$ be the determinant of
`liftCompression (comparisonOp j) t` and write $H_j(t)$ for
`heckeValueProd j t`. Dividing the comparison identity at $t_j$ by
its value at the trivial twist cancels the constant independent of $t$.
Rearranging gives

$$
\frac{Z_j(1)}{Z_j(\tau)}
= \frac{\Delta_j(t_j)}{\Delta_j(1)}
  \left(\frac{H_j(t_j)}{H_j(1)}\right)^{-d}.
$$

This is the identity used in `heightLe_liftDeterminant_ratio`.
See `IsComparisonOperator.exists_normDet_sq_mul_det_eq` and the
nonvanishing argument in [LiftVolumeHeight](../src/New/OneLift/LiftVolumeHeight.lean).

For each of the three exchange pairs at $j$, let $z_{ji}$ be its upper
endpoint. Put $s_j=\sum_i z_{ji}^2$. Let $B_j$ be the product of the
critical-value ratios over these pairs and their lower points
$1,\ldots,z_{ji}$, with the signs from
[`heckeValueProd_eq_mul_prod_ratio_sq`](../src/New/OneLift/HeckeValues/TwistedValueHeights.lean).
That lemma gives $H_j(t_j)/H_j(1)=Q^{s_j}B_j^2$.

Set $C_\tau=\prod_j\Delta_j(t_j)$, $C_0=\prod_j\Delta_j(1)$,
$R=\prod_j B_j^{-1}$ and $E=d\sum_j s_j$. Multiplying over the lifts gives

$$
Y=\prod_j\frac{Z_j(1)}{Z_j(\tau)}
 = \frac{C_\tau}{C_0 Q^E}(R^2)^d.
$$

## Accounting for the denominators

There is a positive integer $n$ depending only on $D$ such that
$n/C_0$ is an algebraic integer. Indeed,
`IsComparisonOperator.norm_map_det_liftCompression_le` bounds every
automorphic image of each $\Delta_j(1)$. A transcendental complex
number has unbounded orbit under field automorphisms of $\mathbb C$,
since one can extend a map between transcendence bases. Thus the
nonzero product $C_0$ is algebraic. Clear the denominator of its inverse
once, before choosing the twist.

Let $\mathcal O$ be the algebraic integers in $\mathbb C$. Fix a maximal
ideal $J$ above a rational prime $p$ with $p\nmid Q$. Suppose that for
nonnegative integers $k,e$ both

$$
p^k C_\tau \quad\text{and}\quad R^2/p^e
$$

belong to $\mathcal O_J$. Write $n=p^v u$ with $p\nmid u$. If
$g=ed-k-v\ge 0$, then $Y/p^g$ belongs to $\mathcal O_J$, as seen from

$$
\frac{Y}{p^g}
= (p^k C_\tau)\,\frac{n}{C_0}\,
  \frac{1}{uQ^E}\left(\frac{R^2}{p^e}\right)^d.
$$

The middle denominator is a unit at $J$. For example, when $p\nmid n$,
$k=0$ and $e=1$, the gain is $d$ powers of $p$.

## What one place rules out

If $g\ge 1$, the same twist rules out $b/Y^2\in\mathcal O$ for **every**
squarefree positive integer $b$. Otherwise multiplying by $(Y/p)^2$
would put $b/p^2$ in $\mathcal O_J$. Since
$\mathcal O_J\cap\mathbb Q=\mathbb Z_{(p)}$, this forces $p^2\mid b$.
For the intersection equality, a reduced rational fraction with
denominator divisible by $p$ would have unit numerator and nonunit
denominator at $J$, so it cannot lie in the local ring.

The qualification on $g$ matters. For a scalar $y=\sqrt p$, the
multiplier $1/y$ has absolute value $p^{-1/2}$ at every conjugate and
clears $y$ exactly. Yet $y/M$ integral for a positive integer $M$
forces $M^2\mid p$, so $M=1$. This example illustrates the gap between
a height bound and divisibility by a rational integer.

The factorization alone gives no twist satisfying the two local
hypotheses with $ed>k+v$. Even a witness at one place leaves open
simultaneous control of the auxiliary ratios at all required places
and the total gain across primes.
