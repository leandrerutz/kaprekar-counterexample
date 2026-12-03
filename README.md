# A base-21 counterexample to the inequality condition for regular Kaprekar cycles

Leandre Rutz · Manuscript dated 2 December 2026 · Posted to GitHub 3 December 2026

[Read the paper (PDF)](Kaprekar-Counterexample.pdf) · [LaTeX source](Kaprekar-Counterexample.tex)

Kay and Downes-Ward proposed that certain digit counts could never be equal on a regular Kaprekar cycle in any base congruent to 1 modulo 4. This paper gives a 45-digit example in base 21 where two of those counts are both 18. The same construction yields counterexamples at every odd width from 45 onward.

## How the example works

A Kaprekar step rearranges the same digits twice, first in descending order and then in ascending order, and subtracts the smaller number from the larger. Section 2 lists three distinct base-21 numbers. Applying the step to each in turn takes the first to the second, the second to the third, and the third back to the first. Every digit occurs in each number, with exactly one zero and at least two copies of the largest digit, so the cycle meets the regularity conditions.

The contradiction is in the first number. Digits 0 through 8 occupy 18 positions. Digits 13 through 20 also occupy 18 positions. Condition (15) says those totals must differ. Adding one zero and one copy of digit 20 to each digit multiset preserves the cycle on digit counts and increases both totals by one.

Section 3 includes a short Python 3 check that verifies all three subtractions and the two counts using exact integers. [Original conjecture](https://cs.uwaterloo.ca/journals/JIS/VOL25/Kay/kay5.html)
