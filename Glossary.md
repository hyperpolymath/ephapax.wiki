<!--
SPDX-License-Identifier: MPL-2.0
Copyright (c) Jonathan D.A. Jewell <j.d.a.jewell@open.ac.uk>
-->
# Glossary

**What / why / where.** Terms a new Ephapax reader hits in the
first thirty minutes, defined in one place. Mostly pulled from
[Linear and affine](Linear-and-affine),
[Region calculus](Region-calculus),
[Two-phase compiler](Two-phase-compiler), and
[Proof status](Proof-status); cross-linked back to those pages.
If a term you want isn't here, the per-topic pages have more
context.

---

## Substructural discipline

### Affine
A discipline where a value may be used *at most once*. Not using
it is fine; using it twice is a type error. Ephapax introduces
an affine binding with `let x = …`. Rust's ownership system is
the most widely-deployed example of an affine discipline. See
[Linear and affine](Linear-and-affine).

### Linear
A discipline where a value must be used *exactly once*. Using
it zero times is a type error (the resource is leaked); using
it twice is a type error (the resource is duplicated). Ephapax
introduces a linear binding with `let! x = …`. Linear Haskell
puts the discipline on function arrows; Ephapax puts it on
binders.

### Dyadic
Ephapax's term for *having both disciplines available per
binder*. The same `i32` value can be bound affinely in one
place (`let`) and linearly in another (`let!`); the choice is
the binder's, not the type's. See
[Linear and affine](Linear-and-affine#why-per-binding-not-per-type).

### Substructural type system
Umbrella term for type systems that restrict structural rules
(weakening, contraction, exchange) on the typing context. Linear
types disable weakening (you can't forget a hypothesis) and
contraction (you can't duplicate one). Affine types disable
contraction only. Ephapax has both, selectable per binder.

### Second-class (binding / value)
A value is "second-class" if it cannot be stored in data
structures, returned from functions, or otherwise persisted past
its introduction scope. Ephapax borrows (`&x`) are
second-class: they can be passed to functions as immediate
arguments, but they cannot be put in a struct field or returned.
The term is from Osvald, Essertel, Wu, Alayón, Rompf — *Gentrification gone too far?* (OOPSLA 2016).

### Borrow
A non-owning reference, written `&x`. The borrow lets a function
inspect `x` without consuming it; `x` remains usable after the
borrow's lifetime. Borrows are second-class: they can't be
stored, can't escape, can't outlive `x`. Used heavily in the
conformance suite — see e.g.
[`region_basic.eph`][valid-region]
where `String.len(&s1)` reads the length without consuming `s1`.

---

## Regions

### Region
A lexical scope plus an allocation arena. Ephapax introduces a
region with `region r:`; allocations inside the body of the
region (`String.new@r(…)`) live in `r`'s arena. When the
region exits, the arena is bulk-freed. See
[Region calculus](Region-calculus).

### Tofte-Talpin region calculus
The original region discipline, due to Mads Tofte and Jean-Pierre
Talpin (*Region-based memory management*, Information and
Computation 1997). Defines the no-escape rule, the
nested-region "outlives" relation, and the bulk-free-at-exit
operational story. MLKit was the first production
implementation; Cyclone and Ephapax are descendants.

### Region escape
The hazard of returning a region-allocated value past the
region's exit. Statically rejected in Ephapax (error `E003`;
see [What can go wrong](What-can-go-wrong#e003-region-escape)).
The Idris2-side theorem [`noEscapeTheorem`][no-escape] proves
that the type-level encoding of region-tagging makes escape
*not expressible*, not merely forbidden.

### Region-env weakening
A metatheoretic lemma: if `R; G |- e : T -| G'` (expression `e`
is well-typed in region environment `R`), is `(r :: R); G |- e :
T -| G'` also derivable (adding a fresh region preserves typing)?
For *value* forms, yes —
[`region_add_typing`][region-add] proves it. For *non-value*
forms, this is the documented open language-design item in
[`PRESERVATION-HANDOFF.md`][handoff]; naive weakening is unsound
for `EBorrow` and the precondition has to be carefully designed.
This is item 4 of the four pieces needed to close the remaining
22 preservation goals — see [Proof status](Proof-status).

### `AllLinearsConsumed`
The rule fired by `check_region` at region exit: every `let!`-
bound variable allocated inside the region must have been
consumed. Without this rule, a region could silently bulk-free
a linear value (e.g. an open database connection), causing the
linear-discipline guarantee to break across the region
boundary. See [Region calculus](Region-calculus#what-a-region-is).

---

## The compiler pipeline

### IR (intermediate representation)
The form of the program *between* the frontend (parsing +
typechecking) and the backend (codegen). Ephapax has one IR,
serialised as S-expressions, defined in
[`Ephapax.IR.AST`][ast]. The IR is the contract between the
Idris2 frontend and the Rust backend. See
[Two-phase compiler](Two-phase-compiler).

### S-expression
The textual representation Ephapax uses for its IR: parenthesised,
prefix-notation symbolic expressions, e.g.
`(let x (lit 42) (var x))`. Parsed by
[`Ephapax.IR.SExpr`][sexpr]. Chosen for simplicity (the parser
fits in one file under `%default total`) and for the natural
mapping to AST nodes.

### WASM (WebAssembly)
Ephapax's primary compile target. Specifically,
`wasm32-unknown-unknown` — no operating system, no JavaScript
host assumed. Codegen lives in [`ephapax-wasm`][wasm-crate],
using the `wasm-encoder` crate. Region exits lower to bulk-free
calls on per-region arenas; there is no allocator runtime in
the produced WASM module.

---

## Idris 2 totality vocabulary

Ephapax's Idris 2 frontend (the parser, typechecker, IR codec
in [`idris2/src/Ephapax/`][idris-tree]) uses Idris's
`%default …` declaration to assert termination guarantees.
Eight of the nine frontend files are `%default total`; one
(`Parse/Parser.idr`) is `%default covering` pending a fuel
refactor. The vocabulary:

### `%default total`
The strongest level. The compiler has proven that every
top-level definition in the module both (a) covers all
constructors of its inputs (no pattern is missing) and (b)
terminates (the size-change termination checker, SCT, can
construct a well-founded ordering). No `assert_total`,
no `believe_me`, no `assert_smaller`.

### `%default covering`
The middle level. Definitions are covering — every constructor
case is handled — but the compiler has not been able to prove
termination. In practice this means the SCT couldn't trace the
recursion, usually because it goes through a record or
parameterised data type. The recursion *may* still terminate;
the language just doesn't know. Ephapax's
[`Parse/Parser.idr`][parser] is in this state pending a manual
fuel refactor (~30 mutually-recursive parser combinators).

### `%default partial`
The weakest level. The compiler has neither covering nor
totality. Pattern matches may be non-exhaustive; recursion may
not terminate. **Zero Ephapax frontend modules are at this
level** as of the 2026-05-20 totality campaign.

### `assert_total` / `believe_me` / `assert_smaller`
Idris 2 escape hatches that bypass the totality checker.
`assert_total` claims a function is total without proof;
`believe_me` is a typed `unsafeCoerce`; `assert_smaller`
claims a recursive call's argument is structurally smaller
without proof. **Ephapax's frontend uses none of these,
anywhere.** Outcome of the 9-PR campaign #89–#100.

---

## Coq metatheory vocabulary

### Preservation
The theorem "if `e` is well-typed and `e` steps to `e'`, then
`e'` is also well-typed". Together with progress, preservation
gives *type soundness* — well-typed programs do not get stuck
on bad operations. Ephapax's preservation is in
[`formal/Semantics.v`][semantics] at line 3207; as of
2026-05-20 it is **12 open / 910 closed** via the two-pass
reduction (PR #102 took it 910→29, PR #106 took it 29→22).
See [Proof status](Proof-status).

### Progress
The companion theorem to preservation: "if `e` is well-typed
and `e` is not a value, then `e` can step". Says well-typed
programs do not get stuck mid-reduction. Holds together with
preservation to give soundness.

### Well-formed CNF (canonical normal form)
A property of typing contexts and region environments: every
linear binding is uniquely accounted for, every region is
fresh, no shadowing. The Coq side maintains this invariant
across reduction via the various `ctx_mark_used_*` lemmas
([`Semantics.v:455–707`][semantics-mark]) and
`typing_preserves_bindings`
([`Semantics.v:485`][semantics-tpb]). See
[Proof status](Proof-status) for the full list of closed
supporting lemmas.

### Substitution lemma
"If `Γ, x:A |- e : B` and `Γ |- v : A`, then `Γ |- e[v/x] :
B`." The lemma that beta-reduction needs to be type-preserving.
Ephapax's version is
[`subst_preserves_typing`][subst] (`Semantics.v:2808`), with
generalised helper [`subst_typing_gen`][subst-gen] at line
2592. Both `Qed.`

### Canonical forms
A family of lemmas of the shape "if `v` is a value of type
`Bool`, then `v = true` or `v = false`". Used by progress
proofs to case-split on the shape of a value of known type.
Ephapax has them for `bool`, `fun`, `prod`, `sum`, `string`
([`Semantics.v:523–550`][canonical]). All `Qed.`

---

## Cross-references

- [Linear and affine](Linear-and-affine) — the dyadic
  discipline
- [Region calculus](Region-calculus) — Tofte-Talpin regions
- [Two-phase compiler](Two-phase-compiler) — frontend +
  backend
- [What can go wrong](What-can-go-wrong) — the failure modes
- [Comparison to other languages](Comparison-to-other-languages)
  — neighbouring languages
- [Proof status](Proof-status) — what's mechanically verified

[ast]: https://github.com/hyperpolymath/ephapax/blob/main/idris2/src/Ephapax/IR/AST.idr
[sexpr]: https://github.com/hyperpolymath/ephapax/blob/main/idris2/src/Ephapax/IR/SExpr.idr
[parser]: https://github.com/hyperpolymath/ephapax/blob/main/idris2/src/Ephapax/Parse/Parser.idr
[idris-tree]: https://github.com/hyperpolymath/ephapax/tree/main/idris2/src/Ephapax
[wasm-crate]: https://github.com/hyperpolymath/ephapax/tree/main/src/ephapax-wasm
[no-escape]: https://github.com/hyperpolymath/ephapax/blob/main/src/formal/Ephapax/Formal/RegionLinear.idr#L129
[region-add]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v#L3042
[handoff]: https://github.com/hyperpolymath/ephapax/blob/main/formal/PRESERVATION-HANDOFF.md
[semantics]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v
[semantics-mark]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v#L455
[semantics-tpb]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v#L485
[subst]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v#L2808
[subst-gen]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v#L2592
[canonical]: https://github.com/hyperpolymath/ephapax/blob/main/formal/Semantics.v#L523
[valid-region]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/valid/region_basic.eph
