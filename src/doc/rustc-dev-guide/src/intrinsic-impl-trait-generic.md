# Experimental design: impl Trait generic arguments for intrinsics

> Status: design sketch only. The companion patch sketch is illustrative and is not expected to compile unchanged.
>
> Base: 143bfab4aedf6c025c0becfe9fb73f928b2c56f9 (the fork's main branch when this branch was created).

## Goal

Allow a specifically marked intrinsic to receive a trait as a generic argument:

~~~rust
#![feature(rustc_attrs, intrinsic_trait_args)]

trait MyTrait {
    // Returning Self makes this trait non-dyn-compatible.
    fn make(&self) -> Self;
}

#[rustc_intrinsic]
#[rustc_intrinsic_trait_arg(T)]
#[rustc_comptime]
pub const fn myfn<T>() -> &'static str;

const NAME: &str = myfn::<impl MyTrait>();
~~~

The important property is that impl MyTrait is a trait token, not an opaque type with a hidden implementation type. The compiler must not infer, register, normalize, or lay out a hidden type for this argument. MyTrait does not need to be dyn-compatible because no trait object or vtable is formed.

## Recommended semantic model

Treat the argument as a new kind of generic argument, rather than as a new kind of Rust type:

- HIR: GenericArg::TraitToken(GenericBounds<'hir>).
- ty: GenericArgKind::TraitToken(I::BoundExistentialPredicates).
- Generic parameter definitions: GenericParamDefKind::TraitToken.
- The attribute #[rustc_intrinsic_trait_arg(T)] on the intrinsic declaration marks T as a trait-token parameter.

This is safer than putting a token inside Ty. A GenericArgKind::TraitToken cannot accidentally be used as a value type, passed to layout, or returned from the function. The price is more exhaustive-match plumbing through generic arguments, folders, visitors, encoding, and monomorphization.

For the first prototype, restrict the token to one non-auto trait bound. Later versions can store a principal trait plus auto-trait and projection predicates in BoundExistentialPredicates.

## Why the existing representations do not fit

| Existing representation | Why it is the wrong tool |
| --- | --- |
| Alias(Opaque) | Requires an opaque DefId and eventually a hidden type and defining use. That is the population this design is intended to avoid. |
| Param or Infer | Represents a universal type or an inference variable. It requires inference and does not itself identify the requested trait. |
| TraitAscription | Lowers to an inference variable plus registered obligations. It is useful for type inference, but it still populates a type. |
| Dynamic | Represents a real trait object with object-safety, metadata, layout, and vtable rules. It is particularly wrong for non-dyn-compatible traits. |
| A proc-macro attribute | Can rewrite syntax, but cannot change rustc's GenericArgKind, Instance args, or CTFE intrinsic dispatch. |

## Surface rules

1. The syntax is accepted only in the final path segment of a direct call or qualified path, initially only in a turbofish.
2. The corresponding parameter must be marked with #[rustc_intrinsic_trait_arg(T)] on a function that also has #[rustc_intrinsic].
3. A trait-token parameter accepts impl Trait syntax, not an ordinary type argument. An ordinary type parameter rejects impl Trait syntax as it does today.
4. Initially allow exactly one trait bound. Reject multiple principals, auto traits, lifetime bounds, ?Trait, precise capturing, and associated bindings with dedicated diagnostics before adding support for them.
5. The token parameter cannot appear in the function's inputs, output, where clauses, const arguments, or nested generic arguments. It exists only to be inspected by the intrinsic implementation.
6. The feature gate intrinsic_trait_args controls the syntax. The rustc_intrinsic_trait_arg attribute controls the semantics on the declaration.

Putting the opt-in on the declaration is important. A call-site attribute would be too late: generics_of, generic-argument counting, Instance construction, and monomorphization all need to know the parameter kind before the call is checked.

## Lowering pipeline

### 1. Parsing

No new parser production should be needed for the initial syntax. The AST already has TyKind::ImplTrait, and generic arguments already accept type syntax. The current rejection happens during AST lowering when expression paths use ImplTraitContext::Disallowed.

### 2. AST lowering

Add an ImplTraitContext::IntrinsicTraitToken mode, enabled by intrinsic_trait_args. In lower_generic_arg, intercept TyKind::ImplTrait before the ordinary lower_ty_alloc path and produce HIR GenericArg::TraitToken with the lowered bounds.

Expression-path lowering can provisionally accept this mode under the feature gate. It should not need to query the callee's attributes during AST lowering, which avoids query-cycle risks. The later HIR generic-argument lowering checks the resolved parameter kind and rejects misuse by ordinary functions.

Do not enable this mode for nested path segments, type aliases, return types, or arbitrary type positions.

### 3. Declaration collection

Parse #[rustc_intrinsic_trait_arg(T)] as an internal function attribute. During generics_of collection, reinterpret the named type parameter as GenericParamDefKind::TraitToken and validate that:

- the function is an intrinsic;
- the named parameter exists and is unique;
- the parameter is not used as a real type in the signature;
- the attribute is not duplicated or applied to lifetime/const parameters.

If parsed attributes are not available early enough for generics_of, read the raw internal attribute there and leave full validation to a later attribute-checking pass. This ordering needs to be resolved in the real patch.

### 4. HIR-to-ty generic-argument lowering

Extend lower_generic_args and its provided_kind logic with explicit matches for the new parameter and argument kinds:

- TraitToken parameter + TraitToken argument: lower the trait bounds into BoundExistentialPredicates.
- TraitToken parameter + Type argument: emit a kind-mismatch diagnostic.
- Type parameter + TraitToken argument: emit a diagnostic saying the callee does not accept intrinsic trait arguments.

Factor the useful part of lower_trait_object_ty into a helper that lowers bounds and erases their temporary Self type. Do not call the dyn-compatibility checks and do not construct TyKind::Dynamic. The resulting predicates must not contain trait_object_dummy_self; initially restricting the syntax to one plain trait bound avoids the known associated-const/dummy-Self complications.

### 5. Instance and backend handling

Instance args can carry GenericArgKind::TraitToken without any hidden type. Every consumer that currently assumes every non-lifetime argument is a type or const must be audited. Unsupported consumers should emit a normal diagnostic rather than panic.

For the first version, allow token args only in CTFE intrinsic dispatch. Runtime codegen, layout, variance, outlives, and trait solving should reject them unless and until they gain explicit semantics.

### 6. CTFE intrinsic dispatch

The intrinsic reads the token directly from instance.args. It does not call type_at, layout_of, type_of on an opaque DefId, or hidden-type inference.

Sketch:

~~~rust
sym::myfn => {
    let arg = instance.args.get(0).expect("validated arg count");
    let ty::GenericArgKind::TraitToken(predicates) = arg.kind() else {
        throw_inval!(TooGeneric);
    };
    let principal = predicates.principal().expect("validated single bound");
    let trait_def_id = principal.skip_binder().def_id;

    // Allocate tcx.def_path_str(trait_def_id) and write it to dest,
    // using the same allocation pattern as alloc_type_name.
}
~~~

A real patch should use a dedicated invalid-program or unsupported-intrinsic error for a missing token rather than reusing TooGeneric, which has retry semantics.

## Escape and soundness rules

The implementation must reject all of these unless explicit semantics are added:

- using the token parameter in the intrinsic's signature or return type;
- nesting impl Trait inside another generic argument;
- storing the token in a type alias, static, const type, or ADT field;
- coercing it to dyn Trait or constructing a vtable;
- asking for its layout, size, alignment, or drop glue;
- using it in trait selection as though it were a Self type;
- allowing a backend to monomorphize a call that has no intrinsic implementation for token args.

These rules are what make a non-dyn-compatible trait safe to name here. The compiler is manipulating a trait reference as data, not pretending that an object of that trait exists.

## Suggested implementation sequence

1. Add the feature gate, attribute parser, diagnostics, and UI tests that reject misuse.
2. Add the HIR and ty generic-argument kinds plus folding, visiting, hashing, and encoding support.
3. Add declaration collection and generic-argument kind checking.
4. Add the bound-lowering helper with Self erasure and no dyn-compatibility check.
5. Add one CTFE-only intrinsic and its positive test.
6. Audit monomorphization and codegen for clean rejection of unsupported token uses.
7. Only then consider multiple bounds, associated bindings, runtime intrinsics, or cross-crate token metadata.

## Tests to add with a real prototype

- Positive CTFE call with a dyn-compatible trait.
- Positive CTFE call with a non-dyn-compatible trait, proving no vtable is required.
- Ordinary function with impl Trait in its turbofish: rejected.
- Intrinsic without rustc_intrinsic_trait_arg: rejected.
- Ordinary type supplied to a trait-token parameter: rejected.
- Token parameter used in the return type: rejected.
- Nested, alias, return-position, and multiple-bound forms: rejected initially.
- Runtime/codegen call without a token-aware backend: clean diagnostic, no ICE.
- Both the current and next trait solvers, plus cross-crate metadata if supported.

## Companion file

See `intrinsic-impl-trait-generic-patch.md` for the file-by-file patch sketch. It is deliberately not a buildable patch.
