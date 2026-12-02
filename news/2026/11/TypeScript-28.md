# Report for 2026-11-28 (Saturday, November 28th, 2026)

16 different users commented on 20 different issues.

## Recommended Actions

 * Response Recommended
    * @SlugFiller provided a concrete example and proposed syntax for addressing the TypeScript narrowing limitation in [microsoft/TypeScript#10421](https://github.com/microsoft/TypeScript/issues/10421#issuecomment-7257664156)
    * @vitaly-t asked whether this `.call` type-checking issue should be tracked in a new issue in [microsoft/TypeScript#212](https://github.com/microsoft/TypeScript/issues/212#issuecomment-7258457695)
    * @li-jia-nan asked for the TypeScript 7.1 stable release timeline and remaining work or blockers to support upgrade planning in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7257946476)
    * @benglewis asked whether suppressing the diagnostic at the comparison depth limit was intentional in TypeScript 7 in [microsoft/TypeScript#64390](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7256027838)
    * @eshaanjain26 provided concrete impact data and a sequencing recommendation, and offered to prepare an API review note for maintainer consideration in [microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7248642229)
    * @benpsnyder reported an important diagnostic behavior change for acknowledgment in [microsoft/TypeScript#65652](https://github.com/microsoft/TypeScript/pull/65652#issuecomment-7246413955)
    * @unalivin provided test coverage and requested maintainer approval for the workflow runs in [microsoft/TypeScript#65719](https://github.com/microsoft/TypeScript/pull/65719#issuecomment-7244938694)
    * @benjibunbun provided clarification about their motivation for addressing the issue and updated the PR description in [microsoft/TypeScript#65721](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7248884045)

## Activity Summary

### [Issue microsoft/TypeScript#10421](https://github.com/microsoft/TypeScript/issues/10421) (Open, `Suggestion`, `Revisit`)

**\[Proposal\] Type assertion statement \(type cast\) at block\-scope level**

*Proposes block-scoped type assertion statements to simplify type narrowing within conditional branches without repetitive casts or emitted helper variables.*

 * [2.4 years ago](https://github.com/microsoft/TypeScript/issues/10421#issuecomment-2150754206) **mindplay-dk** suggested supporting scoped declarations, noting that top-level `declare let` syntax already worked and that an earlier proposal offered suitable syntax while avoiding shadowing
 * [2.2 years ago](https://github.com/microsoft/TypeScript/issues/10421#issuecomment-2294350768) **mbleigh** requested inline or block-scope type guards that could narrow values without requiring separate functions
 * [1.4 years ago](https://github.com/microsoft/TypeScript/issues/10421#issuecomment-2958157428) **GrantGryczan** argued that the proposed syntax would not support guard clauses without an additional `is not` form, noted cases without explicit `if` checks, and explained why `Exclude` would not address narrowing values typed as `unknown`
 * [later](https://github.com/microsoft/TypeScript/issues/10421#issuecomment-7257664156) **SlugFiller** presented a minimal runtime-safe example demonstrating a TypeScript narrowing limitation and recommended `a satisfies! number` syntax for asserting the implication without a runtime check

### [Issue microsoft/TypeScript#212](https://github.com/microsoft/TypeScript/issues/212) (Closed, `Suggestion`, `Fixed`, `In Discussion`)

**bind\(\), call\(\), and apply\(\) are untyped**

*Request stronger type checking and accurate inferred types for JavaScript’s bind(), call(), and apply() methods.*

 * [8.2 years ago](https://github.com/microsoft/TypeScript/issues/212#issuecomment-420364066) **ahejlsberg** said "Now implemented in #27028."
 * (8.1 years ago) **ahejlsberg** closed the issue
 * [5.6 years ago](https://github.com/microsoft/TypeScript/issues/212#issuecomment-810432141) **eco747** suggested deriving classes from a generic Bindable helper to bind methods with propagated argument types, and provided a TypeScript implementation and usage example
 * [later](https://github.com/microsoft/TypeScript/issues/212#issuecomment-7258457695) **vitaly-t** reported that `strictBindCallApply` failed to detect redundant object properties when using `.call` and asked whether to open a new issue

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [2 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194824241) **bathan** expressed excitement about the upcoming release
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7195217877) **314systems** said "I think we've accidentally launched a DDoS (Distributed Denial of Shipping) attack on the TypeScript team."
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7197592991) **jakebailey** said "We pushed the RC until Thanksgiving, please chill"
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7257946476) **li-jia-nan** asked for the current target date or release window for the TypeScript 7.1 stable release and an update on remaining work or blockers

### [Issue microsoft/TypeScript#64390](https://github.com/microsoft/TypeScript/issues/64390) (Closed)

**TypeScript 7 \(native\) silently accepts mismatched types past the relater depth fuse**

*TypeScript 7’s native compiler silently accepts deeply nested mismatched types after the relation-depth fuse changed TS2321 failures to indeterminate results.*

 * created by **ChloeVPin**
 * [9 weeks ago](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-5780334610) **RyanCavanaugh** said "Appreciate the disclosure. We have enough organically-encountered issues to not require agents to go looking for additional ones 😉"
 * (9 weeks ago) **ChloeVPin** closed the issue
 * [later](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7256027838) **benglewis** asked whether TypeScript 7 was expected to silently accept incompatible assignments when comparison reached its depth limit, noting that TypeScript 5.9.3 reported TS2321 while the 7.1 beta exited without a diagnostic

### [Issue microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533) (Closed, `API Request`, **andrewbranch**)

**\[API\] Expose some type checker features  that were available in TS6**

*Expose four TypeScript checker APIs for union origins, symbol formatting, unique symbol names, and conditional-type infer parameters.*

 * (8 weeks ago) **RyanCavanaugh** added label `API Request`, and set milestone to `TypeScript 7.1.0 Beta`
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7189518775) **LukasTy** described how the docs extractor uses `UnionType.getOrigin()` to preserve union alias names, reported that removing it changes 13 of 61 API reference pages and can produce incorrect output, and noted that the proposed `getOrigin()` shape supports their use case
 * [today](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7248642229) **eshaanjain26** provided additional evidence that four read-only checker APIs would benefit documentation tooling, recommended prioritizing `UnionType.getOrigin()`, and offered to prepare an API review note

### [PR microsoft/TypeScript#65652](https://github.com/microsoft/TypeScript/pull/65652) (Open, `For Backlog Bug`)

**Fix crash locating a content mapper option diagnostic inherited through extends**

*Prevent crashes when locating content mapper option diagnostics inherited through extends by reporting them without a source location.*

 * [5 days ago](https://github.com/microsoft/TypeScript/pull/65652#issuecomment-7122130993) **benpsnyder** said "@microsoft-github-policy-service agree"
 * (3 days ago) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65652#issuecomment-7246413955) **benpsnyder** described a change making diagnostics for inherited `contentMappers` entries omit locations while retaining locations for entries declared in the child `tsconfig.json`

### [Issue microsoft/TypeScript#65703](https://github.com/microsoft/TypeScript/issues/65703) (Closed, `Bug`, **ahejlsberg**, **Copilot**)

**TS 7 folds \`\(2 \*\* 63\) \*\* 3\` in an enum to a negative value**

*TypeScript 7 incorrectly folds enum expressions involving odd powers of 2^63 to negative values instead of JavaScript’s positive results.*

 * created by **pedroteixeira**
 * (today) **ahejlsberg** assigned to **Copilot**, **ahejlsberg**
 * (today) **pedroteixeira** closed the issue
 * (today) **ahejlsberg** reopened the issue

### [Issue microsoft/TypeScript#65709](https://github.com/microsoft/TypeScript/issues/65709) (Closed, `Working as Intended`)

**Regression in TypeScript 7: generic inference for a Ref/tuple intersection**

*TypeScript 7 regresses generic inference for Ref/tuple intersections, inferring from tuple elements instead of the Ref type and rejecting valid calls.*

 * created by **piyota6**
 * [today](https://github.com/microsoft/TypeScript/issues/65709#issuecomment-7240892805) **ahejlsberg** explained that the issue arose from type ordering during inference between `ModelRef<Item[]>` and `Ref<T[]> | T[]`, noting that stable type ordering in TS 7.0 and later selected a different candidate
 * **ahejlsberg** added label `Working as Intended`
 * (today) **piyota6** closed the issue

### [PR microsoft/TypeScript#65715](https://github.com/microsoft/TypeScript/pull/65715) (Closed, `For Backlog Bug`)

**fix\(65433\): restore ASI semicolon hint for U\+2028/U\+2029**

*Restore TypeScript’s missing-semicolon hint across U+2028 and U+2029 line separators by fixing trivia scanning and UTF-8 character detection.*

 * created by **smg99**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65715#issuecomment-7254337292) **smg99** said "Closing after re-reading the contribution guidelines regarding issue #65433. Sorry for the noise."
 * (later) **smg99** closed the issue

### [PR microsoft/TypeScript#65719](https://github.com/microsoft/TypeScript/pull/65719) (Open, `For Backlog Bug`)

**Compute the exit status of \`tsc \-b\` for the whole build**

*Align `tsc -b` exit status computation with TypeScript 6 by distinguishing builds with generated outputs from those where all outputs are skipped.*

 * created by **unalivin**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65719#issuecomment-7242370150) **unalivin** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65719#issuecomment-7244938694) **unalivin** said "Pushed a573f67 covering the noEmitOnError=false/true cases for the mixed good/bad project test. Tests under tsc/internal/execute pass locally. The workflows need maintainer approval to run."

### [PR microsoft/TypeScript#65720](https://github.com/microsoft/TypeScript/pull/65720) (Closed, `For Backlog Bug`)

**Preserve nested CommonJS bindings in declaration emit**

*Preserve nested CommonJS destructuring bindings in declaration emit by generating typed declarations while retaining direct named imports.*

 * created by **ecryptoguru**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65720#issuecomment-7243813558) **ecryptoguru** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65721](https://github.com/microsoft/TypeScript/pull/65721) (Open, `For Backlog Bug`)

**Decode malformed UTF\-8 before parsing source files**

*Decode malformed UTF-8 before parsing source files to keep parser positions and JavaScript text output consistent.*

 * created by **benjibunbun**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7244110246) **jakebailey** asked what an agent-assisted search would search for
 * [today](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7248884045) **benjibunbun** clarified that they selected the issue for its concrete correctness problem and testability, and updated the PR description accordingly

### [PR microsoft/TypeScript#65722](https://github.com/microsoft/TypeScript/pull/65722) (Closed, `For Uncommitted Bug`)

**Fix comment typos in tsc internal comments**

*Correct three typos in internal Go port comments across AST, checker, and parser files without changing code.*

 * created by **Vaskoor**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65722#issuecomment-7253396238) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * [later](https://github.com/microsoft/TypeScript/pull/65722#issuecomment-7255072751) **MartinJohns** quoted the pull request template's guidance against submitting typo-only changes unless they materially improve understanding

### [PR microsoft/TypeScript#65723](https://github.com/microsoft/TypeScript/pull/65723) (Open, `For Uncommitted Bug`)

**fix\(48431\): skip node\_modules probes for URI\-like module names**

*Skip node_modules and typings filesystem probes for URI-like module names such as `node:fs` across all module resolution entry points.*

 * created by **smg99**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65724](https://github.com/microsoft/TypeScript/issues/65724) (Open, `Bug`)

**Parser splits JSX from a following computed property access, call, or template literal**

*JSX expressions followed by computed properties, calls, or tagged templates are incorrectly split into separate statements instead of being parsed as one expression.*

 * created by **magic-akari**

### [PR microsoft/TypeScript#65725](https://github.com/microsoft/TypeScript/pull/65725) (Open, `For Backlog Bug`)

**Parse JSX elements and fragments as primary expressions**

*Update JSX parsing to treat elements and fragments as primary expressions, enabling chaining while preserving errors for adjacent JSX roots.*

 * created by **magic-akari**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65726](https://github.com/microsoft/TypeScript/issues/65726) (Closed, `Working as Intended`)

**7\.1 regression: mapped type over keyof \({} \| true\) resolves to {} \(bisected to \#65529\)**

*A TypeScript 7.1 nightly regression incorrectly resolves mapped types over `keyof ({} | true)` to `{}`, allowing invalid assignments.*

 * created by **danfry1**

