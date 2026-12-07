# Summation variables

**[Open the interactive visualization](https://phygibs.github.io/summation-variables/)**

An interactive illustration of a change of summation variables, motivated by the decomposition of mechanical operators into Bohr-frequency components in open quantum systems.

## Mathematical idea

Starting with two non-negative integer indices \(n,m\), introduce the new variable \(\ell=n-m\), keeping \(m\) unchanged:

$$
(n,m)\longrightarrow(\ell,m),\qquad n=m+\ell.
$$

The original domain \(n\geq0,\ m\geq0\) becomes \(m\geq0,\ m+\ell\geq0\). Thus, whenever the rearrangement is valid,

$$
\sum_{n,m=0}^{\infty} f(n,m)
=
\sum_{\ell\in\mathbb Z}
\sum_{\substack{m\geq0\\m+\ell\geq0}}
f(m+\ell,m).
$$

A diagonal of constant \(\ell\) in the original coordinates becomes a vertical column in the new coordinates. For the quantum harmonic oscillator, \(\ell\) labels the change in excitation number, with energy change \(\Delta E_\ell=\hbar\omega_m\ell\). Grouping transitions this way separates the oscillatory time dependence and is useful when deriving the secular approximation.

## Explore

- Change \(\ell\) with the slider, buttons, or by clicking a column.
- Adjust the visible range of summation indices.
- Compare the original and transformed summation domains.
- Export the selected configuration as an SVG figure.

Only finite portions of the infinite summation domains are displayed.

## Run locally

Download [index.html](index.html) and open it in a web browser. The visualization is self-contained, written in HTML, CSS and JavaScript, and requires no installation or internet connection.

## License

This project is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.

You may share and adapt the material, including for commercial purposes, provided appropriate credit is given, a link to the license is included, and any changes are indicated. See [LICENSE](LICENSE) for the full license text.
