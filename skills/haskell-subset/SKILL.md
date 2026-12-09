use "Language NoImplicitPrelude" -- every import is explicit
use "Language OverloadedStrings" -- this is a proper Unicode
use "Language GADT" -- this is well-typed/generalized ("indexed") sums-of-products

The cleanest common core is intuitionistic logic ↔ simply typed λ-calculus ↔ Cartesian closed categories.

Every finite terminating evaluation has an acyclic dependency graph. Then products, coproducts and exponentials give the basic ways of wiring that graph.

Type checking proves the propositions encoded by the type system, not arbitrary semantic correctness of the program.

A sum-of-products is the basis of generalized Abstract Data Type (can be a one-branch sum and just product of size one).

you can start with:

$$ \boxed{ \text{What are the values?} } $$

then:

$$ \boxed{ \text{Which values coexist?}\quad(\times) } $$ $$ \boxed{ \text{Which values are alternatives?}\quad(+) } $$ $$ \boxed{ \text{Which values transform into which?}\quad(\to) } $$

and finally:

$$ \boxed{ \text{Which compositions are canonical, and what laws prove them?} } $$

That is the genuinely useful core of the Set → Types → Haskell → Category theory correspondence.

And your DAG observation can be sharpened to:

$$ \boxed{ \text{typed computation} = \text{primitive morphisms wired by algebraic structure} } $$

with \(+\), \(\times\), and \(\to\) providing the fundamental choice, conjunction, and computation constructors, while universal properties provide the mathematics for proving that the resulting wiring has exactly the intended shape.

Do not invent abstractions first and then force the domain into them. Derive the abstractions from the algebraic structure already present in the domain.

Ask:

What must coexist? → Product
What are alternatives? → Coproduct
What is a transformation?→ Exponential / morphism
What composes? → Composition
What is preserved? → Functor
What transforms uniformly?→ Natural transformation
What is canonical? → Universal property
What is equivalent? → Isomorphism

Then the implementation follows.
