# Proof status

This page is the canonical "what's proven / what's open" status for
Ephapax's mechanical formalisation. Updated 2026-05-20.

For per-case detail on the open work, see
[formal/PRESERVATION-HANDOFF.md](https://github.com/hyperpolymath/ephapax/blob/main/formal/PRESERVATION-HANDOFF.md)
and
[PROOF-NEEDS.md](https://github.com/hyperpolymath/ephapax/blob/main/PROOF-NEEDS.md).

---

## Coq (`formal/Semantics.v` + `formal/Typing.v` + `formal/Syntax.v`)

The Coq side has a small-step substitution-based calculus over the
Tofte-Talpin region-linear type system. Substitution-based (not
environment-based) since a 2026-03-28 rewrite that eliminated an
environment-leaking bug.

### Closed (Qed)

| Lemma / theorem | Where | What it says |
|---|---|---|
| `values_dont_step` | Semantics.v:268 | Values are normal forms. |
| `mem_free_region_clears` | :283 | Region exit drops the whole region. |
| `no_leaks_gen` | :339 | Generalised no-leaks induction. |
| `no_leaks` | :374 | **Soundness headline** — every linear resource freed at region exit. |
| `flags_only_increase` | :407 | Consumption flags are monotone. |
| `ctx_mark_used_*` (5 lemmas) | :455–:707 | Context-marking technology. |
| `typing_preserves_bindings` | :485 | Typing preserves binding shape. |
| `canonical_{bool, fun, prod, sum, string}` | :523–:550 | Canonical-forms lemma per type. |
| `consumption_chain` | :783 | Consumption flag propagation. |
| `typing_preserves_types_agree` | :841 | Types-agree preservation. |
| `borrow_preserves_ctx` | :905 | Borrows don't consume. |
| `stringlen_preserves_ctx` | :910 | StringLen via borrow. |
| `type_determinacy` | :919 | Typing is functional. |
| `no_consumption_at_true_linear` | :990 | Linear-flag invariant. |
| `region_env_perm_typing` | :2960 | Region-env permutation preserves typing. |
| `region_add_typing` | :3042 | Adding a region preserves typing. |
| `region_shrink_preserves_typing` | :3107 | Shrinking a region preserves typing of value-form bodies. |
| `subst_typing_gen` | :2592 | Substitution lemma (general form). |
| `subst_preserves_typing` | :2808 | **Headline substitution lemma** — used by preservation's beta-reduction cases. |

(+ ~50 supporting lemmas — see `formal/Semantics.v`.)

### Admitted

| Theorem | Where | What's open |
|---|---|---|
| `preservation` | Semantics.v:3207 | **22 open goals** as of 2026-05-20 — see below. |

### The preservation reduction story

The theorem `preservation` has had three substantial reduction passes
in May 2026:

#### Start: 910 open goals

The original `induction Hstep; intros G0 T0 G0' Htype; inversion
Htype; subst; ...` produced the full 35 × 26 = 910 cross-case
combinatorial. `induction Hstep` did not substitute the outer
expression slot `e` to the constructor's form, so `inversion Htype`
produced **all 26 typing arms per step rule** instead of just the
diagonal. Cross-cases (e.g. `S_StringNew` step + `T_Unit` typing)
had no discriminating equation in scope, so `try solve [exfalso;
discriminate | exfalso; congruence]` couldn't fire on any of them.

An earlier in-file comment claimed preservation was Qed-closed on
2026-04-27. That claim was unsubstantiated; `coqc` 8.18.0 rejected
the proof script. PR
[#92](https://github.com/hyperpolymath/ephapax/pull/92) corrected
the status with `Admitted.` and honest framing.

#### 910 → 29 via remember-cfg (PR [#102](https://github.com/hyperpolymath/ephapax/pull/102))

The standard preservation pattern — `remember (mu, R, e) as cfg
eqn:Hcfg` + symmetric for `cfg'`, then `inversion Hcfg; subst;
inversion Hcfg'; subst;` inside each case — substitutes the
constructor's "from"/"to" expression into `e`/`e'` and discriminates
the cross-cases. **97% reduction.**

#### 29 → 22 via universal-IH revert (PR [#106](https://github.com/hyperpolymath/ephapax/pull/106))

The `remember (mu, R, e) as cfg` baked the OUTER cfg equation into
every child IH, making the IHs unusable for congruence cases:

```coq
IHHstep : (mu_inner, R_inner, e_inner) = (mu, R, EOuter ...) -> ...
```

— inconsistent in general (`e_inner` is not the outer compound).
Fix: `revert mu R e mu' R' e' Hcfg Hcfg'` before `induction Hstep`.
Each case's IH now carries clean universal quantification over the
inner step's config:

```coq
IHHstep : forall mu R e mu' R' e',
            (?mu_in, ?R_in, ?e_in) = (mu, R, e) ->
            (?mu_out, ?R_out, ?e_out) = (mu', R', e') ->
            forall G T G', R; G |- e : T -| G' ->
                           exists G_out, R'; G |- e' : T -| G_out
```

Plus a targeted T_Loc inversion tactic for the `S_StringConcat`
axiom case (sibling typing's T_Loc inversion derives `r = r0`,
unblocking the result type). Closes 7 goals; 22 remain.

#### 22 → 0 (open — multi-day work)

The remaining 22 goals need three pieces of metatheoretic
infrastructure:

1. **Region-invariance lemma** for non-region step constructors —
   ~10 goals. Statement (roughly): for every step constructor that
   isn't `S_Region_Enter` / `S_Region_Exit` / `S_Region_Step`, the
   region environment is preserved (`R = R'`). Applied in
   congruence cases to transfer sibling typing premises from `R`
   to `R'`.

2. **Linearity-context preservation lemma** — ~8 goals. For
   `S_X_Step1` / `S_X_Step2` congruence cases, the IH yields the
   stepped subexpression typed at a new linearity context
   `G_inner`; the sibling premise needs to be typed at `G_inner`
   too. Requires a "step preserves linearity tracking on siblings"
   lemma — substantial.

3. **`EBorrow` inversion for `S_StringLen_Step`** — ~2 goals. The
   typing premise wraps `EBorrow e`, not `e` directly; needs an
   extra inversion step before IH application.

4. **`S_Region_Step + T_Region_Active`** — ~2 goals. The documented
   language-design blocker. Needs a region-env *weakening* lemma
   for non-values:
   ```
   ∀ R e G G' T r, R; G |- e : T -| G' →
                    ¬ In r R →
                    is_value e = false →
                    (r :: R); G |- e : T -| G'
   ```
   The "not a value" precondition is delicate — naive weakening is
   unsound for `EBorrow` and friends. Probably 50–150 LOC by itself.

Per `formal/PRESERVATION-HANDOFF.md`, this is **1–2 days of tactic
work** for items 1–3 plus a separate ~50–150 LOC lemma for item 4.

---

## Idris2 frontend (`idris2/src/Ephapax/`)

The Idris2-side of the two-phase compiler pipeline: parser,
typechecker, IR codec. All 9 files compile under `%default total` or
`%default covering`. Zero `assert_total`, zero `believe_me`, zero
`assert_smaller` introduced anywhere in the frontend.

### Outcome of the 2026-05-20 totality campaign

| File | Default | Lemma-class status |
|---|---|---|
| `IR/SExpr.idr` | `%default total` | Fueled mutual parser; fuel = `length input`. |
| `Parse/Stream.idr` | `%default total` | Fueled `remaining/build`; fuel = `s.len - s.index`. |
| `Parse/Util.idr` | `%default total` | Fueled `many` + `sepBy.sepTail`. |
| `Parse/Lexer.idr` | `%default total` | Fueled `lex.go` across 57 recursive call sites. |
| `IR/AST.idr` | `%default total` + 6 `covering` | Show/Eq instances hit the showPrec/(/=) interface-dispatch loop. |
| `IR/Decode.idr` | `%default total` + 7 `covering` | `encodeExpr` / `decodeExpr` recurse through `map` / `traverse` on `List Expr` — SCT can't trace it. |
| `Affine/Typecheck.idr` | `%default total` | Provably total; required incidental baseline-rot layout fix. |
| `Parse/Parser.idr` | `%default covering` | LL(k) recursive descent through ~30 mutually-recursive Stream-indexed parsers; fueling deferred. |
| `Affine/Emit.idr` | `%default total` + 1 `covering` | One-line `encode` wrapper; covering inherits from `Decode.encode`. |

**Lemma upgrade**: 80+ atomic functions are now provably total
that were previously implicitly partial (atomic encode/decode
helpers, all atomic Eq/Show instances, `isLinear`, the entire
`check` typechecker function).

**Retained escapes**: 14 `covering` markers total. Each one
corresponds to a documented Idris2 0.8.0 SCT limit:
- showPrec / (/=) interface-dispatch loop (6 markers in AST)
- `map` / `traverse` through recursive types (7 markers in Decode)
- 1-line `encode` wrapper inherits from Decode (1 marker in Emit)

These are strictly stronger than the previous `%default partial`:
`covering` asserts exhaustive pattern matching has been verified;
only termination is deferred.

**PRs**: [#89](https://github.com/hyperpolymath/ephapax/pull/89)
(SExpr), [#90](https://github.com/hyperpolymath/ephapax/pull/90)
(Stream), [#91](https://github.com/hyperpolymath/ephapax/pull/91)
(Util), [#93](https://github.com/hyperpolymath/ephapax/pull/93)
(Lexer), [#94](https://github.com/hyperpolymath/ephapax/pull/94)
(AST), [#96](https://github.com/hyperpolymath/ephapax/pull/96)
(Decode), [#97](https://github.com/hyperpolymath/ephapax/pull/97)
(Typecheck), [#99](https://github.com/hyperpolymath/ephapax/pull/99)
(Parser), [#100](https://github.com/hyperpolymath/ephapax/pull/100)
(Emit) — all merged 2026-05-20.

---

## Idris2 region-linearity (`src/formal/`)

Separate Idris2 development proving structural properties of the
region-linear calculus.

| Theorem | Where | Status |
|---|---|---|
| `noEscapeTheorem` | `Ephapax/Formal/RegionLinear.idr:129` | ✅ Complete, zero unsafe |
| `regionSafetyExtract` | `Ephapax/Formal/RegionLinear.idr:139` | ✅ Complete, zero unsafe |
| `noGCExtract` | `Ephapax/Formal/RegionLinear.idr:151` | ✅ Complete, zero unsafe |
| `orthogonalityLemma` | `Ephapax/Formal/RegionLinear.idr:164` | ✅ Complete, zero unsafe |
| `splitLinearCoverage` | `Ephapax/Formal/Qualifier.idr:213` | ✅ Complete (PR [#85](https://github.com/hyperpolymath/ephapax/pull/85), 2026-05-19) — generalises `nonDiminishment` from head-position to all linear bindings |

All five with **zero `believe_me`, zero postulates**, under
`%default total`.

---

## How to verify locally

### Coq

```bash
cd formal
coqc -Q . Ephapax Syntax.v
coqc -Q . Ephapax Typing.v
coqc -Q . Ephapax Semantics.v   # ~1 minute, builds with Admitted
```

Or via the project's Just recipe:

```bash
just proofs
```

### Idris2 frontend

```bash
cd idris2/src
IDRIS2_PREFIX=/path/to/idris2-0.8.0 idris2 --check Main.idr   # builds 11/11 modules
```

The `IDRIS2_PREFIX` is required because the asdf install of Idris2
0.8.0 has no compiled TTCs for `base`. The `tools/provers` install
does.

### Idris2 region-linearity

```bash
cd src/formal
idris2 --build ephapax-formal.ipkg
```

---

_Last updated: 2026-05-20 evening (after PR #106 filed)._
