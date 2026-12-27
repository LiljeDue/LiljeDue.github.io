In my last [blog post](https://liljedue.dk/blog/maximum-subarray-sum/) I wrote
that I had an elegant derivation. I think it was good from a data-parallel
programming perspective, but I believe I have an even more general and elegant
derivation. This derivation is based on the work of [Sato and
Iwasaki](https://dl.acm.org/doi/10.1145/1993498.1993554). I am sure that this
technique has been used before, possibly even before their work. The idea in the
Sato and Iwasaki paper is that you can take a sequential loop algorithm and
rewrite it as matrix multiplication. I am not going to follow exactly step by
step what they do, but I am going to use a similar approach to derive parallel
algorithms from sequential ones.

# Maximum Subarray Sum

If we remind ourselves of Kadane's algorithm to begin with:

```
int kadane_nonempty(int xs[], int n) {
    int s = INT_MIN;  // best sum of a non-empty subarray ending at the current element
    int m = INT_MIN;  // best sum seen so far
    for (int i = 0; i < n; i++) {
        s = max(s, 0) + xs[i];
        m = max(m, s);
    }
    return m;
}
```

We can reformulate this loop as recurrence relations where $x_i$ (the element
`xs[i-1]`) is just a constant known ahead.

$$
\begin{aligned}
  s_0 & = -\infty \\
  m_0 & = -\infty \\
  s_i &= \max \{ s_{i-1}, 0\} + x_i \\
  m_i &= \max \{ m_{i - 1}, s_i\}
\end{aligned}
$$

What Blelloch describes in the paper [Prefix Sums and Their
Applications](https://www.cs.cmu.edu/~guyb/papers/Ble93.pdf) is that you can
solve recurrence relations using a prefix sum. What it requires is that you have
something like a semiring and a recurrence relation that is linear in it, which
we can bring into homogeneous form. As we saw in the previous blog post, maximum
and addition form the semiring $(\overline{\mathbb{Z}}, \max, +, -\infty, 0)$
where $\overline{\mathbb{Z}} = \mathbb{Z} \cup \{-\infty\}$. So now we have to
see if we can get a homogeneous one. We can start by distributing $+$ over
$\max$ in $s_i$.

$$
\begin{aligned}
  s_i &= \max \{ s_{i-1}, 0\} + x_i = \max \{ s_{i-1} + x_i, x_i\}
\end{aligned}
$$

Now we can substitute $s_i$ into $m_i$:

$$
\begin{aligned}
  m_i &= \max \{ m_{i - 1}, s_i\} \\
  &= \max \{ m_{i - 1}, \max \{ s_{i-1}, 0\} + x_i\} \\
  &= \max \{ m_{i - 1}, \max \{ s_{i-1} + x_i, x_i\}\} \\
  &= \max \{ s_{i-1} + x_i, m_{i - 1}, x_i\}
\end{aligned}
$$

Now we can formulate these two recurrence relations as three recurrence
relations, which make up our system of homogeneous recurrence relations. We
introduce a variable $z_i$ with $z_0 = 0$ to handle that some terms do not have
a variable attached to them. Since $z_i = z_{i-1}$, it stays $0$, so $z_{i-1} +
x_i = x_i$. Terms that are not used are added with $-\infty$, which annihilates
$+$ and is the neutral element of $\max$, so they do not change the result.

$$
\begin{aligned}
  s_i &= \max \{ s_{i-1} + x_i, m_{i - 1} + (-\infty), z_{i - 1} + x_i\} \\
  m_i &= \max \{ s_{i-1} + x_i, m_{i - 1} + 0, z_{i - 1} + x_i\} \\
  z_i &=  \max \{ s_{i-1} + (-\infty), m_{i - 1} + (-\infty), z_{i - 1} + 0\}
\end{aligned}
$$

We can formulate this as a matrix using Blelloch's description for solving
recurrence relations with matrices.

$$
  \begin{bmatrix} s_i \\ m_i \\ z_i \end{bmatrix}
  =
  \begin{bmatrix}
    x_i     & -\infty & x_i \\
    x_i     & 0       & x_i \\
    -\infty & -\infty & 0
  \end{bmatrix}
  \otimes
  \begin{bmatrix} s_{i-1} \\ m_{i-1} \\ z_{i-1} \end{bmatrix}.
$$

Now if we were to simulate the loop we could do it like so.

$$
  v_n = A_n \otimes \Bigl( A_{n-1} \otimes \bigl( \cdots \otimes ( A_2 \otimes ( A_1 \otimes v_0 ) ) \cdots \bigr) \Bigr).
$$

But since matrix multiplication over a semiring is associative, we can rewrite
our simulation of the loop like so.

$$
  v_n = \bigl( A_n \otimes A_{n-1} \otimes \cdots \otimes A_2 \otimes A_1 \bigr) \otimes v_0 .
$$

So we can actually perform a parallel map-reduce on all $x_i$ by mapping them to
the matrix form and combining them using matrix multiplication. Then we simply
have to multiply by our initial state $v_0 = \begin{bmatrix} -\infty & -\infty &
0 \end{bmatrix}^{\top}$.

Multiplying two such matrices gives a matrix of the same form, where five of the
nine entries are always the same, so we only need to keep track of the remaining
four: $a$ and $c$ in the first row, and $b$ and $d$ in the second. Multiplying
two matrices then becomes the same operator on tuples $(a, c, b, d)$ as in the
previous blog post

$$
\begin{gathered}
  (a_1, c_1, b_1, d_1) \bowtie (a_2, c_2, b_2, d_2) \\
  = \\
  (a_1 + a_2, \max \{ c_2, c_1 + a_2 \}, \max \{ b_1, a_1 + b_2 \}, \max \{ d_1, d_2, c_1 + b_2 \})
\end{gathered}
$$

with the neutral element $(0, -\infty, -\infty, -\infty)$, where each $x_i$ maps
to $(x_i, x_i, x_i, x_i)$. The answer is the fourth component of the final
reduction, which we get with the projection $\pi_4$:

$$
  m_n = \pi_4 \Bigl( \mathop{\bowtie}_{i=1}^{n} (x_i, x_i, x_i, x_i) \Bigr).
$$

In Futhark this becomes the following, where `i32.lowest` plays the role of
$-\infty$:

```
def ninf : i32 = i32.lowest  -- plays the role of -infinity

def add (x: i32) (y: i32) : i32 =
  if x == ninf || y == ninf then ninf else x + y

def mss (a1: i32, c1: i32, b1: i32, d1: i32)
        (a2: i32, c2: i32, b2: i32, d2: i32) =
  ( add a1 a2
  , i32.max c2 (add c1 a2)
  , i32.max b1 (add a1 b2)
  , i32.max (i32.max d1 d2) (add c1 b2) )

def kadane (xs: []i32) : i32 =
  let (_, _, _, d) = reduce mss (0, ninf, ninf, ninf) (map (\x -> (x, x, x, x)) xs)
  in d
```

# Longest Satisfying Segment

Now let us go a step further and see what else we can derive. What about the
longest satisfying segment algorithm? We can write down a sequential algorithm
which solves this problem.

```
typedef struct { int start, end; } segment;

segment lssp(int xs[], int n) {
    int s = 0;   // length of the satisfying segment ending at the current element
    int m = 0;   // length of the longest satisfying segment seen so far
    int e = -1;  // index where that segment ends
    for (int i = 0; i < n; i++) {
        bool connected = i > 0 && pred2(xs[i-1], xs[i]);
        bool satisfied = pred1(xs[i]);
        if (satisfied && connected) s = s + 1;
        else if (satisfied)         s = 1;
        else                        s = 0;
        if (s > 0 && s >= m) { m = s; e = i; }
    }
    return (segment){ e - m + 1, e };  // xs[start..end], inclusive
}
```

Here `pred1` is used to know if a given element belongs in the segment, and
`pred2` is used to know if two neighbouring elements are in the same connected
segment. As an example, we could define the predicates such that the longest
increasing segment of positive numbers is found.

```
bool pred1(int x)        { return x > 0; }  // only positive numbers can be in a segment
bool pred2(int x, int y) { return x < y; }  // neighbours must increase
```

Now what we need to do is to rewrite it as a system of recurrence relations,
where, as before, $x_i$ is the element `xs[i-1]`.

$$
\begin{aligned}
  s_0 &= 0 \\
  m_0 &= 0 \\
  e_0 &= 0 \\
  \kappa_i &=
  \begin{cases}
    \mathit{false} & i = 1 \\
    \mathit{pred}_2(x_{i-1}, x_i) & i > 1
  \end{cases} \\
  \sigma_i &= \mathit{pred}_1(x_i) \\
  s_i &=
  \begin{cases}
    s_{i-1} + 1 & \sigma_i \wedge \kappa_i \\
    1 & \sigma_i \wedge \neg\kappa_i \\
    0 & \neg\sigma_i
  \end{cases} \\
  m_i &= \max \{ m_{i-1}, s_i \} \\
  e_i &=
  \begin{cases}
    i & s_i > 0 \wedge s_i \ge m_{i-1} \\
    e_{i-1} & \text{otherwise}
  \end{cases}
\end{aligned}
$$

The segment is then $x_{e_n - m_n + 1}, \dots, x_{e_n}$.

The case split in $s_i$ does not look like something we can write in our
semiring. But $\kappa_i$ and $\sigma_i$ only depend on the input, so just like
$x_i$ they are constants known ahead, and the cases only choose the
coefficients. We can therefore rewrite $s_i$ as

$$
\begin{aligned}
  s_i &= \max \{ s_{i-1} + \alpha_i, \gamma_i \} \\
  (\alpha_i, \gamma_i) &=
  \begin{cases}
    (1, -\infty) & \sigma_i \wedge \kappa_i \\
    (-\infty, 1) & \sigma_i \wedge \neg\kappa_i \\
    (-\infty, 0) & \neg\sigma_i
  \end{cases}
\end{aligned}
$$

which we can check case by case:

$$
\begin{aligned}
  \max \{ s_{i-1} + 1, -\infty \} &= s_{i-1} + 1 \\
  \max \{ s_{i-1} + (-\infty), 1 \} &= 1 \\
  \max \{ s_{i-1} + (-\infty), 0 \} &= 0
\end{aligned}
$$

So annihilation is what resets the segment: the coefficient
$\alpha_i = -\infty$ throws away the old length $s_{i-1}$.

Now we can substitute $s_i$ into $m_i$:

$$
\begin{aligned}
  m_i &= \max \{ m_{i-1}, s_i \} \\
  &= \max \{ m_{i-1}, \max \{ s_{i-1} + \alpha_i, \gamma_i \} \} \\
  &= \max \{ s_{i-1} + \alpha_i, m_{i-1}, \gamma_i \}
\end{aligned}
$$

The recurrence for $e_i$ is a problem. Its value is not chosen by a constant
known ahead, but by comparing previous values of the recurrence, $s_i$ and
$m_{i-1}$. So it does not form a homogeneous recurrence relation. One way around
it is to precompute $s_i$ and $m_{i-1}$ and use them to instantiate the matrices
in a second run. This would not be a single monoid in the end, so a much better
idea is to realize what $m_i$ and $e_i$ form together. $m_n$ is the length of
the longest satisfying segment, that is, the largest $s_i$, and $e_n$ is the
index where that segment ends, the last index if several maxima exist. So, as
long as some element satisfies the predicates, $e_n$ is the argmax of $s_i$, and
we can compute both as a single maximum over pairs, compared lexicographically.

$$
\begin{gathered}
  (m_n, e_n) = \max_{1 \leq i \leq n}~(s_i, i)
\end{gathered}
$$

So instead of keeping track of $e$ separately, we define a semiring of pairs
(length, position). Let $G = \mathbb{Z}^2$ with componentwise addition and the
lexicographic order, so $(a, b) < (c, d)$ if $a < c$, or $a = c$ and $b < d$.
Adding the same pair to both sides of an inequality preserves it, so addition
distributes over the lexicographic maximum, and $(\overline{G}, \max, +,
-\infty, (0, 0))$, where $\overline{G} = G \cup \{-\infty\}$, is a semiring. We
write $\mathbf{0} = (0, 0)$ for its multiplicative unit. Everything we have done
so far only used the semiring laws, so it carries over to $\overline{G}$.

Now $s_i$ becomes the pair (length of the segment ending at $i$, $i$). Extending
a segment adds one element and moves one position, so it adds $(1, 1)$, while
starting a new segment or breaking one sets the pair directly:

$$
\begin{aligned}
  s_0 &= \mathbf{0} \\
  m_0 &= \mathbf{0} \\
  s_i &= \max \{ s_{i-1} + \alpha_i, \gamma_i \} \\
  m_i &= \max \{ s_{i-1} + \alpha_i, m_{i-1}, \gamma_i \} \\
  (\alpha_i, \gamma_i) &=
  \begin{cases}
    ((1, 1), -\infty) & \sigma_i \wedge \kappa_i \\
    (-\infty, (1, i)) & \sigma_i \wedge \neg\kappa_i \\
    (-\infty, (0, i)) & \neg\sigma_i
  \end{cases}
\end{aligned}
$$

Since $s_{i-1}$ carries the position $i - 1$, adding $(1, 1)$ gives exactly the
position $i$. Just like before we introduce $z_i$ with $z_0 = \mathbf{0}$ to get
a system of homogeneous recurrence relations.

$$
\begin{aligned}
  s_i &= \max \{ s_{i-1} + \alpha_i, m_{i-1} + (-\infty), z_{i-1} + \gamma_i \} \\
  m_i &= \max \{ s_{i-1} + \alpha_i, m_{i-1} + \mathbf{0}, z_{i-1} + \gamma_i \} \\
  z_i &= \max \{ s_{i-1} + (-\infty), m_{i-1} + (-\infty), z_{i-1} + \mathbf{0} \}
\end{aligned}
$$

Which we can formulate as a matrix.

$$
  \begin{bmatrix} s_i \\ m_i \\ z_i \end{bmatrix}
  =
  \begin{bmatrix}
    \alpha_i & -\infty    & \gamma_i \\
    \alpha_i & \mathbf{0} & \gamma_i \\
    -\infty  & -\infty    & \mathbf{0}
  \end{bmatrix}
  \otimes
  \begin{bmatrix} s_{i-1} \\ m_{i-1} \\ z_{i-1} \end{bmatrix}.
$$

This is the same form as the matrix for Kadane's algorithm, so once again we can
perform a parallel map-reduce, mapping each $x_i$ to its $\alpha_i$ and
$\gamma_i$, and then multiply by the initial state $v_0 = \begin{bmatrix}
\mathbf{0} & \mathbf{0} & \mathbf{0} \end{bmatrix}^{\top}$.

$$
  v_n = \bigl( A_n \otimes A_{n-1} \otimes \cdots \otimes A_2 \otimes A_1 \bigr) \otimes v_0 .
$$

The second entry of $v_n$ is $m_n = (L, r)$. If $L > 0$, the longest satisfying
segment has length $L$ and ends at position $r$, so it covers the positions $r -
L + 1, \dots, r$.

Since the matrix has the same form, we can also use the same operator $\bowtie$,
now on tuples of pairs. Each $x_i$ maps to $(\alpha_i, \gamma_i, \alpha_i,
\gamma_i)$, the neutral element is $(\mathbf{0}, -\infty, -\infty, -\infty)$,
and just like for Kadane's algorithm the answer is

$$
  m_n = \pi_4 \Bigl( \mathop{\bowtie}_{i=1}^{n} (\alpha_i, \gamma_i, \alpha_i, \gamma_i) \Bigr).
$$

As a side note, the same trick also works for Kadane's algorithm. Here the sum
and the end of a segment do not determine where it starts, so we also need its
length, and we use triples (sum, length, position) in the semiring
$(\overline{G}, \max, +, -\infty, (0, 0, 0))$ with $G = \mathbb{Z}^3$ and
$\overline{G} = G \cup \{-\infty\}$. Extending a segment adds $(x_i, 1, 1)$, and
starting a new one sets $(x_i, 1, i)$:

$$
\begin{aligned}
  s_0 &= -\infty \\
  m_0 &= -\infty \\
  s_i &= \max \{ s_{i-1} + (x_i, 1, 1), (x_i, 1, i) \} \\
  m_i &= \max \{ m_{i-1}, s_i \}
\end{aligned}
$$

This gives the same matrix as before with $\alpha_i = (x_i, 1, 1)$, $\gamma_i =
(x_i, 1, i)$ and $\mathbf{0} = (0, 0, 0)$, and the initial state $v_0 =
\begin{bmatrix} -\infty & -\infty & \mathbf{0} \end{bmatrix}^{\top}$. Then $m_n
= (S, L, r)$, where $S$ is the maximum sum, achieved by the segment covering the
positions $r - L + 1, \dots, r$. Ties are broken in the order of the components:
the largest sum, then the longest segment, then the rightmost one.

In Futhark, the longest satisfying segment becomes the following, where the pair
`(i64.lowest, i64.lowest)` plays the role of $-\infty$. Since the positions in
the pairs count from $1$ like $x_i$, the last line converts them back to the
start and end in `xs`:

```
type pair = (i64, i64)  -- (length, position)

def pninf : pair = (i64.lowest, i64.lowest)  -- plays the role of -infinity

def padd (x: pair) (y: pair) : pair =
  if x.0 == i64.lowest || y.0 == i64.lowest then pninf
  else (x.0 + y.0, x.1 + y.1)

def pmax (x: pair) (y: pair) : pair =
  if x.0 > y.0 || (x.0 == y.0 && x.1 >= y.1) then x else y

def lss (a1: pair, c1: pair, b1: pair, d1: pair)
        (a2: pair, c2: pair, b2: pair, d2: pair) =
  ( padd a1 a2
  , pmax c2 (padd c1 a2)
  , pmax b1 (padd a1 b2)
  , pmax (pmax d1 d2) (padd c1 b2) )

def lssp [n] (pred1: i32 -> bool) (pred2: i32 -> i32 -> bool)
             (xs: [n]i32) : (i64, i64) =
  let f i x =
    let prev = xs[i64.max 0 (i - 1)]
    let satisfied = pred1 x
    let connected = i > 0 && pred2 prev x
    let (alpha, gamma) =
      if satisfied && connected then ((1, 1), pninf)
      else if satisfied then (pninf, (1, i + 1))
      else (pninf, (0, i + 1))
    in (alpha, gamma, alpha, gamma)
  let (_, _, _, (len, r)) =
    reduce lss ((0, 0), pninf, pninf, pninf) (map2 f (iota n) xs)
  in if len > 0 then (r - len, r - 1) else (0, -1)  -- start and end in xs
```

For this problem the operator can be simplified further. Since every $\alpha_i$
is either $(1, 1)$ or $-\infty$, most of the entries are determined by the
length of the segment, so a smaller tuple is enough, but we will not derive that
here.

# A Moving Average of a Moving Average

Another algorithm we want to derive is a [moving
average](https://en.wikipedia.org/wiki/Moving_average#Simple_moving_average) of
a moving average, where each element is replaced by the average of the last $k$
elements. I was told by a professor at PLTC that this is useful in image
processing. It can be computed using two scans. But it would be even better to
compute it with a single scan, which reduces the number of passes over the data.
If we start by considering the sequential implementation:

```
void sma_of_sma(double xs[], double ws[], int n, int k, int l) {
    double ys[n];  // the first moving average
    double y = 0;
    double w = 0;
    for (int i = 0; i < n; i++) {
        y = y + (xs[i] - (i >= k ? xs[i-k] : 0)) / k;
        ys[i] = y;
        w = w + (y - (i >= l ? ys[i-l] : 0)) / l;
        ws[i] = w;
    }
}
```

The first step in the derivation is to write out the recurrence relations:

$$
\begin{aligned}
  y_0 &= 0 \\
  w_0 &= 0 \\
  y_i &= y_{i-1} + \frac{x_i - x_{i-k}}{k} \\
  w_i &= w_{i-1} + \frac{y_i - y_{i-l}}{l}
\end{aligned}
$$

Here $y_i$ is the first moving average and $w_i$ the second, and as before $x_i$
is the element `xs[i-1]`. Elements before the start of the array count as $0$,
so $x_j = 0$ and $y_j = 0$ for $j \le 0$.

We cannot turn these into homogeneous recurrence relations directly. The problem
is that $w_i$ needs the value $y_{i-l}$, which is not a constant known ahead but
a value of the recurrence from $l$ steps back, so it would either have to be
passed along or we would need two passes to compute $w_i$. The solution is to
keep track of the difference $e_i = y_i - y_{i-l}$ instead, so that

$$
  w_i = w_{i-1} + \frac{e_i}{l} .
$$

To get a recurrence relation for $e_i$, we look at how it changes from one step
to the next:

$$
  e_i - e_{i-1} = (y_i - y_{i-1}) - (y_{i-l} - y_{i-l-1}) .
$$

Both differences are given by the recurrence relation for $y$, the first at
position $i$ and the second at position $i - l$. This also holds when $i - l \le
0$, since everything before the start of the array is $0$. So

$$
\begin{aligned}
  e_i &= e_{i-1} + \frac{x_i - x_{i-k}}{k} - \frac{x_{i-l} - x_{i-k-l}}{k} \\
      &= e_{i-1} + \frac{x_i - x_{i-k} - x_{i-l} + x_{i-k-l}}{k} .
\end{aligned}
$$

Now the only values from steps back are values of the input, which are constants
known ahead. To collect the divisions in one place, we write $U_i = e_i / l$ and

$$
  u_i = \frac{x_i - x_{i-k} - x_{i-l} + x_{i-k-l}}{kl} ,
$$

which only reads the input at fixed offsets, so it is just a map. We no longer
need $y$, and we are left with the recurrence relations

$$
\begin{aligned}
  U_0 &= 0 \\
  w_0 &= 0 \\
  U_i &= U_{i-1} + u_i \\
  w_i &= w_{i-1} + U_i
\end{aligned}
$$

This time we work in the semiring $(\mathbb{R}, +, \cdot, 0, 1)$, where $0$ and
$1$ play the roles that $-\infty$ and $0$ played before. Just like for Kadane's
algorithm we substitute $U_i$ into $w_i$:

$$
  w_i = w_{i-1} + U_{i-1} + u_i
$$

and introduce $z_i$, this time with $z_0 = 1$, to get a system of homogeneous
recurrence relations.

$$
\begin{aligned}
  U_i &= 1 \cdot U_{i-1} + 0 \cdot w_{i-1} + u_i \cdot z_{i-1} \\
  w_i &= 1 \cdot U_{i-1} + 1 \cdot w_{i-1} + u_i \cdot z_{i-1} \\
  z_i &= 0 \cdot U_{i-1} + 0 \cdot w_{i-1} + 1 \cdot z_{i-1}
\end{aligned}
$$

Which we can formulate as a matrix.

$$
  \begin{bmatrix} U_i \\ w_i \\ z_i \end{bmatrix}
  =
  \begin{bmatrix}
    1 & 0 & u_i \\
    1 & 1 & u_i \\
    0 & 0 & 1
  \end{bmatrix}
  \otimes
  \begin{bmatrix} U_{i-1} \\ w_{i-1} \\ z_{i-1} \end{bmatrix}.
$$

Since we want the moving average at every position, we use a scan instead of a
reduce. Each prefix product $A_i \cdots A_2 A_1$ applied to the initial state
$v_0 = \begin{bmatrix} 0 & 0 & 1 \end{bmatrix}^{\top}$ gives us $U_i$ and $w_i$.

Again only some of the entries change when we multiply two of these matrices,
this time three of them:

$$
  \begin{bmatrix} 1 & 0 & c_2 \\ t_2 & 1 & d_2 \\ 0 & 0 & 1 \end{bmatrix}
  \begin{bmatrix} 1 & 0 & c_1 \\ t_1 & 1 & d_1 \\ 0 & 0 & 1 \end{bmatrix}
  =
  \begin{bmatrix}
    1 & 0 & c_1 + c_2 \\
    t_1 + t_2 & 1 & d_1 + d_2 + t_2 c_1 \\
    0 & 0 & 1
  \end{bmatrix}
$$

So we map each position $i$ to the triple $(1, u_i, u_i)$ and scan with the
operator

$$
  (t_1, c_1, d_1) \bowtie (t_2, c_2, d_2) = (t_1 + t_2, c_1 + c_2, d_1 + d_2 + t_2 c_1)
$$

with the neutral element $(0, 0, 0)$, where $t$ counts the elements. The third
component of the $i$-th result of the scan is $w_i$, so the whole computation is
a map followed by a scan. Interestingly, the matrix has the same form as the one
for Kadane's algorithm, just in a different semiring and with the top-left entry
fixed at $1$.

Compared to computing the two moving averages with two scans, this saves
writing the first moving average to memory. Both versions read four values per
element: the map reads the input at the offsets $x_i$, $x_{i-k}$, $x_{i-l}$ and
$x_{i-k-l}$, while the two scans read $x_i$ and $x_{i-k}$, and then $y_i$ and
$y_{i-l}$. So if every read goes to memory, the single scan does one write less
per element. When $k$ and $l$ are small, the elements at the offsets were read
recently and are likely still in the cache, and the single scan then also saves
reading the first moving average back, so it moves about half as much data.

Since everything is linear in the input, the division by $kl$ can also be moved
to the end. If we leave it out of $u_i$ and map each position $i$ to $(1, x_i -
x_{i-k} - x_{i-l} + x_{i-k-l}, x_i - x_{i-k} - x_{i-l} + x_{i-k-l})$ instead,
the scan computes $kl \cdot w_i$, and we divide once afterwards. For integer
input, the scan then only adds integers.

One thing to be aware of is precision. With floating-point input, the scans can
accumulate more rounding error than the sequential implementation, while for
integer input this is not a problem if the division is done at the end. To
mitigate the error for floating-point input, the operator can use [Kahan
summation](https://futhark-lang.org/examples/kahan.html), or the input can be
converted to fixed-point numbers, so that the scan only adds integers.

I believe this can also be generalized to any number of stacked moving averages,
but I do not consider it essential for this blog post, so I will not dive into
it.

In Futhark, the moving average of a moving average becomes:

```
def sma (t1: f64, c1: f64, d1: f64) (t2: f64, c2: f64, d2: f64) =
  (t1 + t2, c1 + c2, d1 + d2 + t2 * c1)

def sma_of_sma [n] (k: i64) (l: i64) (xs: [n]f64) : [n]f64 =
  let x j = if j < 0 then 0 else xs[j]
  let u i = (x i - x (i - k) - x (i - l) + x (i - k - l)) / f64.i64 (k * l)
  let (_, _, ws) = unzip3 (scan sma (0, 0, 0) (map (\i -> (1, u i, u i)) (iota n)))
  in ws
```

# Conclusion

The conclusion is that this technique for deriving monoids can be used for some
loops, but the main point is really to rewrite recurrence relations. Some people
might however find it more natural to think in terms of loops than in terms of
recurrence relations, and a loop is easily written as recurrence relations.