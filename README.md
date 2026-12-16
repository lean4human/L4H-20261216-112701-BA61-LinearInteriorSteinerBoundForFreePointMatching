# Linear interior Steiner bound for free point matching

## Original statement

For any two planar sets in general position of size $n$ with equal hull sizes, compatible triangulations exist after adding the same number $k$ of points to each set, with $k \leq Cn$ for an absolute constant $C$. All new points lie strictly inside their respective original convex hulls and both augmented sets are in general position.

## Source or original work

The Open Problems Project credits Oswin Aichholzer, Franz Aurenhammer, Ferran Hurtado and Hannes Krasser with this result.

## Definitions and assumptions

Both original sets and both augmented sets are in general position. Each original set has at least three points. The new points are distinct and strictly inside the original hull. The bijection may match original points to added points.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Compatible Triangulations

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000038

File SHA-256: 6e40c705ae8840e359738a67f7010b9987e594b737b0a3529c6f3132671034b9

Problem 38, Partial and Related Results, linear Steiner bound

Without a fixed bijection, compatible triangulations can always be
achieved by adding at most a linear number of Steiner
points~\cite{aahk-tct-02}, improved to at most $n/10 + 3$ Steiner points
by Danciger, Devadoss, and Sheehy~\cite{dds-ctpp-06}.
