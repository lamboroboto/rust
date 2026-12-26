# Patch sketch: intrinsic trait-token generic arguments

> This is an illustrative, non-compiling patch sketch against 143bfab4aedf6c025c0becfe9fb73f928b2c56f9.
> It shows the intended change sites and data flow. It omits most exhaustive-match updates, diagnostics, encoding, and validation required for a real build.

## 1. Feature gate and internal attribute

Files:
- compiler/rustc_feature/src/unstable.rs
- compiler/rustc_span/src/symbol.rs
- compiler/rustc_attr_ir/src/data_structures.rs
- compiler/rustc_attr_parsing/src/attributes/rustc_internal.rs

~~~diff
 # declare_features! {
+    (unstable, intrinsic_trait_args, "intrinsic_trait_args", "1.99.0", None),
 # }

 # symbol.rs, next to rustc_intrinsic:
 +rustc_intrinsic_trait_arg,

 # data_structures.rs:
+RustcIntrinsicTraitArg { param: Symbol },

 # rustc_internal.rs:
+pub(crate) struct RustcIntrinsicTraitArgParser;
+
+impl SingleAttributeParser for RustcIntrinsicTraitArgParser {
+    const PATH: &[Symbol] = &[sym::rustc_intrinsic_trait_arg];
+    const ALLOWED_TARGETS: AllowedTargets<'_> =
+        AllowedTargets::AllowList(&[Allow(Target::Fn)]);
+    const TEMPLATE: AttributeTemplate = template!(List: "T");
+    const STABILITY: AttributeStability = unstable!(rustc_attrs);
+
+    fn convert(cx: &mut AcceptContext<'_, '_>, args: &ArgParser) -> Option<AttributeKind> {
+        // Parse one identifier and produce AttributeKind::RustcIntrinsicTraitArg.
+        // Also require a companion #[rustc_intrinsic] during validation.
+        todo!()
+    }
+}
~~~

## 2. Preserve the token in HIR

File: compiler/rustc_hir/src/hir.rs

~~~diff
 pub enum GenericArg<'hir> {
     Lifetime(&'hir Lifetime),
     Type(&'hir Ty<'hir>),
     Const(&'hir ConstArg),
     Infer(&'hir InferArg),
+    /// Only produced under intrinsic_trait_args and checked against the callee later.
+    TraitToken(GenericBounds<'hir>),
 }
~~~

Update intravisit, hir_pretty, and any exhaustive HIR matches.

## 3. Add an AST-lowering context and intercept the generic argument

Files:
- compiler/rustc_ast_lowering/src/lib.rs
- compiler/rustc_ast_lowering/src/expr.rs
- compiler/rustc_ast_lowering/src/path.rs

~~~diff
 enum ImplTraitContext {
     Universal,
     OpaqueTy { origin: hir::OpaqueTyOrigin<LocalDefId> },
     InBinding,
+    IntrinsicTraitToken,
     FeatureGated(ImplTraitPosition, Symbol),
     Disallowed(ImplTraitPosition),
     AlreadyErrored(ErrorGuaranteed),
 }

 # lower_generic_arg, inside ast::GenericArg::Type(ty):
+if let TyKind::ImplTrait(_def_node_id, bounds) = &ty.kind
+    && matches!(itctx, ImplTraitContext::IntrinsicTraitToken)
+{
+    let bounds = self.lower_param_bounds(
+        bounds,
+        RelaxedBoundPolicy::allow_all(&mut Default::default()),
+        itctx,
+    );
+    return GenericArg::TraitToken(bounds);
+}
+
 GenericArg::Type(self.lower_ty_alloc(ty, itctx).try_as_ambig_ty().unwrap())
~~~

Expression-path lowering should select IntrinsicTraitToken only when intrinsic_trait_args is enabled and only for the final segment. Do not query the callee attribute here. HIR lowering will reject a token supplied to an ordinary type parameter.

## 4. Add ty-level argument and parameter kinds

Files:
- compiler/rustc_type_ir/src/generic_arg.rs
- compiler/rustc_middle/src/ty/generics.rs

~~~diff
 pub enum GenericArgKind<I: Interner> {
     Lifetime(Region<I>),
     Type(I::Ty),
     Const(Const<I>),
+    /// Existential predicates with their temporary Self type erased.
+    TraitToken(I::BoundExistentialPredicates),
 }

 pub enum GenericParamDefKind {
     Lifetime,
     Type { has_default: bool, synthetic: bool },
     Const { has_default: bool, .. },
+    TraitToken,
 }
~~~

Audit GenericArgKind folders, visitors, stable hashing, encoding/decoding, fast-reject, outlives, elaborate, generic-arg formatting, and monomorphization. BoundExistentialPredicates is used here because it can represent a principal and, later, auto-trait and projection predicates without a hidden Self type.

## 5. Reinterpret the marked declaration parameter

File: compiler/rustc_hir_analysis/src/collect/generics_of.rs

~~~diff
 let trait_token_params = intrinsic_trait_arg_params(tcx, def_id);

 own_params.extend(hir_generics.params.iter().map(|param| {
     let kind = if trait_token_params.contains(&param.name.ident().name) {
+        ty::GenericParamDefKind::TraitToken
+    } else {
         ty::GenericParamDefKind::Type {
             has_default: /* existing logic */,
             synthetic: false,
-        }
+        }
+    };
+    ty::GenericParamDef { /* existing fields */, kind }
 }));
~~~

intrinsic_trait_arg_params must validate the companion rustc_intrinsic attribute, duplicate attributes, unknown names, and signature uses. If using parsed attributes here would cause a query cycle, collect the raw attribute now and perform full validation later.

## 6. Check argument kinds during HIR-to-ty lowering

Files:
- compiler/rustc_hir_analysis/src/hir_ty_lowering/generics.rs
- compiler/rustc_hir_analysis/src/hir_ty_lowering/mod.rs

~~~diff
 match (&param.kind, arg) {
     (GenericParamDefKind::Lifetime, GenericArg::Lifetime(lt)) => { /* existing */ }
     (GenericParamDefKind::Type { .. }, GenericArg::Type(ty)) => { /* existing */ }
+    (GenericParamDefKind::TraitToken, GenericArg::TraitToken(bounds)) => {
+        lower_intrinsic_trait_token(self.lowerer, bounds, self.span).into()
+    }
+    (GenericParamDefKind::TraitToken, GenericArg::Type(_)) => {
+        report_expected_trait_token(self.span)
+    }
+    (GenericParamDefKind::Type { .. }, GenericArg::TraitToken(_)) => {
+        report_intrinsic_trait_arg_not_accepted(self.span)
+    }
     // existing const and infer arms...
 }
~~~

Argument counting should treat TraitToken as type-like for ordering and arity, but it must not synthesize a Ty for this parameter.

## 7. Lower bounds without creating an opaque type or trait object

Suggested new helper near compiler/rustc_hir_analysis/src/hir_ty_lowering/dyn_trait.rs:

~~~rust
fn lower_intrinsic_trait_token<'tcx>(
    cx: &dyn HirTyLowerer<'tcx>,
    bounds: &hir::GenericBounds<'tcx>,
    span: Span,
) -> ty::GenericArg<'tcx> {
    // 1. Require exactly one plain, positive, non-auto trait bound initially.
    // 2. Lower it using the same trait-ref machinery as dyn types.
    // 3. Erase the temporary Self with ExistentialTraitRef::erase_self_ty.
    // 4. Assert that trait_object_dummy_self does not escape.
    // 5. Do not call dyn_compatibility_violations.
    // 6. Do not construct TyKind::Dynamic or register a hidden type.
    // 7. Return GenericArgKind::TraitToken(predicates).
    todo!()
}
~~~

Factoring the common bound-lowering code out of lower_trait_object_ty is preferable to duplicating it. The dyn path keeps all of its current checks; the token path deliberately skips only object-specific checks.

## 8. Declare and consume a CTFE intrinsic

File: library/core/src/intrinsics/mod.rs

~~~rust
#[rustc_nounwind]
#[rustc_intrinsic]
#[rustc_intrinsic_trait_arg(T)]
#[rustc_comptime]
pub const fn myfn<T>() -> &'static str;
~~~

File: compiler/rustc_const_eval/src/interpret/intrinsics.rs

~~~rust
sym::myfn => {
    let arg = instance.args.get(0).expect("validated arg count");
    let ty::GenericArgKind::TraitToken(predicates) = arg.kind() else {
        return err_unsup_format!("myfn expects an intrinsic trait token");
    };
    let principal = predicates.principal().expect("validated single bound");
    let trait_def_id = principal.skip_binder().def_id;

    // Write tcx.def_path_str(trait_def_id) into dest using an allocation
    // pattern like alloc_type_name. No layout_of or opaque type_of call.
    todo!()
}
~~~

Add myfn to the intrinsic symbol table and to every backend dispatch that must reject it cleanly.

## 9. Escape validation and tests

Add validation in HIR type checking/WF checking for the signature and escape rules in the design document. Add UI tests under tests/ui/intrinsics/ for:

- myfn::<impl MyTrait>() in a const, including a non-dyn-compatible MyTrait;
- an ordinary function receiving the same argument;
- an intrinsic lacking the attribute;
- a normal type argument supplied to T;
- T used in the return type;
- nested and multiple-bound forms;
- runtime codegen without a token-aware implementation.

A real implementation should then run at least:

~~~text
./x.py check compiler
./x.py test tests/ui/intrinsics/impl-trait-generic.rs
~~~

These commands have not been run for this design-only branch.
