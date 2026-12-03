# Report for 2026-11-29 (Sunday, November 29th, 2026)

13 different users commented on 28 different issues.

## Recommended Actions

 * Response Recommended
    * @SamB provided clarification about the requested behavior and identified a potentially related issue (#29056) in [microsoft/TypeScript#44946](https://github.com/microsoft/TypeScript/issues/44946#issuecomment-7266232252)
    * @YevheniiKotyrlo warned that merging #65635 would close the issue while failed writes still would not be retried in [microsoft/TypeScript#64875](https://github.com/microsoft/TypeScript/issues/64875#issuecomment-7282241657)

## Activity Summary

### [Issue microsoft/TypeScript#212](https://github.com/microsoft/TypeScript/issues/212) (Closed, `Suggestion`, `Fixed`, `In Discussion`)

**bind\(\), call\(\), and apply\(\) are untyped**

*Request stronger type checking and accurate inferred types for JavaScript’s bind(), call(), and apply() methods.*

 * (8.1 years ago) **ahejlsberg** closed the issue
 * [5.6 years ago](https://github.com/microsoft/TypeScript/issues/212#issuecomment-810432141) **eco747** suggested deriving classes from a generic Bindable helper to bind methods with propagated argument types, and provided a TypeScript implementation and usage example
 * [today](https://github.com/microsoft/TypeScript/issues/212#issuecomment-7258457695) **vitaly-t** reported that `strictBindCallApply` failed to detect redundant object properties when using `.call` and asked whether to open a new issue
 * [later](https://github.com/microsoft/TypeScript/issues/212#issuecomment-7280373685) **snarbies** explained that indirect generic type inference prevented excess property checks, provided an example, and suggested the behavior was likely intended

### [Issue microsoft/TypeScript#44946](https://github.com/microsoft/TypeScript/issues/44946) (Open, `Suggestion`, `Awaiting More Feedback`)

**checkJs: x\.js should use x\.d\.ts for type inference**

*Enable checkJs to use same-named declaration files for inferring JavaScript types and validating implementations.*

 * created by **Conaclos**
 * (5.3 years ago) **RyanCavanaugh** added labels `Awaiting More Feedback`, `Suggestion`
 * [today](https://github.com/microsoft/TypeScript/issues/44946#issuecomment-7266232252) **SamB** clarified that the request involved merging JavaScript code with corresponding declaration files rather than type inference, noted that `checkJs` could validate compatibility, and linked a potentially related issue (#29056)

### [Issue microsoft/TypeScript#64119](https://github.com/microsoft/TypeScript/issues/64119) (Open, `Needs Investigation`, `Domain: Content Mappers`, **andrewbranch**)

**Auto\-imports don’t work in content\-mappers without existing import**

*Content mappers fail to generate automatic imports when no existing import statement is present, though they work when one already exists.*

 * (12 weeks ago) **andrewbranch** added labels `Needs Investigation`, `Domain: Content Mappers`, and set milestone to `TypeScript 7.1.1 RC`
 * [today](https://github.com/microsoft/TypeScript/issues/64119#issuecomment-7270661146) **jasonlyu123** reported a Svelte import-edit issue at the boundary of adjacent virtual spans, explained how disconnected mappings and differing indentation caused edits to be dropped, and provided a concrete example with generated output and edit ranges

### [PR microsoft/TypeScript#64746](https://github.com/microsoft/TypeScript/pull/64746) (Closed, `For Backlog Bug`)

**fix: Fix MemberList panic on merged enum element access**

*Prevent MemberList panics when enum member initializers access non-enum namespace exports through element access.*

 * created by **andre-fajar-n**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **andre-fajar-n** closed the issue

### [Issue microsoft/TypeScript#64875](https://github.com/microsoft/TypeScript/issues/64875) (Open, `Bug`, `Crash`, `Domain: tsc: --incremental`)

**Incremental compile panics on a failed output write, or never retries it**

*Incremental compilation either panics or incorrectly skips retries after output writes fail, especially when declaration generation is enabled.*

 * (5 weeks ago) **RyanCavanaugh** added labels `Crash`, `Domain: tsc: --incremental`, and set milestone to `Backlog`
 * [later](https://github.com/microsoft/TypeScript/issues/64875#issuecomment-7282241657) **YevheniiKotyrlo** noted that #65635 only fixed the panic and would incorrectly close this issue without addressing failed-write retries

### [PR microsoft/TypeScript#64935](https://github.com/microsoft/TypeScript/pull/64935) (Open, `For Milestone Bug`, **ahejlsberg**)

**Don't measure type parameters as independent through circular variance lookups**

*Fix circular variance measurement so mutually recursive type aliases reject incompatible type arguments without misclassifying parameters as independent.*

 * (1 week ago) **typescript-automation[bot]** added label `For Milestone Bug`, removed label `For Backlog Bug`, and assigned to **ahejlsberg**
 * [later](https://github.com/microsoft/TypeScript/pull/64935#issuecomment-7277977124) **jasleenkaur-qed42** said "@microsoft-github-policy-service agree company="QED42 Engineering Private Limited""

### [PR microsoft/TypeScript#65595](https://github.com/microsoft/TypeScript/pull/65595) (Closed, `For Backlog Bug`)

**Reuse the written name for unique\-symbol keys when it resolves the same in the destination scope**

*Ensure declaration emit reuses written names for unique-symbol keys when they resolve consistently, avoiding invalid SymbolConstructor references and lost keys.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65634](https://github.com/microsoft/TypeScript/pull/65634) (Closed, `Author: Team`, `For Uncommitted Bug`, `dependencies`, `github_actions`)

**Bump ossf/scorecard\-action from 2\.5\.0 to 2\.6\.0 in the github\-actions group**

*Upgrade ossf/scorecard-action from v2.5.0 to v2.6.0, incorporating Scorecard v5.7.0 and updated workflow examples.*

 * (1 week ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65634#issuecomment-7265664722) **dependabot[bot]** said "Looks like ossf/scorecard-action is updatable in another way, so this is no longer needed."
 * (today) **dependabot[bot]** closed the issue

### [PR microsoft/TypeScript#65680](https://github.com/microsoft/TypeScript/pull/65680) (Closed, `For Backlog Bug`)

**fix\(checker\): report missing\-semicolon hint for ASI errors after U\+2028/U\+2029**

*Restore missing-semicolon hints for ASI errors after U+2028 and U+2029 by correctly decoding the preceding Unicode line-break character.*

 * created by **Anuj-er**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65680#issuecomment-7176967326) **Anuj-er** said "@microsoft-github-policy-service agree"
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65687](https://github.com/microsoft/TypeScript/pull/65687) (Closed, `For Backlog Bug`)

**Lower wrapped \`super\` references in static initializers like bare ones**

*Ensure wrapped `super` references in static initializers and blocks are correctly lowered across calls, assignments, destructuring, tagged templates, and unary operations.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65688](https://github.com/microsoft/TypeScript/pull/65688) (Closed, `For Backlog Bug`)

**Lower wrapped \`\#private\` destructuring targets and \`\+\+\`/\`\-\-\` operands like bare ones**

*Ensure wrapped private-field destructuring targets and increment/decrement operands are lowered correctly across parentheses and type-assertion wrappers.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65689](https://github.com/microsoft/TypeScript/pull/65689) (Closed, `For Backlog Bug`)

**Perform NamedEvaluation for anonymous classes and functions in downlevel class fields**

*Ensure downlevel class field transformations preserve inferred names for anonymous classes, functions, and arrow functions across all supported contexts.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65690](https://github.com/microsoft/TypeScript/pull/65690) (Closed, `For Backlog Bug`)

**Give \`\_super\` a setter for super properties in \`for\-in\`/\`for\-of\` heads of async methods**

*Fix handling of `super` property assignments in `for-in` and `for-of` heads when lowering async methods and generators.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65691](https://github.com/microsoft/TypeScript/pull/65691) (Closed, `For Backlog Bug`)

**Keep non\-identifier expando members of variable hosts in declaration emit**

*Preserve non-identifier expando properties, including string, numeric, and symbol keys, when emitting declarations for function-valued variables.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65692](https://github.com/microsoft/TypeScript/pull/65692) (Closed, `For Backlog Bug`)

**Alias an identifier\-valued expando member only when the alias means the same thing**

*Ensure identifier-valued expando members are aliased only when the identifier’s symbol and declared type match the member.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (later) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65693](https://github.com/microsoft/TypeScript/pull/65693) (Closed, `For Backlog Bug`)

**Keep \`this\` for wrapped \`super\` calls and \`super\` tags in downlevel async bodies, and detect wrapped \`super\` writes**

*Ensure downlevel async transforms preserve `this` for wrapped `super` calls and tags while correctly handling wrapped writes and nested accesses.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65693#issuecomment-7282638867) **RyanCavanaugh** criticized the bulk-closing of issues and directed contributors to read the contributing guidelines
 * (later) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65698](https://github.com/microsoft/TypeScript/issues/65698) (Closed, `Won't Fix`)

**createSourceFile never returns on the unterminated JSDoc comment \`/\*\*x\-cr\` \(JSDocParsingMode\.ParseAll\)**

*Fix createSourceFile hanging indefinitely when ParseAll processes specific unterminated JSDoc comments ending in `/**x-cr`.*

 * created by **evdama**
 * (later) **RyanCavanaugh** added labels `Bug`, `Won't Fix`, removed label `Bug`, set milestone to `Backlog`, and removed from milestone `Backlog`
 * [later](https://github.com/microsoft/TypeScript/issues/65698#issuecomment-7282995392) **RyanCavanaugh** said "This doesn't meet the bar to issue a patch release for a prior version."
 * (later) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65703](https://github.com/microsoft/TypeScript/issues/65703) (Closed, `Bug`, **ahejlsberg**, **Copilot**)

**TS 7 folds \`\(2 \*\* 63\) \*\* 3\` in an enum to a negative value**

*TypeScript 7 incorrectly folds enum expressions involving odd powers of 2^63 to negative values instead of JavaScript’s positive results.*

 * **ahejlsberg** assigned to **ahejlsberg**
 * (yesterday) **pedroteixeira** closed the issue
 * (yesterday) **ahejlsberg** reopened the issue
 * **ahejlsberg** added label `Bug`
 * **RyanCavanaugh** added to milestone `Backlog`

### [PR microsoft/TypeScript#65722](https://github.com/microsoft/TypeScript/pull/65722) (Closed, `For Uncommitted Bug`)

**Fix comment typos in tsc internal comments**

*Correct three typos in internal Go port comments across AST, checker, and parser files without changing code.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65722#issuecomment-7253396238) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * [today](https://github.com/microsoft/TypeScript/pull/65722#issuecomment-7255072751) **MartinJohns** quoted the pull request template's guidance against submitting typo-only changes unless they materially improve understanding
 * (later) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65726](https://github.com/microsoft/TypeScript/issues/65726) (Closed, `Working as Intended`)

**7\.1 regression: mapped type over keyof \({} \| true\) resolves to {} \(bisected to \#65529\)**

*A TypeScript 7.1 nightly regression incorrectly resolves mapped types over `keyof ({} | true)` to `{}`, allowing invalid assignments.*

 * created by **danfry1**
 * [later](https://github.com/microsoft/TypeScript/issues/65726#issuecomment-7282345626) **ahejlsberg** explained that a bug caused an inconsistency between `keyof ({} | true)` and its mapped type, and noted that #65529 fixed it so the mapped type correctly became `{}`
 * (later) **ahejlsberg** added labels `Not a Defect`, `Working as Intended`, and removed label `Not a Defect`

### [PR microsoft/TypeScript#65727](https://github.com/microsoft/TypeScript/pull/65727) (Open, `Author: Team`, `For Uncommitted Bug`, `dependencies`, `github_actions`)

**Bump the github\-actions group across 1 directory with 4 updates**

*Updates four GitHub Actions dependencies, including CodeQL and Scorecard, to newer versions in the repository’s root workflow configuration.*

 * created by **dependabot[bot]**
 * (today) **dependabot[bot]** added labels `dependencies`, `github_actions`
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65728](https://github.com/microsoft/TypeScript/issues/65728) (Open, `Bug`, `Domain: JSDoc`)

**JS: \`import\(\)\` type in a JSDoc cast under a top\-level \`await\` reports TS2307**

*Top-level await causes module resolution to fail for import() types in JSDoc casts, producing TS2307 instead of validating the resulting value.*

 * created by **johnsoncodehk**

### [Issue microsoft/TypeScript#65729](https://github.com/microsoft/TypeScript/issues/65729) (Open, `Needs More Info`)

**tsc\.exe on Windows fails to resolve @types/\* junctions \(TS2688\) when run from a long path**

*On Windows, tsc.exe fails with TS2688 resolving @types packages represented by junctions when installed under long paths because it lacks longPathAware support.*

 * created by **maciej-perplexity**

### [Issue microsoft/TypeScript#65730](https://github.com/microsoft/TypeScript/issues/65730) (Open, `Bug`)

**Scanner treats \`U\+0085\` and \`U\+200B\` as whitespace, but ECMAScript doesn't**

*TypeScript incorrectly recognizes U+0085 (NEL) and U+200B (zero-width space) as whitespace instead of reporting TS1127 invalid-character errors.*

 * created by **camc314**
 * [later](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7282927793) **RyanCavanaugh** said "@camc314 please use the "Agent" template when using AI to create issues next time. Thanks"
 * (later) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`
 * [later](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7282994376) **camc314** said "@RyanCavanaugh I didn't use AI to create this issue? I hand wrote and triaged based on my findings in https://github.com/oxc-project/oxc/pull/30581"
 * [later](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7283224134) **RyanCavanaugh** said "@camc314 you have super-human levels of "additional information" 😅"
 * [later](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7283225357) **MartinJohns** said "Camerons response almost looks like a human wrote it. Amazing!"

### [Issue microsoft/TypeScript#65731](https://github.com/microsoft/TypeScript/issues/65731) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**Declaration emit produces a syntax error \(\`export default namespace\`\) for expando members of a JS \`export default class\`**

*TypeScript declaration emit incorrectly generates invalid `export default namespace` syntax for static members on JavaScript default-exported classes.*

 * created by **abrahamguo**

