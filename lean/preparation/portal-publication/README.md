# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does the variance theorem repetition bound suffice for a unitary two-design?

## Original statement

    Fix an integer $k\ge 1$. For each $n\ge 2$, let $U_{0,n}$ be a connected, time-ordered pattern of $J_n$ RBS or FBS gates on $n$ qubits, where $J_n=O(n^a)$ for some $a\ge 0$. In the weight-$k$ sector for $n>k$, write $d_{k,n}=\binom nk$. For a sequence of positive integers $(L_n)$, let $U_{n,L_n}(\theta)$ be the circuit obtained by repeating $U_{0,n}$ exactly $L_n$ times, with fresh independent uniform angles on $[0,2\pi]$ for every gate occurrence. Define the error by
    $$
    D_n(L_n)=\left\|\mathbb E_{V\sim \mu_{\mathrm{Haar}}(U(d_{k,n}))}\big[V^{\otimes 2}\otimes\overline V^{\otimes 2}\big]-\mathbb E_\theta\big[U_{n,L_n}(\theta)^{\otimes 2}\otimes\overline{U_{n,L_n}(\theta)}^{\otimes 2}\big]\right\|_{\mathrm{op}}.
    $$
    The bar denotes entrywise complex conjugation and the norm is the Euclidean operator norm.
    
    All growth conditions are as $n\to\infty$ with $k$ fixed. The exponential bound allows constants $C>0$, $\alpha>0$, and a threshold depending on the family and repetition sequence, with $D_n(L_n)\le C e^{-\alpha n}$ for all sufficiently large $n$.
    
    For every such family and every positive-integer repetition sequence satisfying $L_n\in\Omega(\Delta_n^{-1}d_{k,n}n)$, does there exist $\alpha>0$ such that $D_n(L_n)=O(e^{-\alpha n})$?

## Source or original work

    Léo Monbroussou, Eliott Z. Mamon, Jonas Landman, Alex B. Grilo, Romain Kukla, Elham Kashefi. Trainability and Expressivity of Hamming-Weight Preserving Quantum Circuits for Machine Learning. Quantum 9, 1745 (2025). DOI 10.22331/q-2025-05-15-1745. Appendix F, subsection ten, page 46, the question about the repetition bound of Theorem F Four after Equation F dot Ninety-two, with the error defined in Equations F dot Ninety and F dot Ninety-one.

## Definitions and assumptions

    The computational basis of the sector consists of binary strings of length $n$ with exactly $k$ ones. Each gate acts on two distinct qubits. Connectivity means that the undirected graph of gate pairs on all $n$ qubits is connected. For each fixed configuration of the other qubits, the gate fixes $\lvert 00\rangle$ and $\lvert 11\rangle$. On $\lvert 01\rangle,\lvert 10\rangle$ its matrix is
    $$
    \begin{pmatrix}\cos\theta & \sigma\sin\theta\\-\sigma\sin\theta & \cos\theta\end{pmatrix},
    $$
    where $\sigma=1$ for RBS and $\sigma=(-1)^f$ for FBS, with $f$ the number of occupied qubits strictly between the two endpoints.
    
    For gate $j$ let $T_j$ be its sector matrix at angle $\pi/4$ with each entry squared. Set $T_n=T_{J_n}\cdots T_1$, with the first gate acting first, and $\Delta_n=1-\lvert\lambda_2(T_n)\rvert$, where eigenvalues are ordered by modulus with multiplicity. The lower bound on $L_n$ means that $L_n\ge c\,\Delta_n^{-1}d_{k,n}n$ for some $c>0$ and all sufficiently large $n$.
    
    The Lean target uses the projection onto the span of the two unitary-invariant pairings for the complex Haar moment. Its angle averages use eight equally spaced angles per gate, which exactly integrate all Fourier modes that occur in a single-gate second moment.
