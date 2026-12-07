# Summation variables

**[Open the interactive visualization](https://phygibs.github.io/summation-variables/)**

An interactive illustration of how to change the variables of a double sum and regroup its terms according to the difference between two integer indices.

## Mathematical idea

Consider a general function $f(n,m)$ of two non-negative integer variables. We wish to rewrite the double sum

```math
S=\sum_{n=0}^{\infty}\sum_{m=0}^{\infty} f(n,m).
```

### 1. Change the summation variables

Introduce the integer $\ell=n-m$ while keeping $m$ unchanged. The transformation and its inverse are

```math
(n,m)\longmapsto(\ell,m),\qquad n=m+\ell.
```

The original and transformed summation domains are

```math
\begin{aligned}
\text{Original:}\quad & n\geq 0,\qquad m\geq 0,\\
\text{New:}\quad & m+\ell\geq 0,\qquad m\geq 0.
\end{aligned}
```

Since $\ell$ is the difference of two non-negative integers, it can take any integer value.

### 2. Reorder the double sum

Choose $\ell$ as the outer summation index and $m$ as the inner summation index. Then

```math
\sum_{n=0}^{\infty}\sum_{m=0}^{\infty} f(n,m) = \sum_{\ell\in\mathbb{Z}}\sum_{m\geq 0,\;m+\ell\geq 0} f(m+\ell,m)
```

This rearrangement is valid, for example, if the original sum is absolutely convergent or if all terms are non-negative (allowing an infinite total in the latter case).

No extra independent summation index has been introduced: we have replaced $n$ by $\ell$.

### 3. Example: the inner sum

Define

```math
F_{\ell}=\sum_{m\geq 0,\;m+\ell\geq 0} f(m+\ell,m).
```

The original double sum can now be written as $S=\sum_{\ell\in\mathbb{Z}}F_\ell$.

For example, the first few terms for three different values of the outer index are

```math
\begin{aligned}
F_{-2}&=f(0,2)+f(1,3)+f(2,4)+\cdots,\\
F_0&=f(0,0)+f(1,1)+f(2,2)+\cdots,\\
F_2&=f(2,0)+f(3,1)+f(4,2)+\cdots.
\end{aligned}
```

Geometrically, a diagonal of constant $\ell$ in the original coordinates becomes a vertical column in the new coordinates. The outer sum selects a column, and the inner sum runs over all allowed points in that column.

## Application in physics

This change of variables is useful when decomposing operators into Bohr-frequency components in open quantum systems. For a quantum harmonic oscillator, $\ell$ labels the change in excitation number, corresponding to an energy change $\Delta E_\ell=\hbar\omega_m\ell$. Grouping transitions with the same $\ell$ separates their common oscillatory time dependence, which is useful when deriving the secular approximation.

## Explore

- Change $\ell$ with the slider, buttons, or by clicking a column.
- Adjust the visible range of summation indices.
- Compare the original and transformed summation domains.
- Export the selected configuration as an SVG figure.

Only finite portions of the infinite summation domains are displayed.

## Run locally

Download [index.html](index.html) and open it in a web browser. The visualization is self-contained, written in HTML, CSS and JavaScript, and requires no installation or internet connection.

## License

This project is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.

You may share and adapt the material, including for commercial purposes, provided appropriate credit is given, a link to the license is included, and any changes are indicated. See [LICENSE](LICENSE) for the full license text.
