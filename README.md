# Strict bound at incomparable endpoints

## Original statement

If $x$ and $y$ are incomparable, then $R(P;x,y)>n/(2(n-1))$ and $r(P;x,y)>1/2$.

## Source or original work

Vignali gives this result in the discussion of incomparable pairs. Swee Hong Chan and Igor Pak had posed the earlier general endpoint problem.

## Definitions and assumptions

Let $e(S)$ count linear extensions of a finite poset $S$, with $e(\varnothing)=1$. Let $n=|P|\ge 2$ and let $x,y$ be distinct, respectively minimal and maximal in $P$. All deletions are induced orders. Put $R(P;x,y)=e(P)e(P-x-y)/(e(P-x)e(P-y))$ and $r(P;x,y)=(n-1)R(P;x,y)/n$. Suppress $x,y$ when fixed.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 6. Incomparable pairs

https://hexagonmath.org/pdf/2612.02502v1

Paper 6b2a88bdac4d0d5b30820ede / 6 / incomparable

SHA-256: 638fb331499158b08e8174f7781e6bcc50cba7c244c6ebbe5056516833af34fd

Section 6, Remark 3, page 4, strict lower bound

If x∥y , Step 1 showsR(P ;x,y ) > n
2(n−1).
