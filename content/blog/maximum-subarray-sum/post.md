I recently attended the biweekly meeting of the Futhark research group. During
the meeting, [Troels Henriksen](https://sigkill.dk/) pointed out an interesting
strategy for deriving the maximum subarray sum monoid from its definition. Many
people have worked on this problem, including [Martin
Elsman](https://elsman.com/) from our section, and it is surprisingly hard to do
in a way that is easy to understand. This blog post derives the maximum subarray
sum monoid from its sequential definition in an elegant way. I do not know
whether this kind of derivation has been done before, but either way, this post
explains it.

First of all, what is the maximum subarray sum monoid? Well, it is a
[monoid](https://en.wikipedia.org/wiki/Monoid) that can be used in a
[reduce](https://en.wikipedia.org/wiki/Monoid#MapReduce) to solve the maximum
subarray problem. This is nice since then we can read the input once and compute
the maximum subarray sum in parallel. Now, what is the [maximum subarray
problem](https://en.wikipedia.org/wiki/Maximum_subarray_problem)? It is the
problem of finding a contiguous subarray of an input array whose sum is as large
as possible.

For example, in the array below the best contiguous subarray is `[4, -1, 2, 1]`,
so the maximum subarray sum is 6:

```
input:  [ -2,  1, -3,  4, -1,  2,  1, -5,  4 ]
                       ^^^^^^^^^^^^^
                       4 + (-1) + 2 + 1 = 6
```

We can solve the problem with Kadane's algorithm, here written in C-style
pseudocode:

```
int kadane_nonempty(int xs[], int n) {
    int s = INT_MIN;     // best sum of a non-empty subarray ending at the current element
    int best = INT_MIN;  // best sum seen so far
    for (int i = 0; i < n; i++) {
        s = max(s, 0) + xs[i];
        best = max(best, s);
    }
    return best;
}
```

This also reads the input only once, but it is sequential. We can also write the
algorithm in a data-parallel functional language like Futhark. Futhark has no
`-i32.inf`, but we pretend it does, to keep the code close to the math:

```
def kadane (xs: []i32) : i32 =
  let ys = scan (\s x -> i32.max s 0 + x) (-i32.inf) xs
  in reduce i32.max (-i32.inf) ys
```

But wait a second: Futhark will try to parallelize `reduce` and `scan`, whereas
in Haskell `scanl` is performed sequentially, so there this would not be an
issue. For the Futhark version to be correct, both $\max$ and $\lambda s~x \to
\max\{s, 0\} + x$ must be associative and form monoids with the smallest
possible integer as the neutral element.

Here we return to a previous blog post of mine about [monoid
composition](https://liljedue.dk/blog/monoid-composition/), which derived the
maximum subarray sum monoid, but not satisfactorily, because it required some
creativity. In that post we worked over the set $\overline{\mathbb{Z}} =
\mathbb{Z} \cup \{-\infty\}$, which has a smallest element. So to check whether
this is a valid way of expressing Kadane's algorithm in Futhark, we have to
determine whether both $(\overline{\mathbb{Z}}, \max, -\infty)$ and
$(\overline{\mathbb{Z}}, \lambda s~x \to \max\{s, 0\} + x, -\infty)$ are
monoids. It is easy to see that the first one is; it is part of the [tropical
semiring](https://en.wikipedia.org/wiki/Tropical_semiring), which also appeared
in the monoid composition post.

Now, is the second one a monoid? No. Writing $s \star x = \max\{s, 0\} + x$, it
is not associative:

$$(3 \star -5) \star 0 = 0 \neq 3 = 3 \star (-5 \star 0),$$

and $-\infty$ is only a left identity, since $s \star -\infty = -\infty \neq s$
for finite $s$. So the scan is invalid, and no choice of neutral element can
save it.

The trick is to stop scanning over numbers and scan over functions instead. Let
the input be the sequence $x_1, x_2, \dots, x_n$. For a fixed element $x$, the
step $s \star x = \max\{s, 0\} + x$ is a function of the state $s$. In the
tropical semiring, where $\max$ plays the role of $+$ and $+$ plays the role of
$\cdot$, the number $0$ plays the role of $1$, so the step is the tropical
version of $(s + 1) \cdot x = x \cdot s + x$. Multiplying out the same way,
using that $+$ distributes over $\max$, gives $\max\{s, 0\} + x = \max\{s + x,\;
x\}$. In ordinary arithmetic an affine function is $\lambda s.~a \cdot s + c$;
in the tropical semiring it becomes

$$f_{a,c}(s) = \max\{s + a,\; c\}.$$

So the step for element $x$ is the affine function $f_{x,x}$, with $a = x$ and
$c = x$. The identity is $f_{0,-\infty}$, and Kadane's state after the first $k$
elements is

$$s_k = (f_{x_k,x_k} \circ \cdots \circ f_{x_1,x_1})(-\infty).$$

Function composition is always associative, with the identity function as its
neutral element, so the problem with the scan disappears. What matters now is
that we can compose affine functions efficiently. In ordinary arithmetic an
affine function can be represented by a matrix

$$L(\lambda s.~a \cdot s + c) = \begin{bmatrix} a & c \\ 0 & 1 \end{bmatrix},$$

since multiplying it with $(s, 1)$ gives $(a \cdot s + c, 1)$. Composition then
becomes matrix multiplication, $L(g \circ f) = L(g)\,L(f)$. The same works in
the tropical semiring, where $0$ is replaced by $-\infty$ (the neutral element
of $\max$) and $1$ by $0$ (the neutral element of $+$):

$$L(f_{a,c}) = \begin{bmatrix} a & c \\ -\infty & 0 \end{bmatrix}.$$

Multiplying two such matrices, with $\max$ in place of $+$ and $+$ in place of
$\cdot$, gives

$$L(f_{a_2,c_2})\,L(f_{a_1,c_1})
= \begin{bmatrix} a_1 + a_2 & \max\{c_2,\, c_1 + a_2\} \\ -\infty & 0 \end{bmatrix}
= L(f_{a_1 + a_2,\; \max\{c_2,\, c_1 + a_2\}}),$$

so affine functions stay affine under composition. The bottom row never changes,
so every function we meet is just a pair $(a, c)$: $a$ is the sum so far and $c$
is the best suffix so far.

We can now express this in Futhark:

```
def compose (a1: i32, c1: i32) (a2: i32, c2: i32) : (i32, i32) =
  (a1 + a2, i32.max c2 (c1 + a2))

def kadane (xs: []i32) : i32 =
  let fs = scan compose (0, -i32.inf) (map (\x -> (x, x)) xs)
  in reduce i32.max (-i32.inf) (map (\(_, c) -> c) fs)
```

This is a two-pass approach: the scan writes an intermediate array that the
reduce then reads, which adds overhead in memory traffic. But this is just a
scan feeding into a reduce, so the goal now is to rewrite it as a single reduce
with one monoid, using the monoid composition rule.

Recall the composition rule from the [monoid
composition](https://liljedue.dk/blog/monoid-composition/) post. Given a
non-commutative semiring $(A, \oplus, \otimes, 0, 1)$, define on pairs

$$(a_1, b_1) \bowtie (a_2, b_2) = (a_1 \otimes a_2,\; b_1 \oplus a_1 \otimes b_2).$$

This is a monoid with neutral element $(1, 0)$, and reducing the pairs $(a_k,
a_k)$ with it gives

$$\begin{gathered}
(a_1, a_1) \bowtie (a_2, a_2) \bowtie \cdots \bowtie (a_n, a_n) \\ = \\
\big(a_1 \otimes a_2 \otimes \cdots \otimes a_n,\; a_1 \oplus (a_1 \otimes a_2)
\oplus (a_1 \otimes a_2 \otimes a_3) \oplus \cdots \oplus (a_1 \otimes a_2
\otimes \cdots \otimes a_n)\big).
\end{gathered}$$

The second component of the result is a reduce of a scan, which is exactly what
our parallel scan-reduce version of Kadane's algorithm computes. The goal now is
to see whether this formulation can be expressed as a single monoid using monoid
composition. Since the scan applies $f_{x_1,x_1}$ first, we take $f \otimes g =
g \circ f$, and $\oplus$ is the pointwise maximum, $(f \oplus g)(s) =
\max\{f(s), g(s)\}$.

First of all, both operations are associative and have identity elements.
Function composition is always associative, with the identity function as its
identity. The pointwise maximum inherits associativity from $\max$ on numbers,
with the constant function $\lambda s.~-\infty$ as its identity.

Secondly, we need left distributivity, $f \otimes (g \oplus h) = (f \otimes g)
\oplus (f \otimes h)$, which in terms of $\circ$ says that function composition
distributes over the maximum. By the definitions of $\circ$ and $\oplus$, for
every $s$,

$$\begin{aligned}
((g \oplus h) \circ f)(s) &= (g \oplus h)(f(s)) \\
&= \max\{g(f(s)),\, h(f(s))\} \\
&= \max\{(g \circ f)(s),\, (h \circ f)(s)\} \\
&= ((g \circ f) \oplus (h \circ f))(s),
\end{aligned}$$

so $(g \oplus h) \circ f = (g \circ f) \oplus (h \circ f)$, that is, $f \otimes
(g \oplus h) = (f \otimes g) \oplus (f \otimes h)$. The right-sided law can be
shown too, but it is not actually needed for monoid composition.

The last property that remains to be shown is right annihilation, $f \otimes
(\lambda s.~-\infty) = \lambda s.~-\infty$. By the definition of $\circ$, for
every $s$,

$$((\lambda s.~-\infty) \circ f)(s) = (\lambda s.~-\infty)(f(s)) = -\infty,$$

so $(\lambda s.~-\infty) \circ f = \lambda s.~-\infty$. Left annihilation,
$(\lambda s.~-\infty) \otimes f = \lambda s.~-\infty$, does not hold in general.
By the definition of $\circ$, for every $s$,

$$(f \circ (\lambda s.~-\infty))(s) = f((\lambda s.~-\infty)(s)) = f(-\infty),$$

and $f(-\infty)$ is not $-\infty$ in general, for example $f_{x,x}(-\infty) =
\max\{-\infty + x,\; x\} = x$. Luckily, left annihilation is not needed for
monoid composition either. Now we can construct the maximum subarray sum monoid
using the monoid composition rule.

Applying the rule to two pairs of affine functions gives

$$\begin{aligned}
&\phantom{=} (f_{a_1,c_1}, f_{b_1,d_1}) \bowtie (f_{a_2,c_2}, f_{b_2,d_2}) \\
&= (f_{a_1,c_1} \otimes f_{a_2,c_2},\; f_{b_1,d_1} \oplus f_{a_1,c_1} \otimes f_{b_2,d_2}) \\
&= (f_{a_2,c_2} \circ f_{a_1,c_1},\; f_{b_1,d_1} \oplus (f_{b_2,d_2} \circ f_{a_1,c_1})) \\
&= (f_{a_1 + a_2,\, \max\{c_2,\, c_1 + a_2\}},\; f_{b_1,d_1} \oplus f_{a_1 + b_2,\, \max\{d_2,\, c_1 + b_2\}}) \\
&= (f_{a_1 + a_2,\, \max\{c_2,\, c_1 + a_2\}},\; f_{\max\{b_1,\, a_1 + b_2\},\, \max\{d_1,\, d_2,\, c_1 + b_2\}}),
\end{aligned}$$

where the last step uses that the maximum of two affine functions is again
affine. For every $s$,

$$\begin{aligned}
(f_{a,c} \oplus f_{a',c'})(s) &= \max\{f_{a,c}(s),\; f_{a',c'}(s)\} \\
&= \max\{\max\{s + a,\; c\},\; \max\{s + a',\; c'\}\} \\
&= \max\{\max\{s + a,\; s + a'\},\; \max\{c,\; c'\}\} \\
&= \max\{s + \max\{a,\; a'\},\; \max\{c,\; c'\}\} \\
&= f_{\max\{a,a'\},\, \max\{c,c'\}}(s),
\end{aligned}$$

where the third step rearranges the terms, since $\max$ is associative and
commutative, and the fourth step uses that $+$ distributes over $\max$. Writing
each pair of functions as the four numbers $(a, c, b, d)$, the monoid is

$$\begin{gathered}
(a_1, c_1, b_1, d_1) \bowtie (a_2, c_2, b_2, d_2) \\
= \\
(a_1 + a_2,\; \max\{c_2,\, c_1 + a_2\},\; \max\{b_1,\, a_1 + b_2\},\;
\max\{d_1,\, d_2,\, c_1 + b_2\}).
\end{gathered}$$

The neutral element is $(1, 0) = (f_{0,-\infty}, f_{-\infty,-\infty}) = (0,
-\infty, -\infty, -\infty)$, each input element $x$ becomes $(f_{x,x}, f_{x,x})
= (x, x, x, x)$, and the answer is the second function applied to $-\infty$,
which is $f_{b,d}(-\infty) = d$. This is the maximum subarray sum monoid from
the previous post, with the components in the order $(a, c, b, d)$ instead of
$(a, b, c, d)$.

In Futhark, again pretending that `-i32.inf` exists, the scan followed by a
reduce becomes a single reduce:

```
def mss (a1: i32, c1: i32, b1: i32, d1: i32)
        (a2: i32, c2: i32, b2: i32, d2: i32) : (i32, i32, i32, i32) =
  (a1 + a2, i32.max c2 (c1 + a2), i32.max b1 (a1 + b2), i32.max (i32.max d1 d2) (c1 + b2))

def kadane (xs: []i32) : i32 =
  let (_, _, _, d) = reduce mss (0, -i32.inf, -i32.inf, -i32.inf) (map (\x -> (x, x, x, x)) xs)
  in d
```

# Final notes

One thing you might notice is that the monoid composition rule is exactly the
same as affine function composition formulated with matrix multiplication. This
was pointed out to me by [Oleg
Kiselyov](https://okmij.org/ftp/Algorithms/map-monoid-reduce.html), and it is a
very nice and straightforward way to show that monoid composition is
associative, through the fact that matrix multiplication is associative. And
when you multiply out the matrices, you can figure out which properties are
important for composing the two monoids. This also makes it interesting that a
scan feeding directly into a reduce can be thought of as affine function
composition.

I enjoy that the derivation becomes mechanical: you can see how to go from the
sequential version to the parallel one. On the other hand, you may have less
intuition for how the parallel version actually works, even though you can
derive it. In the derivation from my monoid composition blog post, it is
interesting to observe that you can compute the maximum prefix sum and the
maximum suffix sum, and then the maximum subarray sum is either the maximum
subarray sum of one of the two parts, or the maximum suffix sum of the left part
plus the maximum prefix sum of the right part. I believe that derivation gives a
much clearer intuition for how the monoid works, but it is much less clear why
it actually is a monoid.

I think it is also interesting to think about what else this approach could be
applied to. I believe it does not apply to much, since you need to exploit a
distributive property. Annihilation and identity elements are much less of a
problem, as I discussed in my previous blog post.

I still believe this kind of proof is worthwhile, even though I do not know how
generally applicable it is. Hopefully there are other use cases.
