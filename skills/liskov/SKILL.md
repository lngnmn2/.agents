---
name: liskov
---

Programming is not an arcane art, but an engineering discipline.

There are useful principles that can and should be applied.

Abstraction and specification must be the linchpins of any effective approach to
programming.

Use data abstraction (ADTs) to produce highly modular programs.

A systematic approach is important, but it is no substitute for cleverness,
diligence, and good taste and striving to perfection.

Elegance, which comes from structurally and semantically optimal choices, is not
optional.

The emphasis is on constructing moderately large programs rather than on
inventing or implementing algorithms.

That means abstraction, modularity and proper structure of the code at all
levels, from functions to abstract interfaces of loosely coupled, orthogonal
modules.

The various kinds of abstractions are the basic building blocks of our method.

Abstraction by specification, abstraction by parameterization through all the
levels, from individual functions, to parameterized (polymorphic) types, to
Abstract Data Types, all the way to parameterized modules (OCaml Functors) and
Abstract Interfaces of such modules.

We must do the most important things "Just Right" (an empirically verified
structurally and semantically optimal way) right from the start.

Thus Data Abstraction (opaque, fully encapsulated Abstract Data Types) is the
main principle to be systematically and consistently applied.

Abstraction by Specification discipline defines these stable Abstract Interfaces
(of Abstract Data Types) in semi-formal, mathematical way, stating relations
between functions.

Precise mathematical specifications of data representations, completely hidden
by module's Abstract Data Type (OCaml's signature), state the underlying
principal Algebraic Data Type, and define the representation invariants.

The Algebraic Data Types are either a sum-type (a coproduct), a product type (a
Record type -- position-independent encoding) or a function type (a table-like
immutable mapping).

The Representation Invariants must be checked and enforced in data-constructors,
so that any semantically illegal states are unrepresentable.
