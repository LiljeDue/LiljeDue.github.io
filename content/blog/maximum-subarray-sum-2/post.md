In my last [blog post](https://liljedue.dk/blog/maximum-subarray-sum/) I wrote
that I had an elegant derivation. I think it was good from a data-parallel
programming perspective, but I believe I have an even more general and elegant
derivation. This derivation is based on the work of [Sato and
Iwasaki](https://dl.acm.org/doi/10.1145/1993498.1993554). I am sure that this
derivation must have been done before their work or that somebody else has used
this technique before. The idea in the Sato and Iwasaki paper is that you can
take a sequential loop algorithm and rewrite it to matrix multiplication. I am
not going to follow exactly step by step what they do, but I am going to use a
similar approach to derive parallel algorithms from sequential ones.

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
solve recurrence relations using a prefix sum. What it requires is that you
have something like a semiring and a recurrence relation that is linear in it,
which we can bring into homogeneous form. We have a semiring from maximum and
addition as we saw in the previous blog post. So now we have to see if we can
get a homogeneous one. We can start by distributing $+$ over $\max$ in $s_i$.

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
a variable attached to them. Since $z_i = z_{i-1}$, it stays $0$, so
$z_{i-1} + x_i = x_i$. Terms that are not used are added with $-\infty$, which
annihilates $+$ and is the neutral element of $\max$, so they do not change the
result.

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
        bool connected = i == 0 || pred2(xs[i-1], xs[i]);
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
    \mathit{true} & i = 1 \\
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

The recurrence for $e_i$ is a problem. 