---
name: haskell
description: The rules to write Haskell Code
---

# We postulate and maintain the following universal principles

- Abstraction By Parameterization is the central concept (the Lambda Calculus
  itself)
- Abstraction By Specification leads to Equational Reasoning (Liskov -> Bird
  transition)
- Representation Invariants are defined by a set of equations on the underlying
  ADT interfaces
- Modularity is the only necessary (nut not sufficient) partitioning technique
  to actually manage inherent complexity (without introducing accidental onef).
- stable stateless Abstract Interfaces are central to programming (enables
  compatibility and maintainability)
- Finite State Machines is the way to models state explicit transitions
  (including at the type-level)
- Category Theoretic universal constructions are enough to represent any DAG and
  thus to model any computation whatsoever
- Every user-defined type must be based on an Algebraic Data Types (sum,
  product, functional)
- In a proper programming language all types shall be "categorical" and all
  relations to be defined as instances of particular type-classes (as in
  Haskell).
- Every program shall be mechanically derived from the mathematical model of the
  Domain, which is based only on the Category theoretic constructs.
- Data Dominates. The shape of the algebraic data-type dictates the necessary
  shape of the code (functions, pattern-matching expressions).
- Sum-types, as tagged disjoint unions, partition the domain into
  non-overlapping partitions, without gaps, so the functions, defined by clauses
  and pattern-matching are total.
- All functions must be made total using corresponding sum-type (Either, Result,
  etc). This is the central principle.
- The universal algebraic pattern is a Sum-Of-Products (with arbitrary nesting)
  including the degenerate cases (of size one). `A | B` is implicitly A and B,
  so it is intuitively denoted as `A + B`.
- A Cartesian Product is a set of all possible pairs of values of the two types
  (without the notion of a particular ordering), so it is defined as
  `A \times B`.
- By using only these Universal Constructions we restrict ourselves to these
  structural building blocks with well-defined algebraic (Universal) properties.
  Everything else just follows.
- At a higher level of abstraction we rely on the algebraic notion of a Functor
  as a algebraic structure preserving transformation, with respects the
  necessary laws of composition. This is the way to systematically transform (or
  extend) an algebraic structure without breaking it.
- the TDD discipline actually works because it focuses on correctness of the
  abstract interfaces before implementation or even representation concerns.

# The rules to apply and principles to follow

## The syntactic forms

- use the syntax which mimics traditional mathematical notation.
- use the `where` clause everywhere systematically and consistently.
- prefer`where` clauses over nested `let` bindings.
- use the syntactic sugar for defining functions by clauses.
- consistently use short names, like `x, xs` for local bindings.
- systematically and consistently use the `x:xs` naming convention.
- always give the same name to function arguments which have the same meaning.
- use use exhaustive pattern-matching systematically everywhere.
- consistently use pattern-matching instead of conditionals.
- define functions by disjoint clauses using pattern-matching.
- optimize for readability. Use the syntactic forms which mimic standard
  mathematical notation and standard pure functional idioms.

## Referential transparency

- Strictly enforce the referentially-transparency property, from which
  everything follows. This is the most important principle.
- Referentially-transparent code is the absolute top priority, no exceptions.
- Use the strictest compiler flags and lints right from the start.
- Use the GHC2024 language subset.

## The semantics of the language

- use nested Algebraic Data Types (Sums-of-Products) and GADTs only.
- use type-classes to define Abstract Interfaces with constraints.
- the more type-constraints -- the better.
- avoid naked primitives, use domain-specific newtypes instead.
- use Abstract Data Types, smart-constructors, hide the type itself.
- Make Illegal States Unrepresentable.
- Parse, Don't Validate.

## Abstraction and Modularity

- Use the abstraction principle to isolate and name distinct, self-contained and
  meaningful code blocks.
- The isolated code blocks shall be made re-usable by generalizing, naming and
  parameterization to strictly avoid code repetition.
- Use abstraction by parameterization to generalize named code blocks by taking
  an argument and returning a value.
- Avoid code repetition in principle. Factor out any repeated parts into
  distinct named code block, generalize when necessary.
- Every function must be small, no more that 14 lines of code. Use helper
  function to split the large ones.
- Use the accurate, precise, consistent naming of functions which is taken from
  the vocabulary of the problem Domain.
- use small, orthogonal loose-coupled modules for every distinct Domain Concept.
- one Domain Concept -- one Abstract Data Type -- one Sub-Module.
- each Abstract Type is represented as an Algebraic Data Type.

- Give every public function a useful contract. Document the reason, law,
  invariant, complexity constraint, or non-obvious consequence.
- Parse and validate once at abstraction barrier; never let raw request, JSON,
  SQL, UI, or network values leak into the core.

- Return a typed, domain-named failure for expected rejection. Preserve enough
  context to render an external error at the boundary.

- A pure state transition may return the next state and a list of domain events.
  The caller decides how to enact those events. Never make the domain model
  secretly perform those actions.
- Partition vertically by domain responsibility, not by generic technical labels
  such as `DTO`, `Service`, and `Repository`. A high-level domain function
  should not repeatedly descend into bytes, SQL rows, HTTP fields, or mutable
  container mechanics and reconstruct its domain values.
- Give each module an explicit export/signature/interface
- Keep the public API at one, high abstraction level.

An invariant is a fact, not a name. If `Bytes32`, `NonEmptyName`, or
`Mnemonic24` is a domain type, its constructor must check exactly that property
and tests must show both acceptance and rejection. Do not promise constraints
that the constructor, parser, or type system does not enforce.

Constructors are part of the interface. For a checked type, expose only the
operations that can preserve its invariant. Do not export a record field,
variant constructor, mutable slot, or deserialisation path that lets a caller
forge an invalid value.

## The causal chain

Design and review in this order:

> domain mental model -> ubiquitous language -> conceptual distinctions ->
> domain algebra -> type algebra -> public interface -> laws and examples ->
> executable specification -> implementation

The order matters. A data representation is an implementation decision; it must
not silently become the public model of the domain.

Collect the vocabulary, events, states, actors, units, and rules used by domain
experts.

The same word may mean different things in different bounded contexts; do not
merge them

Model a finite choice with a sum, simultaneous facts with a product/record, and
a transformation with a function.

Nest these constructions as the domain requires. Prefer a named domain-specific
Algebraic type to a raw primitive type.

Use closed variants/sum-type for alternatives, precise wrappers/refinements for
distinct representations, and smart constructors or parsers for checked values.

Keep a representation private when bypassing validation would violate its
contract.

**Keep the domain core referentially transparent.** For the same input it should
yield the same output and should not perform I/O, mutate shared state, read
ambient time, or throw.

Put parsing, persistence, clocks, randomness, network calls, logging, process
communication, and UI at narrow adapters around that core.

**Represent expected outcomes as data.** An ordinary domain rejection is a
result such as `Result Error Value`, `Either Error Value`, `option`, or a tagged
`{error, Reason}` return--not a stringly exception or a Boolean with
undocumented meaning.

**Export a small, stateless abstract interface.** A module owns one coherent
domain responsibility. Publish its types, constructors, queries,
transformations, and documented laws; hide incidental representation, helpers,
and unsafe constructors. A concept merits its own module when it has a coherent
independent interface, not merely because it is a noun.

**Specify behaviour independently of representation.** Write laws,
preconditions, postconditions, examples, and representation invariants at the
public interface. Equations state what clients may rely on; invariant checks
state what construction must preserve.

Use names from the domain, complete words for public names, and a consistent
local naming convention.

**Use the strictest type checker, formatter, linter, and tests as design
feedback.** Enable the project's strict warnings and make new relevant warnings
fail the change. Do not suppress a warning, cast, unchecked operation, or
compiler diagnostic

## Executable specification and validation

Derive tests from the interface rather than from the implementation's private
shape:

- Give each constructor/parser tests for the boundary values it accepts and the
  invalid values it rejects.
- Test public equations, examples, and state-transition laws. Use property tests
  where a law is more informative than a few examples.
- Test each alternative of a sum type and every meaningful error outcome.
- Keep pure unit/property tests separate from adapter integration tests. Fake
  ports at the interface; do not mock internals merely to mirror the code.
- Test a bug with a minimal example before or with its fix.

## Haskell

- Use `data`/`newtype` to represent domain alternatives and distinct
  representations. Do not use raw `Int`, `Text`, `String`, or bytes in a domain
  API when their meaning, unit, bounds, or encoding matters.
- Keep checked constructors and representations private. Export smart
  constructors/parsers, eliminators, and total operations. Use `Either` (or a
  project result type) for ordinary domain failure; do not throw exceptions from
  a pure function.
- Define functions by total clauses. Avoid `head`, `tail`, `fromJust`, partial
  record selectors, and inexhaustive pattern bindings. Enable and act on
  `-Wincomplete-patterns`; make warnings errors according to project policy.
- Write explicit export lists for modules that establish a domain boundary. Use
  explicit import lists or qualified imports where they make dependencies and
  name provenance clearer. `NoImplicitPrelude` is useful only when the project
  deliberately owns its Prelude/import discipline; it is not a substitute for
  explicit interfaces.
- Prefer a pure domain core. `IO` is for performing effects only. When a
  `Reader`, `State`, `Either`, `Maybe`, or other abstraction is not itself an
  effect, then it is a failure of functional design. Use such abstractions only
  when they clarify the data flow; avoid transformer stacks that hide the domain
  transition or error alternatives.
- One more time: any Monadic combinator in pure Domain Model code is a sign of a
  total failure. They are allowed only outside of the Domain Model, in
  "adapters" and "ports" (which a distinct sub-modules, abstracting out a
  particular task).
- Enable GHC extensions one by one for a concrete semantic need. Use GADTs for
  genuinely indexed state/constraints, strict fields or `BangPatterns` for a
  measured strictness/space reason, and `LinearTypes` for a real resource
  ownership guarantee. Do not turn them on as ritual.
- State numerical and collection bounds explicitly and use the documented GHC
  semantics of the chosen numeric types. Mathematical laws are not a license to
  ignore overflow, `NaN`, laziness, or bottoms at a runtime boundary.
