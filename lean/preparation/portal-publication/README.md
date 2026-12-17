# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does Antihydra halt on a blank tape?

## Original statement

    Antihydra is the six-state, two-symbol Turing machine below. The two columns give the instructions for the symbol read.
    
    $$
    \begin{array}{c|cc}
    \text{State} & 0 & 1 \\ \hline
    A & \mathtt{1RB} & \mathtt{1RA} \\
    B & \mathtt{0LC} & \mathtt{1LE} \\
    C & \mathtt{1LD} & \mathtt{1LC} \\
    D & \mathtt{1LA} & \mathtt{0LB} \\
    E & \mathtt{1LF} & \mathtt{1RE} \\
    F & \mathtt{---} & \mathtt{0RA} \\
    \end{array}
    $$
    
    Prove that the machine halts or prove that it runs forever.
    
    The bbchallenge Collaboration identifies nonhalting of Antihydra with Conjecture 1.1. In the orbit of $8$ under $H(n)=\lfloor 3n/2\rfloor$, every finite prefix has at most twice as many odd terms as even terms.
    
    This determines the behavior of one machine in the classification for $\mathrm{BB}(6)$. Determining the exact sixth Busy Beaver value requires a halting run that attains the maximum and a matching upper bound for all halting machines in this class.

## Source or original work

    Shawn Ligocki, BB(6) is Hard (Antihydra), 6 July 2024. See also the bbchallenge Collaboration, Determination of the fifth Busy Beaver value, Section 1.2, Conjecture 1.1.

## Definitions and assumptions

    The machine starts in state $A$ with its head at cell $0$ of a tape indexed by $\mathbb{Z}$. Every cell initially contains $0$. Each step reads the current cell. A defined entry specifies the symbol to write in that cell, the direction to move one cell ($L$ or $R$), and the next state, in that order. The entry $\mathtt{---}$ is undefined. An attempt to use it halts the machine immediately and counts as the final step. The only undefined entry occurs in state $F$ when the symbol read is $0$.
