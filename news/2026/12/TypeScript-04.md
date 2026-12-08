# Report for 2026-12-04 (Friday, December 4th, 2026)

24 different users commented on 92 different issues.

## Recommended Actions

 * Response Recommended
    * @rodrigooler provided reproduction details and workarounds, connected the issue to related changes, and asked maintainers which fix direction to pursue in [microsoft/TypeScript#48121](https://github.com/microsoft/TypeScript/issues/48121#issuecomment-7424335559)
    * @quassnoi reported that the issue remained broken in the latest development build and provided a reproduction link in [microsoft/TypeScript#53626](https://github.com/microsoft/TypeScript/issues/53626#issuecomment-7420823260)
    * @eshaanjain26 asked whether they could receive contributor recognition, such as a letter, certificate, or listing, for their analysis and contribution in [microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7433053478)
    * @atscott asked for an update on plans to expose the missing LanguageService methods in API mode in [microsoft/TypeScript#64611](https://github.com/microsoft/TypeScript/issues/64611#issuecomment-7427392109)
    * @wickstudio asked whether anything else was needed from their side in [microsoft/TypeScript#64900](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-7427802175)
    * @theemaskedbandit provided reproduction details and a validated workaround while #65733 was under review in [microsoft/TypeScript#65731](https://github.com/microsoft/TypeScript/issues/65731#issuecomment-7420096380)

## Activity Summary

### [Issue microsoft/TypeScript#25373](https://github.com/microsoft/TypeScript/issues/25373) (Closed, `Bug`, `Domain: classes`)

**Generic methods with type parameters in generic constraints cannot be overridden**

*TypeScript incorrectly rejects subclass overrides of generic methods whose type parameters have interdependent constraints.*

 * [6.9 years ago](https://github.com/microsoft/TypeScript/issues/25373#issuecomment-572884417) **npenin** said "any update on this one ? it breaks my CD since more than 1 year because of this bug."
 * [6.6 years ago](https://github.com/microsoft/TypeScript/issues/25373#issuecomment-619342509) **npenin** said "@RyanCavanaugh Any plan to fix this issue ? There might be a workaround using ts-ignore feature, but the ts-ignore comment is not ported over declaration files"
 * **RyanCavanaugh** added label `Domain: classes`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#32277](https://github.com/microsoft/TypeScript/issues/32277) (Open, `Suggestion`, `Awaiting More Feedback`)

**Allow Inifinity and \-Infinity as number literal types**

*Request support for `Infinity` and `-Infinity` as TypeScript numeric literal types, enabling unbounded numeric range declarations.*

 * [1.6 years ago](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-2799567875) **smikitky** argued that `Infinity` is an IEEE 754-standard floating-point value interoperable across languages and should be supported as a TypeScript literal type
 * [1.4 years ago](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-3016315376) **petamoriken** reported that Stage 2 `Iterator.range` appeared to require an `Infinity` type in its TypeScript declaration
 * [yesterday](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-7374583752) **smikitky** asked whether the team still required additional use cases for distinguishing `Infinity` from finite numbers in TypeScript, citing TC39’s Stage 2 `Iterator.range` proposal and the need to type its behavior before advancement
 * [today](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-7423095742) **RyanCavanaugh** mentioned that the use case was compelling but not yet mandatory, cited similar standard-library runtime errors, and said he would discuss it with the team

### [Issue microsoft/TypeScript#48121](https://github.com/microsoft/TypeScript/issues/48121) (Open, `Bug`, `Domain: Declaration Emit`)

**Conflict between imported namespace and global type in generated declaration file**

*Declaration generation incorrectly emits a global type reference that conflicts with an imported namespace sharing the same name.*

 * (4.7 years ago) **RyanCavanaugh** added label `Help Wanted`, removed label `Help Wanted`, and set milestone to `Backlog`
 * [today](https://github.com/microsoft/TypeScript/issues/48121#issuecomment-7424335559) **rodrigooler** reported reproductions on multiple TypeScript and date-fns versions, explained that an elided import caused missing global typings and differing errors, provided workarounds and a repro, and asked maintainers for guidance on the appropriate fix direction

### [Issue microsoft/TypeScript#53626](https://github.com/microsoft/TypeScript/issues/53626) (Open, `Needs Investigation`, `Rescheduled`, **rbuckton**)

**Class properties cannot be initialized within constructor if the property key comes from a static class property \(e\.g\. \[Symbol\.iterator\]\)**

*TypeScript 4.7+ fails to allow constructor initialization of class properties keyed by static symbol properties, such as Symbol.iterator.*

 * (2.3 years ago) **RyanCavanaugh** added label `Rescheduled`, set milestone to `TypeScript 5.7.0`, and removed from milestone `TypeScript 5.5.0`
 * [today](https://github.com/microsoft/TypeScript/issues/53626#issuecomment-7420823260) **quassnoi** reported that the issue remained broken in TypeScript 7.2.0-dev.20261204.2 and provided a Playground reproduction link

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [yesterday](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7393957930) **DanielRosenwasser** explained that publishing delays resulted from changes to internal security requirements, said the release candidate was nearly ready, and encouraged users to try a nightly release
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7410566706) **panther7** said "Iteration plan is not updated, now is 2026-12-04 and RC is not still available."
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7410621284) **DarthGigi** noted that the release candidate could be tried through a nightly release while awaiting the updated iteration plan
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7420887685) **DanielRosenwasser** said "You'll all never guess what candidate was just released on npm."
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7421755976) **DanielRosenwasser** shared links to the TypeScript 7.1 release candidate announcement and release notes

### [Issue microsoft/TypeScript#64198](https://github.com/microsoft/TypeScript/issues/64198) (Closed, `Infrastructure`, **RyanCavanaugh**, **Copilot**)

**Perhaps there is an incorrect test directive in \`useStrictLikePrologueString01\`**

*Question whether the test incorrectly uses `@target` directives where `@module: commonjs` was intended.*

 * (12 weeks ago) **RyanCavanaugh** added label `Infrastructure`, set milestone to `Backlog`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#64200](https://github.com/microsoft/TypeScript/pull/64200) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Error on conflicting global test directives; fix tests with duplicate directives**

*Reject conflicting duplicate global test directives and correct three affected compiler tests with duplicate or mistaken directives.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [12 weeks ago](https://github.com/microsoft/TypeScript/pull/64200#issuecomment-5591110687) **Copilot** added validation for legal enum and boolean compiler-option directive values, preserved supported legacy values, gated the check to compiler/transpile parsing, and handled trailing semicolons in existing tests
 * **typescript-automation[bot]** added label `Author: Team`
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533) (Closed, `API Request`, **andrewbranch**)

**\[API\] Expose some type checker features  that were available in TS6**

*Expose four TypeScript checker APIs for union origins, symbol formatting, unique symbol names, and conditional-type infer parameters.*

 * [1 week ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7189518775) **LukasTy** described how the docs extractor uses `UnionType.getOrigin()` to preserve union alias names, reported that removing it changes 13 of 61 API reference pages and can produce incorrect output, and noted that the proposed `getOrigin()` shape supports their use case
 * [6 days ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7248642229) **eshaanjain26** provided additional evidence that four read-only checker APIs would benefit documentation tooling, recommended prioritizing `UnionType.getOrigin()`, and offered to prepare an API review note
 * (4 days ago) **andrewbranch** closed the issue
 * [today](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7433053478) **eshaanjain26** requested consideration for contributor recognition for the analysis and fix, while noting that no recognition was acceptable

### [Issue microsoft/TypeScript#64596](https://github.com/microsoft/TypeScript/issues/64596) (Closed, **RyanCavanaugh**, **Copilot**)

**npm package has "engines": "\>=16\.2\.0" but \`npx tsc\` fails on node \<20**

*TypeScript 7.0.2 advertises Node.js 16.2+ support, but `npx tsc` fails on Node.js 16 and 18 due to extensionless ESM loading.*

 * created by **sandersn**
 * (9 weeks ago) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#64606](https://github.com/microsoft/TypeScript/pull/64606) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Fix tsc launcher compatibility with Node\.js 16 and 18**

*Update the TypeScript ESM package launcher to use a .js extension for Node.js 16 and 18 compatibility, with regression tests.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [9 weeks ago](https://github.com/microsoft/TypeScript/pull/64606#issuecomment-5960941253) **jakebailey** suggested that the breakage resulted from leaving `bin/tsc` as a replacement for `bin/tsgo.js` during the repository move and noted that direct invocation through the shebang or `node node_modules/bin/tsc` should still work
 * **typescript-automation[bot]** added label `Author: Team`
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#64611](https://github.com/microsoft/TypeScript/issues/64611) (Open, `Suggestion`)

**In\-memory virtual file overlay over LSP without faking \`didOpen\`**

*Add an LSP mechanism to overlay in-memory virtual files in TS-Go without faking document open and close notifications.*

 * [8 weeks ago](https://github.com/microsoft/TypeScript/issues/64611#issuecomment-6043534577) **andrewbranch** mentioned plans to investigate content mapping for tagged template strings in a future release and recommended using a separate server with an API connection, plus #64583 for modifying built-in hovers
 * [8 weeks ago](https://github.com/microsoft/TypeScript/issues/64611#issuecomment-6047766832) **weswigham** suggested that TypeScript PR #64679, combined with the missing LS APIs, could provide state management for API connections and avoid resending unchanged file-system data after LSP updates
 * [8 weeks ago](https://github.com/microsoft/TypeScript/issues/64611#issuecomment-6048779449) **atscott** said "Oh, yea that looks like it'll work nicely"
 * [today](https://github.com/microsoft/TypeScript/issues/64611#issuecomment-7427392109) **atscott** asked whether the missing LanguageService methods would still be exposed in API mode after the 7.1 RC
 * [today](https://github.com/microsoft/TypeScript/issues/64611#issuecomment-7427687463) **andrewbranch** said "Just opened, and on my list to review: #65815. Unfortunately, we ran out of time to include them in 7.1, as the only thing going in post-RC should be important bug fixes."

### [PR microsoft/TypeScript#64900](https://github.com/microsoft/TypeScript/pull/64900) (Open, `For Backlog Bug`)

**Fix unused renaming detection in function types**

*Correct unused-renaming detection so type-only references in generic function types do not suppress diagnostics for unused destructured value bindings.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-6958958296) **typescript-automation[bot]** provided the requested performance results comparing the baseline and PR
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-6959215523) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-6960122889) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [today](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-7427802175) **wickstudio** asked whether anything else was needed from their side

### [PR microsoft/TypeScript#65340](https://github.com/microsoft/TypeScript/pull/65340) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**Skip URI\-like module names in typings\-location resolution**

*Skip URI-like module names during typings-cache resolution to prevent path panics when imports contain URLs, queries, or fragments.*

 * (1 month ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65603](https://github.com/microsoft/TypeScript/pull/65603) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Allow expando assignments to merge with same\-named type\-only namespace members**

*Allow expando assignments to merge with same-named type-only namespace members while preserving safe declaration emission and alias behavior.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7045684732) **RyanCavanaugh** said "@copilot mcfly please"
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7045821495) **Copilot** restacked the changes through the binder fix, declaration emit fix, and baseline updates, noting that the final tree matched the pre-restack head
 * [today](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7424256687) **jakebailey** said "The "mcfly" here is pretty wacky, it would be nice if this were rebased into a proper 2-commit form since I can't tell at all whether the new tests are doing anything?"
 * [today](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7424774704) **jakebailey** said "I can't put my finger on it, but I could have sworn there was a good reason to not do this. Maybe @weswigham or @ahejlsberg remember?"

### [Issue microsoft/TypeScript#65605](https://github.com/microsoft/TypeScript/issues/65605) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**Declaration emit exports the renamed locals of reserved\-word expando members after the first one**

*TypeScript 7.x declaration emit incorrectly exports renamed locals for reserved-word expando members after the first, causing declarations to allow nonexistent runtime properties.*

 * (2 weeks ago) **RyanCavanaugh** set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65606](https://github.com/microsoft/TypeScript/pull/65606) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Keep renamed reserved\-word expando locals private in declaration emit**

*Fix declaration emit so renamed locals for reserved-word expando members remain private while only their aliases are exported.*

 * (2 weeks ago) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65650](https://github.com/microsoft/TypeScript/pull/65650) (Closed, `Domain: Performance`, `For Backlog Bug`)

**Coalesce concurrent async source file requests**

*Coalesce concurrent async source-file requests by canonical path, while clearing failed in-flight entries to allow retries.*

 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65650#issuecomment-7120886375) **emerardd** said "@microsoft-github-policy-service agree"
 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65650#issuecomment-7317482590) **andrewbranch** said "Lint is failing"
 * **jakebailey** added label `Domain: Performance`

### [PR microsoft/TypeScript#65664](https://github.com/microsoft/TypeScript/pull/65664) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Cache the constraint of generic indexed access types**

*Cache constraints for generic indexed access types to avoid repeated union reconstruction and significantly improve type-checking performance.*

 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65664#issuecomment-7154226220) **typescript-automation[bot]** reported the requested performance-run results, including baseline-versus-PR compiler metrics
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65664#issuecomment-7154969544) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * (1 week ago) **RyanCavanaugh** closed the issue
 * **jakebailey** added label `Domain: Performance`

### [PR microsoft/TypeScript#65665](https://github.com/microsoft/TypeScript/pull/65665) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fix more LS escaping related bugs**

*Fix additional escaping-related bugs in LS across several areas, with isolated commits separating tests from implementation changes.*

 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7326718821) **DanielRosenwasser** said ""Escaping" == "qualifying"/"rewriting"?"
 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7326886642) **jakebailey** said "Sort of, it's more about "some text makes it into the user code via a completion or code action""
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7396991843) **DanielRosenwasser** said "Cherry pick this if you feel like it's good to go. I don't want to kick it off prematurely."
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7418825165) **jakebailey** said "Pulled out #65789 and #65790 which were found during this but are not exactly the kind of bug in this PR."
 * (today) **jakebailey** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7419344516) **jakebailey** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7419347062) **typescript-automation[bot]** reported that the release-7.1 cherry-pick build started and provided links to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7419500496) **typescript-automation[bot]** said "Hey, @jakebailey! I've created #65792 for you."

### [PR microsoft/TypeScript#65685](https://github.com/microsoft/TypeScript/pull/65685) (Closed, `Domain: Performance`, `For Backlog Bug`)

**Limit \-\-generateTrace display text to anonymous and literal types**

*Limit --generateTrace display text generation to anonymous object and literal types to prevent excessive memory use from resolving complex types.*

 * created by **MartinFerret**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (4 days ago) **jakebailey** closed the issue
 * **jakebailey** added label `Domain: Performance`

### [Issue microsoft/TypeScript#65694](https://github.com/microsoft/TypeScript/issues/65694) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**Regression from 6\.0: inside a namespace, a lowercase JSX tag is emitted as the namespace member of the same name \(\`\<label\>\` becomes \`createElement\(App\.label\)\`\)**

*TypeScript 7.x regresses JSX emission inside namespaces by resolving lowercase intrinsic tags to same-named namespace members instead of string element names.*

 * (2 days ago) **RyanCavanaugh** set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65723](https://github.com/microsoft/TypeScript/pull/65723) (Open, `Domain: Performance`, `For Uncommitted Bug`)

**fix\(48431\): skip node\_modules probes for URI\-like module names**

*Skip node_modules and typings filesystem probes for URI-like module names such as `node:fs` across all module resolution entry points.*

 * created by **smg99**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65723#issuecomment-7433875070) **smg99** merged the latest `main`, preserved the URI-skip clarification and shared helper usage, confirmed the focused test passed, and noted that #48431 remained unmilestoned and uncommitted

### [Issue microsoft/TypeScript#65730](https://github.com/microsoft/TypeScript/issues/65730) (Closed, `Bug`)

**Scanner treats \`U\+0085\` and \`U\+200B\` as whitespace, but ECMAScript doesn't**

*TypeScript incorrectly recognizes U+0085 (NEL) and U+200B (zero-width space) as whitespace instead of reporting TS1127 invalid-character errors.*

 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7282994376) **camc314** said "@RyanCavanaugh I didn't use AI to create this issue? I hand wrote and triaged based on my findings in https://github.com/oxc-project/oxc/pull/30581"
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7283224134) **RyanCavanaugh** said "@camc314 you have super-human levels of "additional information" 😅"
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65730#issuecomment-7283225357) **MartinJohns** said "Camerons response almost looks like a human wrote it. Amazing!"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65731](https://github.com/microsoft/TypeScript/issues/65731) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**Declaration emit produces a syntax error \(\`export default namespace\`\) for expando members of a JS \`export default class\`**

*TypeScript declaration emit incorrectly generates invalid `export default namespace` syntax for static members on JavaScript default-exported classes.*

 * (4 days ago) **RyanCavanaugh** set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * [today](https://github.com/microsoft/TypeScript/issues/65731#issuecomment-7420096380) **theemaskedbandit** reported reproducing the issue on TypeScript 7.0.2 and 7.2.0-dev, and provided a workaround that emitted valid declarations and passed consumer type-checking
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65733](https://github.com/microsoft/TypeScript/pull/65733) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Fix invalid \`export default namespace\` in declaration emit for expandos on JS \`export default class\`**

*Fix declaration emit for expandos on default-exported JavaScript classes to avoid generating invalid `export default namespace` syntax.*

 * (4 days ago) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65734](https://github.com/microsoft/TypeScript/pull/65734) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fast\-reject string/template literals against template literal targets**

*Short-circuit definitely unrelated string and concrete template literals against template targets to reduce unnecessary inference, cache growth, allocations, and checking time.*

 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7286735568) **typescript-automation[bot]** reported the requested performance run results, including baseline-to-PR compiler comparisons
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7287916039) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * (4 days ago) **jakebailey** closed the issue
 * **jakebailey** added label `Domain: Performance`

### [PR microsoft/TypeScript#65736](https://github.com/microsoft/TypeScript/pull/65736) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update PGO file**

*Update the PGO file using the latest output from the TypeScript benchmarking workflow.*

 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65736#issuecomment-7288116858) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65736#issuecomment-7289178430) **typescript-automation[bot]** provided the requested performance run results, showing no significant changes in the reported compiler metrics
 * (4 days ago) **jakebailey** closed the issue
 * **jakebailey** added label `Domain: Performance`

### [Issue microsoft/TypeScript#65744](https://github.com/microsoft/TypeScript/issues/65744) (Open, `Bug`, `Crash`)

**Declaration emit crashes on an imported class indexed by a computed unique\-symbol static**

*Declaration emit crashes when serializing an imported class indexed by a computed unique-symbol static, producing an unresolved or invalid declaration.*

 * created by **jakebailey**
 * **jakebailey** added label `Crash`
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65746](https://github.com/microsoft/TypeScript/pull/65746) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Ignore skipped default library weight in checker partitioning**

*Assign zero partitioning weight to unchecked default library files to reduce checker performance costs from skipped-file handling.*

 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7297215991) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7297307733) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR comparison data
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7298242158) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * **jakebailey** added label `Domain: Performance`

### [Issue microsoft/TypeScript#65747](https://github.com/microsoft/TypeScript/issues/65747) (Closed, `Bug`, `Domain: Declaration Emit`, **RyanCavanaugh**, **Copilot**)

**tsgo: panic "Unhandled top\-level node in declaration emit: KindBindingElement" when a destructured binding shadowing a function gets a property assignment**

*TypeScript 7’s declaration emitter panics on a destructured binding shadowing a function when the binding receives a property assignment.*

 * (2 days ago) **RyanCavanaugh** set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65751](https://github.com/microsoft/TypeScript/issues/65751) (Closed, `External`)

**TS7 LSP: closing one URI of a file drops the open text of another URI naming the same file \(file:///D:/… and file:///d:/…\)**

*TS7 mishandles case-variant Windows file URIs, so closing one URI removes another’s open overlay and causes crashes or stale text.*

 * created by **YevheniiKotyrlo**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65751#issuecomment-7353458342) **RyanCavanaugh** explained that the host should use a consistent URI, keep one open document buffer, and send `didClose` only after the final editor session closes it; argued that crashing appropriately signals a spec-violating client
 * **RyanCavanaugh** added label `External`
 * [today](https://github.com/microsoft/TypeScript/issues/65751#issuecomment-7428980644) **github-actions[bot]** said "This issue has been marked as "External" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [PR microsoft/TypeScript#65760](https://github.com/microsoft/TypeScript/pull/65760) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Respect lexical shadowing when binding expando assignments**

*Fix expando assignment binding to respect lexical shadowing and prevent declaration-emit panics, including incremental noEmit signature generation.*

 * **typescript-automation[bot]** added label `Author: Team`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65760#issuecomment-7360303541) **RyanCavanaugh** questioned whether `lookupName` was actually the broken function and asked for the assumptions behind the fix to be reconsidered
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65760#issuecomment-7360373104) **Copilot** clarified that `lookupName` handled expando-only resolution, identified the defect in the caller’s skipped loop-scope probe, and confirmed the patch corrected that search without affecting general identifier resolution
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65762](https://github.com/microsoft/TypeScript/pull/65762) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Avoid qualifying intrinsic JSX tag names**

*Prevent intrinsic JSX tag names from being namespace-qualified while preserving qualification for components and JSX expressions across runtime modes.*

 * (2 days ago) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65764](https://github.com/microsoft/TypeScript/pull/65764) (Closed, `Author: Team`, `For Backlog Bug`, **RyanCavanaugh**)

**Don't treat U\+0085 and U\+200B as whitespace**

*Correct whitespace handling by excluding U+0085 NEXT LINE and U+200B ZERO WIDTH SPACE from scanners, formatting, and JSX processing.*

 * (2 days ago) **typescript-automation[bot]** added labels `Author: Team`, `For Backlog Bug`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65775](https://github.com/microsoft/TypeScript/issues/65775) (Open, `Bug`)

**\-\-rewriteRelativeImportExtensions helpers not emitted for global/script files**

*The --rewriteRelativeImportExtensions option fails to emit its helper or rewrite dynamic imports in global or script files.*

 * created by **DanielRosenwasser**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65776](https://github.com/microsoft/TypeScript/pull/65776) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Skip return\-type inference once parameters infer all type arguments**

*Skip return-type inference when parameter inference has resolved all type arguments, preventing spurious recursion errors and improving checker performance.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7392520987) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7392652041) **jakebailey** said "Followup was a bad term, I should have said "found while looking at", because this fell out of a profile on a test of interest (complexRecursiveCollections)."
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7393773789) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65777](https://github.com/microsoft/TypeScript/pull/65777) (Closed, `Author: Team`, `For Backlog Bug`, **jakebailey**)

**Keep target type parameters when relating generic signatures**

*Preserve cloned target type parameters when relating generic signatures to prevent variable capture, constraint mismatches, and hidden type errors.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7392777912) **typescript-automation[bot]** provided the requested performance benchmark results for the pull request
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7392950820) **jakebailey** said "I'll note that #65776 basically cancels out the increases above"
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7393941706) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7417473799) **ahejlsberg** mentioned that #18279 originated from prelude.ts, which still compiled after minor adjustments, and reported that the PR nearly halved check time from 2.25s to 1.28s, making the canonical signature optimization less beneficial.
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7419161802) **jakebailey** said "I tested the codebases from that issue, and they all improved, yeah. Maybe better caching because we don't replace things?"
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65778](https://github.com/microsoft/TypeScript/pull/65778) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**astnav: Expand coverage, remove Node dependency, fix bugs**

*Expand astnav token-navigation baselines, remove Node-dependent testing, and fix two bugs revealed by JSX and JSDoc coverage.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65781](https://github.com/microsoft/TypeScript/issues/65781) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**Assertion failure for document highlights on decorator preceding non\-class expression**

*Document highlight requests trigger an assertion failure when a decorator precedes a non-class expression.*

 * created by **DanielRosenwasser**
 * (today) **RyanCavanaugh** added label `Bug`, and assigned to **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65782](https://github.com/microsoft/TypeScript/issues/65782) (Open, `Bug`)

**Missing \`WebAssembly\.Suspending\` and \`WebAssembly\.promising\`**

*Add TypeScript declarations for WebAssembly.Suspending and WebAssembly.promising, including support in instantiateStreaming import objects.*

 * created by **loynoir**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, assigned to **Copilot**, **RyanCavanaugh**, and unassigned **RyanCavanaugh**, **Copilot**

### [Issue microsoft/TypeScript#65785](https://github.com/microsoft/TypeScript/issues/65785) (Open, `Bug`)

**Auto\-import offers an export twice when a module augmentation with a non\-relative name declares it too**

*Auto-import completions duplicate exports when a non-relative module augmentation redeclares a name exported by the augmented module.*

 * created by **johnsoncodehk**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65787](https://github.com/microsoft/TypeScript/issues/65787) (Closed)

**"Extract to constant" is offered on a literal type inside a conditional type and produces TS2749**

*“Extract to constant” is incorrectly offered for literal types in conditional types, generating an invalid value reference and TS2749.*

 * created by **wjccst**
 * [today](https://github.com/microsoft/TypeScript/issues/65787#issuecomment-7425544149) **RyanCavanaugh** said "This doesn't meet the bar for a 6.0 patch release"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65788](https://github.com/microsoft/TypeScript/issues/65788) (Closed)

**Function overloading via interface breaks when return types vary**

*TypeScript reports an error when implementing interface function overloads whose signatures have differing return types.*

 * created by **KDean-Dolphin**
 * [today](https://github.com/microsoft/TypeScript/issues/65788#issuecomment-7417693970) **MartinJohns** said "Duplicate of #47669."
 * [today](https://github.com/microsoft/TypeScript/issues/65788#issuecomment-7418088057) **KDean-Dolphin** said "@MartinJohns Thanks, definitely a duplicate. Closing, as at least it's linked there."
 * (today) **KDean-Dolphin** closed the issue

### [PR microsoft/TypeScript#65789](https://github.com/microsoft/TypeScript/pull/65789) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Quote import attributes when grouping imports to organize**

*Quote import attribute names and values when generating grouping keys to prevent distinct imports from being incorrectly merged.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [PR microsoft/TypeScript#65790](https://github.com/microsoft/TypeScript/pull/65790) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Name unique\-symbol mapped members with computed names**

*Fix mapped members keyed by unique symbols to use computed symbol names and add imports when symbols originate from other modules.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [PR microsoft/TypeScript#65791](https://github.com/microsoft/TypeScript/pull/65791) (Open, `Author: Team`, `For Uncommitted Bug`, `dependencies`, `javascript`)

**Bump cross\-spawn from 7\.0\.6 to 7\.1\.2**

*Upgrade cross-spawn from 7.0.6 to 7.1.2 to address a Windows command injection vulnerability and batch-file execution fixes.*

 * created by **dependabot[bot]**
 * (today) **dependabot[bot]** added labels `dependencies`, `javascript`
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65792](https://github.com/microsoft/TypeScript/pull/65792) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65665 \(Fix more LS escaping related bugs\) into release\-7\.1**

*Requests cherry-picking PR #65665, which fixes additional language-server escaping bugs, into the release-7.1 branch.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65793](https://github.com/microsoft/TypeScript/pull/65793) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Add \`WebAssembly\.Suspending\`, \`WebAssembly\.promising\`, and \`WebAssembly\.SuspendError\` to DOM and WebWorker libs**

*Add WebAssembly JSPI declarations, including Suspending, SuspendError, promising, and updated ImportValue types, to DOM and WebWorker libraries.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65793#issuecomment-7425526092) **RyanCavanaugh** suggested moving the definition to the DOM generator repository and branding the interface as "WebAssembly.Suspending"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65794](https://github.com/microsoft/TypeScript/issues/65794) (Open, `Bug`)

**typescript/sync 7\.1\.0\-beta exposes JSDoc type as a JavaScript method body**

*TypeScript 7.1.0-beta incorrectly exposes a JSDoc type annotation as a JavaScript method body, causing AST visitors to fail.*

 * created by **devin-ai-integration[bot]**

### [Issue microsoft/TypeScript#65795](https://github.com/microsoft/TypeScript/issues/65795) (Open, `Bug`)

**\`tsc \-\-showConfig\` fails with TS18068 when tsconfig\.json has \`contentMappers\`**

*Fix `tsc --showConfig` to process `contentMappers` without requiring `--runExternalCode`, avoiding TS18068 and preserving resolved configuration output.*

 * created by **colinhacks**

### [PR microsoft/TypeScript#65796](https://github.com/microsoft/TypeScript/pull/65796) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Keep decorator expressions in the AST when no class expression follows**

*Preserve decorator expressions in the AST when decorator syntax is not followed by a class expression, preventing parser navigation crashes.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65797](https://github.com/microsoft/TypeScript/issues/65797) (Open, **johnfav03**)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors detected while analyzing 300 popular TypeScript repositories, with 11 showing interesting changes.*

 * created by **typescript-automation[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425646756) **typescript-automation[bot]** reported a panic while handling textDocument/diagnostic, including a Chart.js reproduction and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425647772) **typescript-automation[bot]** reported a panic in `textDocument/implementation` during cross-project handling caused by an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425648856) **typescript-automation[bot]** reported a TypeScript compiler panic caused by a debug assertion failure and included a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425649948) **typescript-automation[bot]** reported a panic in textDocument/formatting caused by a failed “Token end is child end” assertion
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425651038) **typescript-automation[bot]** reported a panic during `textDocument/formatting` caused by the assertion failure “Token end is child end”
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425651999) **typescript-automation[bot]** reported a panic during cross-project handling in the TypeScript language service, caused by an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425653047) **typescript-automation[bot]** reported a premature server connection closure affecting the mpvue repository and provided error details, request logs, artifacts, and reproduction steps
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425654055) **typescript-automation[bot]** reported a panic during textDocument/completion caused by an unexpected KindCallExpression trivia state, including a stack trace and affected repository
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425655095) **typescript-automation[bot]** reported a panic in `textDocument/implementation` during cross-project handling, caused by an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425656117) **typescript-automation[bot]** reported a panic in the custom/textDocument/sourceDefinition handler caused by an unexpected AST trivia relationship, affecting the phaserjs/phaser repository and providing raw error and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425657157) **typescript-automation[bot]** reported a panic in the TypeScript language server while handling `textDocument/documentHighlight`, including a stack trace and affected repository artifact details

### [PR microsoft/TypeScript#65798](https://github.com/microsoft/TypeScript/pull/65798) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Generate SetParentInImmediateChildren to avoid ForEachChild closures**

*Optimize parent assignment by generating SetParentInImmediateChildren, eliminating unnecessary child traversal, indirect calls, and the final parser closure.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65798#issuecomment-7426860463) **ahejlsberg** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65798#issuecomment-7426862340) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65798#issuecomment-7427689701) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR comparison data

### [PR microsoft/TypeScript#65799](https://github.com/microsoft/TypeScript/pull/65799) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Generate direct bindEachChild traversal to avoid ForEachChild closures**

*Generate direct bindEachChild traversal and conditional-branch binding to eliminate per-child closure and indirect-call overhead.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65799#issuecomment-7426872345) **ahejlsberg** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65799#issuecomment-7426874063) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65799#issuecomment-7428011645) **typescript-automation[bot]** provided the requested performance results comparing the baseline and pull request, including compiler metrics

### [PR microsoft/TypeScript#65800](https://github.com/microsoft/TypeScript/pull/65800) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Bind in parallel more efficiently**

*Optimize unordered parallel binding to reduce goroutine overhead and improve bind performance, particularly in VS Code.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65800#issuecomment-7427351981) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65800#issuecomment-7427353641) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65800#issuecomment-7428836336) **typescript-automation[bot]** provided the requested performance run results, showing no significant changes in the reported compiler metrics

### [PR microsoft/TypeScript#65801](https://github.com/microsoft/TypeScript/pull/65801) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Resolve repeat imports inline in filesParser\.start**

*Optimize filesParser.start by reusing existing task data for repeated imports instead of allocating and queuing redundant jobs.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65801#issuecomment-7427353221) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65801#issuecomment-7427354973) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65801#issuecomment-7428446285) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR

### [PR microsoft/TypeScript#65802](https://github.com/microsoft/TypeScript/pull/65802) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Look up known directory symlinks by ancestor path**

*Optimize node_modules symlink detection by tracking symlink existence atomically and checking directory ancestors directly instead of scanning all known symlinks.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65802#issuecomment-7427355197) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65802#issuecomment-7427356655) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65802#issuecomment-7429100708) **typescript-automation[bot]** reported the requested performance run results comparing the baseline and pull request

### [PR microsoft/TypeScript#65803](https://github.com/microsoft/TypeScript/pull/65803) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Add string\-literal fast path in CompareTypes**

*Optimize CompareTypes by directly comparing pairs of string literal types instead of invoking the full type-comparison dispatch.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65803#issuecomment-7427356470) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65803#issuecomment-7427358893) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65803#issuecomment-7429838031) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR

### [PR microsoft/TypeScript#65804](https://github.com/microsoft/TypeScript/pull/65804) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Reuse template literal scratch buffer on Checker**

*Optimize template literal type checking by reusing a checker scratch buffer and extracting span handling to eliminate per-call allocations.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65804#issuecomment-7427357684) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65804#issuecomment-7427359894) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65804#issuecomment-7429327114) **typescript-automation[bot]** reported that the requested performance run results were available and included compiler benchmark comparisons

### [PR microsoft/TypeScript#65805](https://github.com/microsoft/TypeScript/pull/65805) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Reuse contextual type from const\-context checks**

*Optimize const-context checking by reusing the computed contextual type and adding early exits in `isConstTypeVariable`.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65805#issuecomment-7427359045) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65805#issuecomment-7427360900) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65805#issuecomment-7428642157) **typescript-automation[bot]** provided the requested performance comparison results for the pull request

### [PR microsoft/TypeScript#65806](https://github.com/microsoft/TypeScript/pull/65806) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Store PagedLinkStore page values inline**

*Store PagedLinkStore values inline in 64-entry pages with a presence bitmask, eliminating pointer indirection and separate Arena allocations.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65806#issuecomment-7427360433) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65806#issuecomment-7427362313) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65806#issuecomment-7429613291) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR

### [PR microsoft/TypeScript#65807](https://github.com/microsoft/TypeScript/pull/65807) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Avoid recursive closure allocation in hasBaseType**

*Optimize `hasBaseType` by checking direct base types inline and using a non-allocating helper for deeper inheritance chains.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65807#issuecomment-7427361568) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65807#issuecomment-7427363365) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65807#issuecomment-7430686351) **typescript-automation[bot]** provided the requested performance run results to @jakebailey

### [PR microsoft/TypeScript#65808](https://github.com/microsoft/TypeScript/pull/65808) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Sort symbols by precomputed file\-index and position keys**

*Optimize symbol sorting by precomputing packed file-index and position keys instead of repeatedly resolving source files during comparisons.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65808#issuecomment-7427363061) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65808#issuecomment-7427365017) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65808#issuecomment-7430317485) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and pull request

### [PR microsoft/TypeScript#65809](https://github.com/microsoft/TypeScript/pull/65809) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Switch checker\-lifetime arenas to LargeArena **

*Switch checker-lifetime arenas from the default 512-byte Arena to 32 KiB LargeArena chunks to reduce allocations during checking.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65809#issuecomment-7427364403) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65809#issuecomment-7427366508) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65809#issuecomment-7430503814) **typescript-automation[bot]** provided the requested performance-run results, showing unchanged compiler metrics and a 0.91% increase in memory usage

### [PR microsoft/TypeScript#65810](https://github.com/microsoft/TypeScript/pull/65810) (Open, `Author: Team`, `For Uncommitted Bug`, **johnfav03**)

**Automate serverlogs triage and repro**

*Add resumable server-error triage automation for artifact collection, deduplication, reproduction, verification, and gated issue publication.*

 * created by **johnfav03**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **johnfav03**

### [PR microsoft/TypeScript#65811](https://github.com/microsoft/TypeScript/pull/65811) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Avoid zeroing unused Relater fields in putRelater**

*Optimize putRelater to avoid zeroing unused Relater fields, improving performance and reducing unnecessary work.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65811#issuecomment-7427366316) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65811#issuecomment-7427368320) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65811#issuecomment-7430052390) **typescript-automation[bot]** reported the requested performance run results, including baseline-versus-PR compiler metrics

### [PR microsoft/TypeScript#65812](https://github.com/microsoft/TypeScript/pull/65812) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Add new optimized map types for checker caches / sets**

*Add optimized map types for checker caches and union type ID sets to reduce hashing overhead and improve performance.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65812#issuecomment-7427367515) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65812#issuecomment-7427369897) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65812#issuecomment-7431072343) **typescript-automation[bot]** reported the requested performance run results, including a measurable memory increase in the pull request benchmark

### [PR microsoft/TypeScript#65813](https://github.com/microsoft/TypeScript/pull/65813) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Delete redundant unit tests and convert some to baseline tests**

*Remove redundant unit tests and convert suitable cases to compiler or fourslash baseline tests without reducing code coverage.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65814](https://github.com/microsoft/TypeScript/pull/65814) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Optimize relation keys into a custom table**

*Optimize relation keys using a custom map to avoid double hashing and improve benchmarked performance by approximately 2%.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65814#issuecomment-7427369027) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65814#issuecomment-7427370991) **typescript-automation[bot]** started the performance test job and linked to its build status and results
 * [today](https://github.com/microsoft/TypeScript/pull/65814#issuecomment-7430915619) **typescript-automation[bot]** provided the requested performance comparison results, including compiler metrics and a 6.39% reduction in memory usage

### [PR microsoft/TypeScript#65815](https://github.com/microsoft/TypeScript/pull/65815) (Open, `Author: Team`, `For Uncommitted Bug`, **iisaduan**)

**Add missing methods to Language service api**

*Add numerous missing methods to the LanguageService API, covering diagnostics, navigation, refactoring, formatting, completions, and source mapping.*

 * created by **iisaduan**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **iisaduan**
 * [today](https://github.com/microsoft/TypeScript/pull/65815#issuecomment-7428932984) **andrewbranch** explained that the language service should expose functions powering its LSP features rather than pursue exact TS 6 compatibility, allowing different return types and avoiding code needed only for API compatibility

### [Issue microsoft/TypeScript#65816](https://github.com/microsoft/TypeScript/issues/65816) (Open, **johnfav03**)

**\[ServerErrors\]\[TypeScript\] main**

*TypeScript’s main branch produced server errors while analyzing 300 popular repositories, with many timeouts and unknown failures.*

 * created by **typescript-automation[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428044449) **typescript-automation[bot]** reported a compiler panic caused by a path containing a URL query or fragment
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428045556) **typescript-automation[bot]** reported a panic in `textDocument/formatting` caused by a failed “Token end is child end” assertion
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428046576) **typescript-automation[bot]** reported a panic in textDocument/documentHighlight caused by an unexpected KindIdentifier in KindCallExpression trivia, including a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428047541) **typescript-automation[bot]** reported a panic in textDocument/documentHighlight caused by an unexpected KindIdentifier in KindCallExpression trivia and included the stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428048497) **typescript-automation[bot]** reported a panic in the textDocument/implementation request during cross-project handling caused by an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428049378) **typescript-automation[bot]** reported a panic in `textDocument/formatting` caused by a failed “Token end is child end” assertion
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428050240) **typescript-automation[bot]** reported a panic in `textDocument/typeDefinition` caused by an unexpected `KindArrayLiteralExpression` trivia state and provided affected-repository artifacts and replay commands
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428051130) **typescript-automation[bot]** reported a panic in `textDocument/definition` caused by an unexpected `KindIdentifier` in `KindBinaryExpression` trivia, with an affected repository and replay artifacts provided
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428052030) **typescript-automation[bot]** reported a textDocument/definition panic involving KindAwaitExpression and provided affected-repository replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428052914) **typescript-automation[bot]** reported a panic in textDocument/implementation during cross-project handling involving an unexpected AST node kind
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428053770) **typescript-automation[bot]** reported a panic in `textDocument/formatting` caused by the failed assertion “Token end is child end”
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428054634) **typescript-automation[bot]** reported a panic in textDocument/implementation during cross-project handling caused by an unexpected AST node kind
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428055560) **typescript-automation[bot]** reported a panic during cross-project textDocument/references handling, including a stack trace and an unexpected AST trivia error
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428056523) **typescript-automation[bot]** reported a nil-pointer panic in the server while handling a textDocument/diagnostic request and provided a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428057434) **typescript-automation[bot]** reported a textDocument/hover panic involving unexpected AST trivia and provided affected repository details, stack trace, and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428058367) **typescript-automation[bot]** reported a panic while handling a textDocument/hover request in HeyPuter/puter, including a stack trace, affected file position, and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428059266) **typescript-automation[bot]** reported a panic while handling `textDocument/hover` for sequelize/sequelize, including a stack trace and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428060244) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely for Rocket.Chat and provided affected-repository details, artifacts, recent requests, and reproduction steps
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428061136) **typescript-automation[bot]** reported a panic in `textDocument/completion` caused by an unexpected `KindIdentifier` in `KindCallExpression` trivia, including a stack trace and an affected repository
 * [today](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428062047) **typescript-automation[bot]** reported a panic in cross-project textDocument/implementation handling caused by an unexpected AST trivia kind

### [Issue microsoft/TypeScript#65817](https://github.com/microsoft/TypeScript/issues/65817) (Open, `Needs Investigation`, **ahejlsberg**)

**\#65617 causes excessive instantiations and TS2589/TS2590 in nested generic calls**

*Regression #65617 causes excessive generic instantiations, slower checking, and TS2589/TS2590 errors in nested generic calls with union types.*

 * created by **maschwenk**

### [PR microsoft/TypeScript#65818](https://github.com/microsoft/TypeScript/pull/65818) (Open, `Domain: Performance`, `For Uncommitted Bug`)

**Skip deferred conditional types in return\-mapper contextual types**

*Avoid eagerly expanding deferred conditional types without instantiable branches in return-mapper contextual types to prevent excessive union complexity and compiler errors.*

 * created by **maschwenk**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **jakebailey** added label `Domain: Performance`

### [Issue microsoft/TypeScript#65819](https://github.com/microsoft/TypeScript/issues/65819) (Open, `Bug`)

**JSDoc auto\-import use import type syntax in content\-mapper file**

*JSDoc auto-imports in content-mapped files incorrectly generate TypeScript-only imports instead of JavaScript-compatible `import()` type references.*

 * created by **jasonlyu123**

### [PR microsoft/TypeScript#65820](https://github.com/microsoft/TypeScript/pull/65820) (Open, `For Backlog Bug`)

**fix\(55825\): rebase inherited paths in \-\-showConfig**

*Fix `--showConfig` to rebase inherited `paths` mappings relative to the consuming configuration while preserving wildcard and absolute entries.*

 * created by **smg99**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [Issue microsoft/TypeScript#65821](https://github.com/microsoft/TypeScript/issues/65821) (Open, `Bug`)

**Nil pointer crash in \`checkSpreadPropOverrides\` spreading a class instance whose base is \`typeof\` a namespace with \`export type \*\`**

*TypeScript crashes with a nil-pointer dereference when spreading a class instance extending a constructor typed as a namespace with `export type *`.*

 * created by **maschwenk**

### [PR microsoft/TypeScript#65822](https://github.com/microsoft/TypeScript/pull/65822) (Open, `For Backlog Bug`)

**fix\(51782\): treat bare \. and \.\. as relative extends paths**

*Treat bare "." and ".." in tsconfig extends paths as relative filesystem paths instead of module or configuration lookups.*

 * created by **smg99**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65823](https://github.com/microsoft/TypeScript/pull/65823) (Open, `For Backlog Bug`)

**Fix crash on inherited \`export type \*\` members**

*Fix a crash when accessing inherited `export type *` members by ensuring type-only exports are included in module layout lookup.*

 * created by **maschwenk**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65824](https://github.com/microsoft/TypeScript/issues/65824) (Open, `Domain: Performance`, `Possible Improvement`)

**\`transpileModule\` through \`typescript/sync\` is ~20% slower per call in 7\.1\.1\-rc than in 7\.1\.0\-beta**

*`transpileModule` calls through `typescript/sync` are approximately 20% slower in TypeScript 7.1.1-rc than 7.1.0-beta, impacting ts-loader cold-build performance.*

 * created by **johnnyreilly**

