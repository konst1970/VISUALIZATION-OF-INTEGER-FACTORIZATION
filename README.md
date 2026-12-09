# Visualization of Integer Factorization

A lightweight, interactive research and educational tool for exploring the geometry of integer factorization directly in a web browser.

## Overview

The project investigates how different coordinate representations reveal the geometric structure of integer factorization. It combines predefined coordinate transformations, user-defined mathematical mappings, and modular filtering inspired by Hittmeir's hyperbolic sieve.

The application is intended for researchers, university lecturers, and students interested in computational number theory, discrete mathematics, and scientific visualization. It complements general-purpose mathematical software rather than competing with it. It is not intended to provide a new or faster general-purpose factorization algorithm.

## Getting started

1. Download `figure_1_2_custom_coordinates_v3.html` from this repository, or clone the repository:

   ```bash
   git clone https://github.com/konst1970/VISUALIZATION-OF-INTEGER-FACTORIZATION.git
   cd VISUALIZATION-OF-INTEGER-FACTORIZATION
   ```

2. Open the HTML file in a modern web browser with JavaScript enabled.
3. Select English (EN) or Ukrainian (UA), enter the target integer, and click **Plot**.

No installation, package manager, build process, web server, or Internet connection is required after downloading the file.

## Mathematical model

For a target integer $N$, consider candidate integer factor pairs $2 \le p \le q$ with $pq \le N$. Define

$$x=\frac{p+q}{2},\qquad t=\frac{q-p}{2},\qquad M=pq=x^2-t^2.$$

Exact nontrivial factor pairs satisfy $M=N$. The application visualizes this boundary, candidate pairs, semiprime points, and constant-factor families under different coordinate mappings.

### Coordinate representations

| Representation | Horizontal coordinate $u$ | Vertical coordinate $v$ |
| --- | --- | --- |
| Original hyperbola | $x$ | $t$ |
| Product difference | $M-N$ | $t$ |
| Square-root transformation | $\sqrt M-\sqrt N$ | $t$ |
| Horizontal straightening | $x-\sqrt{N+t^2}$ | $t$ |
| Logarithmic geometry | $\ln(M/N)$ | $\frac12\ln(q/p)$ |
| Product and smaller factor | $M-N$ | $p$ |
| User-defined representation | $f(x,t,N)$ | $g(x,t,N)$ |

The first six mappings are predefined. The seventh allows independent mathematical expressions for both coordinate axes. For example, enter `(M-N)/N` in the `u` field and `log(q/p)/2` in the `v` field, then click **Apply formulas**.

Available variables include `x`, `t`, `p`, `q`, `M`, `N`, and `z`. Constants `pi` and `e`, arithmetic operators, powers, and elementary functions such as `sqrt`, `log`, `exp`, `sin`, `cos`, `abs`, and `floor` are supported. Multiplication must be explicit (e.g., `2*x`). Expressions are processed by a restricted parser without `eval()` or the `Function` constructor.

## Main features

- Interactive plots with zooming, panning, and point inspection.
- Side-by-side comparison of all seven coordinate representations.
- Display controls for semiprime points, integer lattice points, constant-factor families, and exact solutions.
- Optional modular filtering applied to candidate sums independently of the selected coordinate mapping.
- A separate hyperbolic sieve and bounded CRT dashboard with modular hyperbolas, sieve bands, intermediate CRT states, candidate coordinates, and exact verification results.
- Comparison of ascending and locally optimized modulus orders, including a check that both produce identical candidate sets.
- Bilingual interface (English and Ukrainian).

## Hyperbolic sieve and bounded CRT

This module is based on the mathematical approach described by Markus Hittmeir in *Integer factorization as subset-sum problem* (2023), particularly the hyperbolic sieve for improving Fermat-style factorization.

For $L=\lceil 2\sqrt N\rceil$ and $z=p+q-L$, the discriminant is

$$D(z)=(z+L)^2-4N.$$

For each selected odd prime modulus coprime to $N$, admissible residue classes are computed. Bounded Chinese remaindering combines these restrictions for $0\le z\le\Lambda$, where $\Lambda$ is the user-specified search bound. The remaining candidates are checked using exact integer arithmetic.

The implementation is adapted for interactive visualization and does not reproduce the complete multiple-choice subset-sum algorithm in Hittmeir's paper. The geometry overlay illustrates filtering by admissible sums, not factorization testing of every displayed semiprime point.

## Example workflow

1. Enter `3233` in the factorization geometry panel and click **Plot**.
2. Compare the original hyperbola and product difference representations. The exact solution is $3233=53\times61$, corresponding to $(x,t)=(57,4)$ and $(u,v)=(0,4)$ in the product difference representation.
3. Enable **Hittmeir's sieve** to observe the effect of modular restrictions.
4. Open the hyperbolic sieve dashboard. Set `N = 3233`, `Λ = 1504`, and select all 14 prime moduli (3 through 47). Click **Plot** to inspect the surviving candidate and its verification.
5. Return to the geometry panel and experiment with user-defined formulas or **Compare all 7**.

## Implementation and limitations

Version v3 is a single self-contained HTML file (79,141 bytes in the documented version). It uses HTML5, CSS, native JavaScript, the Canvas 2D API, and browser APIs, with no third-party libraries. Exact sieve calculations use `BigInt`; graphical coordinates use floating-point arithmetic.

- The geometry panel accepts integer values of N from 4 to 300,000. Dense point sets and line families may be downsampled for display.
- The separate CRT dashboard accepts N with up to 40 decimal digits and a bound Λ with up to 13 decimal digits, subject to computational limits. A selected modulus dividing N is reported rather than processed by the dashboard.
- The dashboard limits intermediate states and final candidates to 500,000 each. Large inputs can be computationally expensive.
- User-defined mappings need not be continuous or invertible. Invalid or out-of-range coordinates are omitted; plotted curves are approximations.
- Candidate-count reduction is not a measured speedup. Failure to find a factor within a bounded interval does not establish primality. Educational effectiveness has not been formally evaluated.

## Research context and citation

This software accompanies research entitled *Methods of Geometric Representation and Interactive Visualization of Integer Factorization*. If you use the software in academic work, please cite the repository and the version or commit used.

Suggested software citation:

> Kharchenko, K. (2026). *Visualization of Integer Factorization* (version v3) [Computer software]. GitHub. https://github.com/konst1970/VISUALIZATION-OF-INTEGER-FACTORIZATION

Mathematical reference:

> Hittmeir, M. (2023). Integer factorization as subset-sum problem. *Journal of Number Theory, 249*, 93–118. https://doi.org/10.1016/j.jnt.2023.02.010

Open preprint: https://arxiv.org/abs/2205.10074

## Future research

Possible extensions include three-dimensional visualization, Rust-based computational components, GPU acceleration, and interactive visualization of other sieve-based factorization methods, including QS, MPQS, SIQS, and GNFS.

## Author

**Kostiantyn Kharchenko, PhD**  
Associate Professor, Department of System Design  
Educational and Scientific Institute for Applied System Analysis  
National Technical University of Ukraine “Igor Sikorsky Kyiv Polytechnic Institute”, Kyiv, Ukraine

- ORCID: https://orcid.org/0000-0002-7334-8038
- GitHub: https://github.com/konst1970
- E-mail: kharchenko.kostiantyn@edu.kpi.ua

## Generative AI disclosure

Generative AI tools, including OpenAI GPT-5.5 and Claude, assisted in software development, literature and software discovery, and preparation of research documentation. The author takes responsibility for the software and the associated research materials.

## License

The source code is publicly accessible. A software license has not yet been specified in this repository. Public availability alone does not grant an open-source license; please contact the author regarding reuse until a license is provided.
