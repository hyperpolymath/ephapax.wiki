<!--
SPDX-License-Identifier: MPL-2.0
Copyright (c) Jonathan D.A. Jewell <j.d.a.jewell@open.ac.uk>
-->
# What can go wrong

**What / why / where.** This page is the catalogue of failure
modes the Ephapax type system catches at compile time. Each
section names a hazard from the broader systems-programming
literature (use-after-free, double-free, resource leak,
escape, unused linear), shows how it manifests in Ephapax, and
points at the conformance test that exercises the corresponding
error path. The error codes are documented in
[`conformance/README.md`][conf-readme]; the conformance suite
lives at [`conformance/`][conformance].

If you want to know *how* the rules work, read
[Linear and affine](Linear-and-affine) and
[Region calculus](Region-calculus). This page is about *what
happens when you break them*.

---

## The five failure modes

| Hazard | Ephapax error | Conformance test |
|---|---|---|
| Linear resource leaked | `E001` — linear variable not consumed | [`linear_not_consumed.eph`][f-not-consumed] |
| Use after consumption (≈ use-after-free) | `E002` — linear variable already consumed | [`linear_used_twice.eph`][f-twice] |
| Region escape (returning past scope exit) | `E003` — value in region escapes to outer scope | [`region_escape.eph`][f-escape] |
| Branch inconsistency | `E004` family — branches consume different linear resources | [`branch_inconsistent.eph`][f-branch] |
| Linear in region not consumed | `E004` — linear variable in region not consumed | [`region_linear_not_consumed.eph`][f-rln] |

Each one is a *compile-time* rejection. There is no
runtime check for any of these — the typechecker either accepts
the program or refuses to produce a WASM module.

---

## E001 — linear resource leaked

A `let!` binding that's never consumed is the most common shape
of a resource leak. The classic case is a database connection
that's opened but never closed:

```ephapax
fn example() -> i32 {
    let! x = 42;
    // x is never used — linear violation
    0
}
```

(from [`linear_not_consumed.eph`][f-not-consumed])

In a language like Rust this would just call `Drop::drop` and
move on; in Ephapax, the `let!` form explicitly opts out of
implicit drop. The typechecker tracks every `let!` binding's
`used: bool` flag (in
[`CtxEntry`][ctx-entry]) and rejects at end of scope if any
remain `false`.

The fix is to consume the binding — either by passing it
somewhere that takes ownership (a `close`, a `commit`, a
`send`), or by changing `let!` to `let` if dropping really is
acceptable.

---

## E002 — use after consumption

The Ephapax analogue of use-after-free. Once a linear binding
has been consumed, referring to it again is rejected:

```ephapax
fn example() -> i32 {
    let! x = 42;
    let a = x;     // first use — consumes x
    let b = x;     // second use — ERROR: x already consumed
    a + b
}
```

(from [`linear_used_twice.eph`][f-twice])

The reason this matters at the level of *real* programs: if `x`
were a file descriptor or a database handle, the first
consumption might `close` it, and the second would be a
use-after-close. Ephapax catches the syntactic shape of the
hazard at compile time — there is no way to reach
`Db.query(closed_conn, ...)` in well-typed code.

Note that *borrows* (`&x`) don't consume: the borrow takes a
non-owning reference and `x` stays usable. See
[Region calculus](Region-calculus) for the borrow rules.

---

## E003 — region escape

The Ephapax analogue of returning a pointer to a stack-allocated
local. When a value's storage lives in region `r`, returning that
value past `r`'s exit would leave a dangling reference:

```ephapax
fn example() -> String {
    region r:
        let s = String.new@r("hello")
        s   // ERROR: s is allocated in r, cannot be returned
}
```

(from [`region_escape.eph`][f-escape])

The rule, enforced in
[`check_region`][check-region] in
[`ephapax-typing/src/lib.rs`][typing]:

```rust
if body_ty.references_region(name) {
    return Err(self.at(s, TypeError::RegionEscape { region, ty }));
}
```

The body of `region r: ...` may not have a type that mentions
`r`. A plain `i32` (no region annotation) can be returned
freely; a `String@r` cannot.

This is also what the Idris2 [`noEscapeTheorem`][no-escape]
proves *structurally* — at the type level, there is no proof that
a `Scoped r a` is "free of region `r`". The proof and the
typechecker enforce the same fact in different ways. See
[Proof status](Proof-status) for the rest of the Idris2
region-linearity theorems.

---

## E004 — branch inconsistency

A linear discipline has to be *path-sensitive*: at a join point,
both arms have to agree on which linear bindings they consumed.
Otherwise one arm could leak and the other not, and the join
would have no consistent story:

```ephapax
fn example(cond: bool) -> i32 {
    let! x = 42;
    if cond {
        x           // consumes x in true branch
    } else {
        0           // does NOT consume x in false branch — ERROR
    }
}
```

(from [`branch_inconsistent.eph`][f-branch])

In some substructural systems this is handled by *promoting* the
inconsistency to the join — both branches are made to look like
the more-consumed one, with an explicit drop in the
less-consumed one. Ephapax does not auto-promote; the
discrepancy is reported as a type error and the author has to
write the explicit consume themselves. (This is partly because
"explicit consume" usually means "explicit `close`", and silently
inserting one is rarely what the author meant.)

---

## E004 — linear in region not consumed

The interaction of `let!` with regions. A linear binding
allocated inside a region must be consumed *before the region
exits*, not at end-of-function:

```ephapax
fn bad_region() -> i32 {
    region r:
        let! conn = Db.connect@r("postgres://localhost/test")
        // conn is linear but never closed —
        // region exit with unconsumed linear!
        42
}
```

(from [`region_linear_not_consumed.eph`][f-rln])

This is the second of the two rules `check_region` enforces (the
first being no-escape):

```rust
for (var_name, entry) in &self.ctx.vars {
    if entry.region.as_ref() != Some(name) { continue; }
    if entry.demands_consumption() && !entry.used {
        return Err(self.at(s, TypeError::RegionLinearNotConsumed { ... }));
    }
}
```

The hazard this catches: if the region exit bulk-freed `conn`'s
storage, the database server on the other end would never see a
`close()`. The TCP connection would dangle. Ephapax forces
`Db.close(conn)` (or some equivalent owning consumer) to appear
before the region exits.

---

## What this does *not* catch

The type system catches every well-formed shape of these five
failure modes. It does *not* catch:

- **Logic errors that happen to type-check.** A program that
  commits the wrong number to the database is well-typed and
  Ephapax has nothing to say about it.

- **Foreign code.** Ephapax tracks linearity through its own
  bindings. Once a value crosses an `__ffi` boundary, the
  enforcement stops at the boundary — the foreign function is
  trusted to use the value linearly.

- **Termination.** Ephapax does not require all functions to
  terminate. The *Idris2 frontend* is verified total (8/9 files
  `%default total`, 1 file `%default covering`), but that's a
  property of the compiler, not of the language the compiler
  accepts.

- **Information flow.** Ephapax has no labels for secret /
  public data. The `Security: 7` score in
  [`LANGUAGE-COMPARISON.adoc`][lang-comparison] explicitly notes
  this.

- **Concurrency.** Ephapax has no concurrency primitives
  currently (v0.1 era). Data races are not in scope because
  there's nothing to race.

What it *does* catch is the entire compile-time-detectable
substructural-and-region-safety story, mechanically. The
remaining open work on the Coq side (preservation, **12 open /
910 closed**, see [Proof status](Proof-status)) is about closing
the soundness proof for those guarantees, not about adding new
ones.

---

## Cross-references

- [Linear and affine](Linear-and-affine) — the discipline
  whose violations produce `E001` / `E002` / `E004`
- [Region calculus](Region-calculus) — the discipline whose
  violations produce `E003` / `E004`
- [Two-phase compiler](Two-phase-compiler) — where in the
  pipeline each rule fires
- [Proof status](Proof-status) — what's mechanically proven
  about *soundness* of these rejections (i.e. the inverse:
  what the type system *accepts* is actually safe)
- [Glossary](Glossary) — definitions of the underlying terms
- [`conformance/README.md`][conf-readme] — error-code reference

[conformance]: https://github.com/hyperpolymath/ephapax/tree/main/conformance
[conf-readme]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/README.md
[f-not-consumed]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/invalid/linear_not_consumed.eph
[f-twice]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/invalid/linear_used_twice.eph
[f-escape]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/invalid/region_escape.eph
[f-branch]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/invalid/branch_inconsistent.eph
[f-rln]: https://github.com/hyperpolymath/ephapax/blob/main/conformance/invalid/region_linear_not_consumed.eph
[typing]: https://github.com/hyperpolymath/ephapax/blob/main/src/ephapax-typing/src/lib.rs
[ctx-entry]: https://github.com/hyperpolymath/ephapax/blob/main/src/ephapax-typing/src/lib.rs#L134
[check-region]: https://github.com/hyperpolymath/ephapax/blob/main/src/ephapax-typing/src/lib.rs#L1151
[no-escape]: https://github.com/hyperpolymath/ephapax/blob/main/src/formal/Ephapax/Formal/RegionLinear.idr#L129
[lang-comparison]: https://github.com/hyperpolymath/ephapax/blob/main/docs/specs/LANGUAGE-COMPARISON.adoc
