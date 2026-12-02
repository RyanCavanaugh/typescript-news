# Report for 2026-11-25 (Wednesday, November 25th, 2026)

21 different users commented on 80 different issues.

## Recommended Actions

 * Moderation
    * @vitaly-t posted content requiring moderation (Decision-1 score 0.679) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194195923)
    * @bathan posted content requiring moderation (Decision-1 score 0.245) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194824241)
    * @314systems posted content requiring moderation (Decision-1 score 0.469) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7195217877)
 * Response Recommended
    * @chharvey asked whether this would be developed in a future version after v7.1 in [microsoft/TypeScript#42734](https://github.com/microsoft/TypeScript/issues/42734#issuecomment-7181132822)
    * @vitaly-t asked about the current progress or status in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194195923)
    * @LukasTy provided an important use case and impact assessment for retaining `UnionType.getOrigin()` support in [microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7189518775)
    * @pyottamus asked whether they should document that the change occurred in 6.0.0-beta in [microsoft/TypeScript#65675](https://github.com/microsoft/TypeScript/issues/65675#issuecomment-7177637537)

## Activity Summary

### [Issue microsoft/TypeScript#26914](https://github.com/microsoft/TypeScript/issues/26914) (Open, `Bug`, `Domain: check: Control Flow`, `Cursed?`)

**Control flow analysis should "work" in unreachable code**

*TypeScript should perform control-flow narrowing in unreachable code instead of reporting impossible errors after an unconditional return.*

 * [1.8 years ago](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-2613114032) **RyanCavanaugh** explained why unreachable code should still be analyzed and recommended using an unrecognized control-flow construct for debugging
 * **RyanCavanaugh** added label `Domain: Control Flow`
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-7080495698) **Plecra** outlined a proposition-based control-flow and reachability analysis model for TypeScript type checking, including how unreachable code could be represented
 * **RyanCavanaugh** added label `Cursed?`
 * [today](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-7170655935) **RyanCavanaugh** explained that `where false` does not establish the type of `x`, challenged the proposed reasoning around unreachable code and `HasFoo`, and clarified that the unresolved case involves a preceding `typeof` check and preserving narrowing after an unconditional return

### [Issue microsoft/TypeScript#42734](https://github.com/microsoft/TypeScript/issues/42734) (Open, `Bug`, `Rescheduled`, `Domain: classes`, **RyanCavanaugh**, **Copilot**)

**TS18030: An optional chain cannot contain private identifiers**

*TypeScript 4.1.3 incorrectly reports TS18030 when optional chaining accesses a private class field.*

 * [2 years ago](https://github.com/microsoft/TypeScript/issues/42734#issuecomment-2420675113) **Psychpsyo** said "I have opened a PR to fix this, it is #60263"
 * **RyanCavanaugh** added label `Domain: classes`
 * **jakebailey** removed label `Fix Available`
 * [today](https://github.com/microsoft/TypeScript/issues/42734#issuecomment-7181132822) **chharvey** said "Will this be developed in a future version after v7.1?"

### [Issue microsoft/TypeScript#63132](https://github.com/microsoft/TypeScript/issues/63132) (Closed, `Bug`, **ahejlsberg**)

**Regression: Mapped types are no longer homomorphic when wrapped in certain conditional types**

*Mapped types wrapped in certain conditional types lose homomorphic behavior, incorrectly producing object properties instead of preserving primitive types.*

 * [40 weeks ago](https://github.com/microsoft/TypeScript/issues/63132#issuecomment-3898262132) **aweebit** provided a real-world TypeScript example showing that DeepOptionalize incorrectly expanded an array into an object containing array methods
 * (40 weeks ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **ahejlsberg**
 * (later) **ahejlsberg** added label `Bug`, and removed label `Needs Investigation`
 * (later) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7047585063) **heXaCo0l** said "@DanielRosenwasser any update on the plan ? "
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7061436783) **remcohaszing** mentioned that a release candidate was reportedly planned for December 1 and a stable release for the second week of December, while noting the information was unconfirmed
 * [yesterday](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7131617043) **sanbei101** said "Is it almost ready to be released?"
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194195923) **vitaly-t** asked whether the project was ready yet
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194824241) **bathan** expressed excitement about the upcoming release
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7195217877) **314systems** said "I think we've accidentally launched a DDoS (Distributed Denial of Shipping) attack on the TypeScript team."

### [PR microsoft/TypeScript#63905](https://github.com/microsoft/TypeScript/pull/63905) (Closed, `For Uncommitted Bug`, **ahejlsberg**)

**Fixed mapped types not being considered as homomorphic with substitution constraints**

*Fix mapped types with substitution constraints so they are correctly recognized as homomorphic and distributive in conditional type branches.*

 * **typescript-automation[bot]** assigned to **ahejlsberg**
 * [13 weeks ago](https://github.com/microsoft/TypeScript/pull/63905#issuecomment-5357489603) **jakebailey** said "Can type-fest be changed regardless?"
 * [13 weeks ago](https://github.com/microsoft/TypeScript/pull/63905#issuecomment-5357799223) **Andarist** confirmed that type-fest could be changed and said they would open a follow-up PR shortly
 * (later) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533) (Closed, `API Request`, **andrewbranch**)

**\[API\] Expose some type checker features  that were available in TS6**

*Expose four TypeScript checker APIs for union origins, symbol formatting, unique symbol names, and conditional-type infer parameters.*

 * (8 weeks ago) **RyanCavanaugh** added label `API Request`, set milestone to `TypeScript 7.1.0 Beta`, and assigned to **andrewbranch**
 * [later](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7189518775) **LukasTy** described how the docs extractor uses `UnionType.getOrigin()` to preserve union alias names, reported that removing it changes 13 of 61 API reference pages and can produce incorrect output, and noted that the proposed `getOrigin()` shape supports their use case

### [PR microsoft/TypeScript#64729](https://github.com/microsoft/TypeScript/pull/64729) (Open, `Domain: Performance`, `For Milestone Bug`, **gabritto**)

**Dedupe identical object literal types before subtype reduction**

*Deduplicate identical object literal types before union subtype reduction to prevent checker blow-ups and false TS2590 errors on large JSON arrays.*

 * [1 month ago](https://github.com/microsoft/TypeScript/pull/64729#issuecomment-6363202221) **gadcam** said "@jakebailey The Oct 12 test run came back clean (perf neutral, DT / user tests / top400 unchanged). What do you think about this PR?"
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/64729#issuecomment-6420325668) **gadcam** explained that CI failures were caused by #64915, updated the code to use accessors, confirmed local tests and lint passed, and asked for CI approval again
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/64729#issuecomment-7176335666) **gabritto** said "@typescript-bot perf test this"
 * [today](https://github.com/microsoft/TypeScript/pull/64729#issuecomment-7176338378) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/64729#issuecomment-7177169560) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR

### [Issue microsoft/TypeScript#64758](https://github.com/microsoft/TypeScript/issues/64758) (Closed, `Bug`)

**TS7 LSP: documentHighlight returns nothing when the file path contains '@'**

*TS7 LSP documentHighlight returns no results when file paths contain unencoded `@` due to mismatched URI encoding.*

 * **RyanCavanaugh** added label `Bug`
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/64758#issuecomment-7094041981) **mhmdazkanfl** reproduced the Windows `textDocument/documentHighlight` issue with TypeScript 7.0.2, provided detailed environment and reproduction steps, and reported that Zed returned no highlights while VS Code returned three due to differences in Windows file URI encoding
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/64758#issuecomment-7094508196) **mhmdazkanfl** said "I want to open a pull request to fix this issue. The issue has no milestone. If the team wants a community pull request for this issue, can a maintainer assign the Backlog milestone?"
 * **RyanCavanaugh** added to milestone `Backlog`

### [Issue microsoft/TypeScript#64862](https://github.com/microsoft/TypeScript/issues/64862) (Closed, `Bug`)

**TS7 LSP: every didOpen rebuilds and deletes a non\-matching referenced project**

*TS7 LSP unnecessarily builds and deletes non-matching referenced projects on every didOpen, slowing file opening in solution-style configurations.*

 * created by **Kiborgik**
 * (5 weeks ago) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#64936](https://github.com/microsoft/TypeScript/pull/64936) (Closed, `Domain: Performance`, `For Backlog Bug`)

**Avoid rebuilding later LSP project references**

*Avoid repeatedly rebuilding later LSP project references when a clean loaded project already contains the opened file.*

 * **jakebailey** added label `Domain: Performance`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/64936#issuecomment-7144097438) **andrewbranch** said "@chengchuu can you take a look at the "previously missed issue" from the Copilot review? Looks plausible. Thanks!"
 * [yesterday](https://github.com/microsoft/TypeScript/pull/64936#issuecomment-7152406298) **chengchuu** mentioned that the follow-up preserved earlier `Find` positions for built projects, shared refreshes between paired `Find` and `Create` requests, and passed race tests and repository validation
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65064](https://github.com/microsoft/TypeScript/pull/65064) (Open, `Author: Team`, `For Milestone Bug`, `For Backlog Bug`, **jakebailey**)

**\[experiment\] fully order independent type checking**

*Overhauls type checking to produce consistent behavior regardless of traversal, file, cache, or cycle-processing order, with extensive randomized ordering tests.*

 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7116213900) **typescript-automation[bot]** reported changed user-test results for the `uglify-js` project, including a new TS2339 error and a missing TS2322 error in `compress.js`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7117256680) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7125492379) **typescript-automation[bot]** reported the requested performance results, including increased symbols and memory usage in the Compiler-Unions native benchmark
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7187070877) **jakebailey** said "@typescript-bot test it"
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7187072681) **typescript-automation[bot]** said "Hey @jakebailey, this PR is in an unmergable state, so is missing a merge commit to run against; please resolve conflicts and try again."
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7193604503) **jakebailey** said "@typescript-bot test it"
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7193606749) **typescript-automation[bot]** reported the statuses and result links for the requested automated test jobs
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7194275448) **typescript-automation[bot]** reported that the DT tests produced a branch-only TypeScript compile error in d3-selection at the specified test line
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7194331017) **typescript-automation[bot]** reported changed user-test results for the `uglify-js` project, including a new TS2339 error and a missing TS2322 error in `compress.js`
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7194727500) **typescript-automation[bot]** reported the requested performance results, including increased symbols and memory usage in the PR compared with the baseline
 * [later](https://github.com/microsoft/TypeScript/pull/65064#issuecomment-7195769616) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [Issue microsoft/TypeScript#65488](https://github.com/microsoft/TypeScript/issues/65488) (Open, `Needs Investigation`)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors detected while analyzing 300 popular TypeScript repositories, with 34 runs timing out or failing.*

 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65488#issuecomment-6866102902) **typescript-automation[bot]** reported a flaky panic while handling a `textDocument/diagnostic` request in the Chart.js repository and provided stack-trace, artifact, and replay details
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65488#issuecomment-6866103853) **typescript-automation[bot]** reported a premature server connection closure affecting tastejs/todomvc and provided request logs and reproduction steps
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65488#issuecomment-6866104730) **typescript-automation[bot]** reported a runtime slice-bounds panic during cross-project handling in the TypeScript language service
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65494](https://github.com/microsoft/TypeScript/issues/65494) (Open, `Needs Investigation`)

**\[ServerErrors\]\[TypeScript\] main**

*TypeScript’s main branch error-analysis run reported failures across 300 popular repositories, including timeouts, clone failures, and unknown errors.*

 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65494#issuecomment-6868346386) **typescript-automation[bot]** reported a panic in textDocument/completion when a path contained a URL query or fragment
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65494#issuecomment-6868347090) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition caused by a path containing a URL query or fragment
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65494#issuecomment-6868347832) **typescript-automation[bot]** reported that the TypeScript server closed prematurely while processing vercel/ai and provided replay artifacts and reproduction steps
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65568](https://github.com/microsoft/TypeScript/issues/65568) (Closed, `Bug`, `Domain: Performance`)

**7\.0 regression: \-\-generateTrace runs out of memory on type\-fest's merge\-deep\.d\.ts \(6 GB\+, 5\.9 needs 442 MB\)**

*TypeScript 7.0’s --generateTrace causes extreme memory usage and crashes when tracing type-fest’s merge-deep.d.ts, unlike 5.9.*

 * created by **MartinFerret**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Performance`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65581](https://github.com/microsoft/TypeScript/issues/65581) (Open, `Bug`, `Fixed`)

**TypeScript 7\.0\.2: Incorrect namespace qualification in import aliases \(import =\)**

*TypeScript 7.0.2 incorrectly emits unqualified namespace references for nested `import =` aliases, causing runtime `ReferenceError`s.*

 * created by **pirobox**
 * (today) **RyanCavanaugh** added labels `Bug`, `Fixed`
 * [today](https://github.com/microsoft/TypeScript/issues/65581#issuecomment-7173533692) **RyanCavanaugh** reported that the issue was fixed in the latest version by PR #64976

### [Issue microsoft/TypeScript#65596](https://github.com/microsoft/TypeScript/issues/65596) (Open, `Bug`, `Domain: Declaration Emit`)

**Declaration emit drops non\-identifier expando members of a \`const\` arrow function that also has identifier members**

*Declaration emit incorrectly drops non-identifier properties from const arrow functions when identifier expando members are also present.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65601](https://github.com/microsoft/TypeScript/issues/65601) (Open, `Bug`)

**7\.1: same package is installed twice in two connected project, TS sees only one \(get TS2883\)**

*TypeScript 7.1 incorrectly reports TS2883 when identical packages are installed in two connected projects and infers a non-portable declaration reference.*

 * created by **elevatebart**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65601#issuecomment-7114336876) **mrginglymus** said "I have a similar reproduction here https://github.com/mrginglymus/ts2883-regression (thanks to my toaster) - this time found because of a peer dependency on storybook, using yarn's pnpm linker."
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65611](https://github.com/microsoft/TypeScript/issues/65611) (Open, `Needs Investigation`)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors from analyzing 300 popular TypeScript repositories, with 16 interesting changes, 26 timeouts, and 30 unknown failures.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65611#issuecomment-7051285064) **typescript-automation[bot]** reported a panic in `textDocument/implementation` during cross-project handling, caused by an unexpected AST trivia kind
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65611#issuecomment-7051286013) **typescript-automation[bot]** reported a panic in the TypeScript language service while handling a cross-project textDocument/implementation request, involving unexpected AST trivia on a call expression
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65611#issuecomment-7051286913) **typescript-automation[bot]** reported a panic during cross-project handling in the TypeScript language service, involving an unexpected AST trivia kind and a references lookup stack trace
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65614](https://github.com/microsoft/TypeScript/issues/65614) (Open, `Needs More Info`)

**\[ServerErrors\]\[TypeScript\] main**

*TypeScript’s main branch produced server errors while analyzing 300 popular GitHub repositories, with most runs timing out or failing.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65614#issuecomment-7054078080) **typescript-automation[bot]** reported a panic in textDocument/implementation during cross-project handling involving an unexpected AST node kind
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65614#issuecomment-7054078767) **typescript-automation[bot]** reported a panic while handling a cross-project `textDocument/references` request, caused by an unexpected AST trivia kind
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65614#issuecomment-7054079535) **typescript-automation[bot]** reported a panic in `textDocument/formatting` caused by a failed `Token end is child end` assertion
 * **RyanCavanaugh** added label `Needs More Info`
 * [today](https://github.com/microsoft/TypeScript/issues/65614#issuecomment-7173560483) **RyanCavanaugh** requested reduced, self-contained reproductions for remaining crashes, including edit sequences and exact server commits, and noted that non-Babel causes might need separate issues

### [Issue microsoft/TypeScript#65615](https://github.com/microsoft/TypeScript/issues/65615) (Open, `Bug`, `Domain: Declaration Emit`)

**Declaration emit aliases an expando member to an out\-of\-scope or different identifier when the assigned value is an identifier**

*Declaration emit incorrectly aliases expando properties assigned from identifiers, producing out-of-scope or semantically wrong declarations instead of property types.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65620](https://github.com/microsoft/TypeScript/issues/65620) (Open, `Bug`, `Domain: Performance`)

**An assertion over a large union of string literals never finishes**

*TypeScript type checking hangs or scales quadratically when assertion narrowing intersects large unions of string literals with object types.*

 * created by **magurotuna**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Performance`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65623](https://github.com/microsoft/TypeScript/issues/65623) (Open, `Bug`, `Domain: Declaration Emit`)

**Panic during declaration emit with stripInternal on parenthesized or wrapped internal type**

*TypeScript crashes during declaration emit with `--stripInternal` when internal types are wrapped in parentheses or other type constructs.*

 * created by **ShakilUrRehman21**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65624](https://github.com/microsoft/TypeScript/pull/65624) (Open, `For Backlog Bug`)

**Fix panic during declaration emit with stripInternal on parenthesized and wrapped types**

*Prevent declaration emit panics by propagating stripped internal types through parenthesized, operator, and array type wrappers.*

 * created by **ShakilUrRehman21**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65625](https://github.com/microsoft/TypeScript/issues/65625) (Closed, `Needs Investigation`, **andrewbranch**)

**\[7\.1\] export ScriptTarget enum from typescript/sync and  typescript/async**

*Export the `ScriptTarget` enum from `typescript/sync` and `typescript/async` for consistent compiler options construction.*

 * created by **AviVahl**
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65625#issuecomment-7063494316) **AviVahl** said "FYI @andrewbranch, as you seem to be the one working on the API. 🙏 "
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**

### [Issue microsoft/TypeScript#65627](https://github.com/microsoft/TypeScript/issues/65627) (Open, `Bug`, `Domain: Declaration Emit`)

**Declaration emit omits \`resolution\-mode\` when an import type names a \`\.d\.cts\` file of a dual package from an ES module**

*Declaration emit in TypeScript 7.x omits the required `resolution-mode` when referencing `.d.cts` files from ES modules, producing incorrect or unresolvable types.*

 * created by **ktfth**
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65627#issuecomment-7073105902) **hkleungai** said "A duplicate of https://github.com/microsoft/typescript-go/issues/3657."
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65627#issuecomment-7085224726) **ktfth** acknowledged that the issue was a duplicate and thanked the commenter for pointing it out
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65628](https://github.com/microsoft/TypeScript/issues/65628) (Closed, `Bug`, `Domain: Declaration Emit`)

**Declaration emit drops nested destructured \`require\` bindings in JS \(\`const { b: { c } } = require\("\./m"\)\`\)**

*Declaration emit in TypeScript 7.x drops nested destructured CommonJS require bindings, producing invalid or incomplete `.d.ts` files.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65637](https://github.com/microsoft/TypeScript/issues/65637) (Open, `Bug`, `Domain: API`)

**Malformed UTF\-8 causes indices to be out of sync with the source text**

*Malformed UTF-8 in comments causes AST node positions and text extraction to misalign with the original source.*

 * created by **paldepind**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: API`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65638](https://github.com/microsoft/TypeScript/issues/65638) (Open, `Bug`, `Domain: LS: TSServer`)

**Opening or closing an unsaved dependency leaves stale diagnostics after a large file\-watch batch**

*Large file-watch batches cause stale diagnostics when an imported dependency is opened with unsaved changes or closed without saving.*

 * created by **mrousavy**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: LS: TSServer`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65639](https://github.com/microsoft/TypeScript/pull/65639) (Open, `Domain: Performance`, `Author: Team`, `For Backlog Bug`, **jakebailey**)

**Skip unrelated literal\-keyed constituents when narrowing**

*Optimize union narrowing by skipping unrelated literal-keyed constituents, preventing excessive structural checks and complexity errors with large literal unions.*

 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65639#issuecomment-7109560504) **jakebailey** said "Disappointingly not a perf win, but, oh well"
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65639#issuecomment-7110492448) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * **jakebailey** added label `Domain: Performance`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65640](https://github.com/microsoft/TypeScript/issues/65640) (Open, `Bug`, `Domain: JS Emit`)

**Downlevel \`super\` in static initializers loses \`this\` or emits an invalid assignment when the reference is parenthesized or has \`\!\`, \`as\` or \`satisfies\`**

*Downleveling parenthesized or type-asserted `super` references in static initializers loses method `this` binding and emits invalid assignments below ES2022.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JS Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65641](https://github.com/microsoft/TypeScript/issues/65641) (Open, `Bug`, `Domain: JS Emit`)

**Downlevel async methods lose \`this\` for \`super\.m\` tagged templates and for wrapped \`super\.m\(\)\` calls, and turn wrapped \`super\.x = v\` into a getter\-only write**

*Downleveling async methods mishandles wrapped or tagged super calls and assignments, losing the receiver and converting setter writes into getter-only errors.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JS Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65642](https://github.com/microsoft/TypeScript/issues/65642) (Open, `Bug`, `Domain: JS Emit`)

**Downlevel \`\#private\` destructuring targets and \`\+\+\`/\`\-\-\` operands emit invalid JS when wrapped in parentheses, \`\!\`, \`as\` or \`satisfies\`**

*Downleveling private-field destructuring assignments and update expressions wrapped in syntax constructs emits invalid JavaScript for ES2021 and earlier targets.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JS Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65643](https://github.com/microsoft/TypeScript/issues/65643) (Open, `Bug`, `Domain: JS Emit`)

**Downlevel class fields break \`\.name\`: anonymous classes with \`\#private\` members are named after the temp \(\`\_a\`\), and functions in field initializers get \`""\` or \`"value"\`**

*Downleveling anonymous classes with private fields and functions in class field initializers produces incorrect `.name` values instead of preserving ES2022 naming.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JS Emit`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65644](https://github.com/microsoft/TypeScript/issues/65644) (Open, `Bug`, `Domain: Parser`)

**Missing diagnostic for element access after an instantiation expression across a line break**

*TypeScript fails to diagnose element access after a newline-separated, unparenthesized instantiation expression, potentially changing optional-chain evaluation semantics.*

 * created by **magic-akari**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Parser`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65645](https://github.com/microsoft/TypeScript/pull/65645) (Open, `For Backlog Bug`)

**Report element access after an instantiation expression**

*Report TS1477 for non-optional element access after an unparenthesized instantiation expression across a line break.*

 * created by **magic-akari**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [PR microsoft/TypeScript#65649](https://github.com/microsoft/TypeScript/pull/65649) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Preserve text ranges on updated and cloned API nodes**

*Preserve source text ranges when updating or cloning AST nodes to retain shebangs and comments, while supporting suppression of outer clone comments.*

 * (2 days ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65651](https://github.com/microsoft/TypeScript/issues/65651) (Open, `Bug`, `Domain: Content Mappers`)

**tsc panics when a content mapper reports an option diagnostic for a \`contentMappers\` entry inherited through \`extends\`**

*TypeScript’s compiler crashes when a content mapper reports an invalid option for a contentMappers entry inherited through extends.*

 * created by **benpsnyder**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Content Mappers`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65652](https://github.com/microsoft/TypeScript/pull/65652) (Open, `For Backlog Bug`)

**Fix crash locating a content mapper option diagnostic inherited through extends**

*Prevent crashes when locating content mapper option diagnostics inherited through extends by reporting them without a source location.*

 * created by **benpsnyder**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65652#issuecomment-7122130993) **benpsnyder** said "@microsoft-github-policy-service agree"
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65653](https://github.com/microsoft/TypeScript/issues/65653) (Open, `Needs Investigation`, **andrewbranch**, **RyanCavanaugh**, **Copilot**)

**API build orchestrator cannot start a content mapper**

*The API build orchestrator cannot launch configured content mappers with external code enabled, preventing incremental checking for custom file extensions.*

 * created by **baseballyama**
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**, **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65654](https://github.com/microsoft/TypeScript/issues/65654) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**Checking a generic indexed access against a large union of literal aliases takes 16 s on 7\.0\.2 \(5\.9 s on 5\.9\.3\)**

*TypeScript 7.0.2 significantly slows type-checking a generic indexed access against large unions of literal aliases compared with 5.9.3.*

 * (yesterday) **RyanCavanaugh** set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65655](https://github.com/microsoft/TypeScript/issues/65655) (Open, `Bug`, `Domain: JS Emit`)

**Regression from 6\.0: downlevel async methods throw for \`for \(super\.x of \.\.\.\)\` and \`for \(super\.x in \.\.\.\)\` because \`\_super\` only gets a getter**

*Downleveling async methods targeting ES2015/ES2016 fails for `for (super.x of/in ...)` because the generated `_super` proxy lacks a setter.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JS Emit`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65658](https://github.com/microsoft/TypeScript/pull/65658) (Closed, `Author: Team`, `For Uncommitted Bug`, **weswigham**)

**Enum\.A & "a" should be Enum\.A and not never**

*Fix enum literal narrowing so an enum member with a string value remains its enum type rather than narrowing to never.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65658#issuecomment-7142120847) **typescript-automation[bot]** provided the requested performance-run results comparing the baseline and pull request
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65658#issuecomment-7142879360) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR and that everything looked good
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65658#issuecomment-7145301843) **weswigham** reported that tests passed, performance remained good, and only TypeFest was affected because its conditional types captured the checker bug and would be updated
 * (today) **weswigham** closed the issue

### [PR microsoft/TypeScript#65664](https://github.com/microsoft/TypeScript/pull/65664) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Cache the constraint of generic indexed access types**

*Cache constraints for generic indexed access types to avoid repeated union reconstruction and significantly improve type-checking performance.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65664#issuecomment-7154054608) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed without issues
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65664#issuecomment-7154226220) **typescript-automation[bot]** reported the requested performance-run results, including baseline-versus-PR compiler metrics
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65664#issuecomment-7154969544) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65668](https://github.com/microsoft/TypeScript/issues/65668) (Open, `Bug`, `Domain: tsc -b`)

**TypeScript 7 changed the \`tsc \-b\` exit code for a type error from 1 to 2**

*TypeScript 7 changes `tsc -b` to return exit code 2 instead of 1 for type errors, unlike TypeScript 6.*

 * created by **magurotuna**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: tsc -b`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65669](https://github.com/microsoft/TypeScript/pull/65669) (Closed, `Author: Team`, `For Uncommitted Bug`, **weswigham**)

**Parse readonly\.Something and keyof\.Other**

*Ensure contextual keywords such as `readonly`, `keyof`, and `not` can be parsed as type names when they are not valid type operators.*

 * created by **weswigham**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **weswigham**
 * [today](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7171609881) **weswigham** said "@typescript-bot test this"
 * [today](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7171613048) **typescript-automation[bot]** reported that the requested test and performance jobs had started, with results available or still pending
 * [today](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7172260206) **typescript-automation[bot]** reported that the DefinitelyTyped test results were unchanged and linked to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7172389811) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7172710116) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and pull request
 * [today](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7173405416) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR and that everything looked good

### [PR microsoft/TypeScript#65670](https://github.com/microsoft/TypeScript/pull/65670) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Let the API build orchestrator run content mappers in trusted sessions**

*Enable API build orchestrators to run content mappers in trusted sessions while honoring external-code permissions and preserving incremental builds.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65671](https://github.com/microsoft/TypeScript/pull/65671) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**Ask for more AI information in autonomous PRs**

*Request more AI-generated information in autonomous pull requests, while removing the ineffective bottom checklist.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65672](https://github.com/microsoft/TypeScript/pull/65672) (Open, `For Backlog Bug`)

**fix\(parser\): reject \`await using\` declarations split across lines**

*Ensure the parser rejects `await using` declarations and `for` heads when `await` and `using` are separated by a line break.*

 * created by **camc314**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65672#issuecomment-7173496056) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."

### [Issue microsoft/TypeScript#65673](https://github.com/microsoft/TypeScript/issues/65673) (Open, `Bug`)

**Parser incorrectly accepts a line break between await and using in await using declarations**

*TypeScript incorrectly accepts a line break between `await` and `using`, rather than reporting a syntax error as required.*

 * created by **camc314**

### [Issue microsoft/TypeScript#65674](https://github.com/microsoft/TypeScript/issues/65674) (Open)

**Auto\-accessors named get or set consume the following class member across a newline**

*Parser incorrectly treats a newline after an auto-accessor named `get` as part of a getter declaration, consuming the following class method.*

 * created by **camc314**
 * [today](https://github.com/microsoft/TypeScript/issues/65674#issuecomment-7174144096) **camc314** mentioned changing oxc’s behavior to align with TypeScript, then reconsidering it as a TypeScript bug and planning to submit a PR

### [Issue microsoft/TypeScript#65675](https://github.com/microsoft/TypeScript/issues/65675) (Closed)

**Incorrectly reports TS2322 in unreachable code**

*TypeScript 6.0.0-beta incorrectly reports TS2322 for an assignment in unreachable code that compiled in version 5.9.3.*

 * created by **pyottamus**
 * [today](https://github.com/microsoft/TypeScript/issues/65675#issuecomment-7175896755) **MartinJohns** said "Duplicate of #26914."
 * [today](https://github.com/microsoft/TypeScript/issues/65675#issuecomment-7177637537) **pyottamus** said "You are right, although that issue doesn't narrow down the version range from what I can tell. Should I add a comment that it changed in 6.0.0-beta?"
 * [today](https://github.com/microsoft/TypeScript/issues/65675#issuecomment-7179819711) **MartinJohns** said "It didn't change. 5.9.3 fails as well."
 * (today) **pyottamus** closed the issue

### [PR microsoft/TypeScript#65676](https://github.com/microsoft/TypeScript/pull/65676) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Check public API for export completeness, fix missing exports**

*Ensure all publicly reachable types are exported from public entry points, particularly types referenced by CompilerOptions in `typescript/async`.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**

### [PR microsoft/TypeScript#65677](https://github.com/microsoft/TypeScript/pull/65677) (Open, `For Uncommitted Bug`)

**Fix panic on invalid thenable yields in async generators**

*Prevent async generator type inference from panicking when invalid thenable yields lack awaited types, while preserving diagnostics and valid yield inference.*

 * created by **camc314**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65677#issuecomment-7176415997) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."

### [Issue microsoft/TypeScript#65678](https://github.com/microsoft/TypeScript/issues/65678) (Open)

**panic on invalid thenable yields in async generators**

*TypeScript panics when an async generator yields a thenable-like object followed by a regular value.*

 * created by **camc314**

### [PR microsoft/TypeScript#65679](https://github.com/microsoft/TypeScript/pull/65679) (Open, `For Uncommitted Bug`)

**Apply ASI after auto\-accessors named \`get\` or \`set\`**

*Fix parsing so line breaks apply automatic semicolon insertion after auto-accessor fields named `get` or `set`.*

 * created by **camc314**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`

### [PR microsoft/TypeScript#65680](https://github.com/microsoft/TypeScript/pull/65680) (Closed, `For Backlog Bug`)

**fix\(checker\): report missing\-semicolon hint for ASI errors after U\+2028/U\+2029**

*Restore missing-semicolon hints for ASI errors after U+2028 and U+2029 by correctly decoding the preceding Unicode line-break character.*

 * created by **Anuj-er**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65680#issuecomment-7176967326) **Anuj-er** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65681](https://github.com/microsoft/TypeScript/pull/65681) (Closed, `For Backlog Bug`)

**Match document highlights by file path**

*Match document highlights by normalized file paths instead of URI strings to handle encoding and Windows drive-letter differences.*

 * created by **mhmdazkanfl**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65681#issuecomment-7181802632) **mhmdazkanfl** said "@microsoft-github-policy-service agree"

### [Issue microsoft/TypeScript#65682](https://github.com/microsoft/TypeScript/issues/65682) (Closed)

**Regression from 6\.0: CommonJS emit throws \`ReferenceError\` for \`x\+\+\` / \`x\-\-\` on an \`export let\` that also has an alias export**

*CommonJS output regressed in TypeScript 7.0 by emitting undefined local references for postfix updates on aliased exports, causing runtime ReferenceErrors.*

 * created by **ktfth**

### [Issue microsoft/TypeScript#65683](https://github.com/microsoft/TypeScript/issues/65683) (Open)

**CommonJS emit does not update an exported binding when the assignment target is parenthesized or wrapped in \`as\`, \`\!\`, \`satisfies\` or \`\<T\>\`**

*CommonJS emission fails to update exported bindings when assignment, update, or destructuring targets are parenthesized or wrapped in TypeScript operators.*

 * created by **ktfth**

### [Issue microsoft/TypeScript#65684](https://github.com/microsoft/TypeScript/issues/65684) (Open)

**Hover shows the text of \`@default\` JSDoc tag as Markdown instead of code in TS 7**

*TypeScript 7 renders JSDoc `@default` values as Markdown in VS Code hovers, dropping HTML-like text and collapsing multiline objects instead of preserving code formatting.*

 * created by **andreww2012**

### [PR microsoft/TypeScript#65685](https://github.com/microsoft/TypeScript/pull/65685) (Closed, `For Backlog Bug`)

**Limit \-\-generateTrace display text to anonymous and literal types**

*Limit --generateTrace display text generation to anonymous object and literal types to prevent excessive memory use from resolving complex types.*

 * created by **MartinFerret**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [Issue microsoft/TypeScript#65686](https://github.com/microsoft/TypeScript/issues/65686) (Open)

**API: getTypeAtLocation returns the error type for an identifier inside a type reference**

*getTypeAtLocation incorrectly returns the error type for identifiers within type references, while the enclosing type reference resolves correctly.*

 * created by **LukasTy**

### [PR microsoft/TypeScript#65687](https://github.com/microsoft/TypeScript/pull/65687) (Closed, `For Backlog Bug`)

**Lower wrapped \`super\` references in static initializers like bare ones**

*Ensure wrapped `super` references in static initializers and blocks are correctly lowered across calls, assignments, destructuring, tagged templates, and unary operations.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65688](https://github.com/microsoft/TypeScript/pull/65688) (Closed, `For Backlog Bug`)

**Lower wrapped \`\#private\` destructuring targets and \`\+\+\`/\`\-\-\` operands like bare ones**

*Ensure wrapped private-field destructuring targets and increment/decrement operands are lowered correctly across parentheses and type-assertion wrappers.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65689](https://github.com/microsoft/TypeScript/pull/65689) (Closed, `For Backlog Bug`)

**Perform NamedEvaluation for anonymous classes and functions in downlevel class fields**

*Ensure downlevel class field transformations preserve inferred names for anonymous classes, functions, and arrow functions across all supported contexts.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65690](https://github.com/microsoft/TypeScript/pull/65690) (Closed, `For Backlog Bug`)

**Give \`\_super\` a setter for super properties in \`for\-in\`/\`for\-of\` heads of async methods**

*Fix handling of `super` property assignments in `for-in` and `for-of` heads when lowering async methods and generators.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65691](https://github.com/microsoft/TypeScript/pull/65691) (Closed, `For Backlog Bug`)

**Keep non\-identifier expando members of variable hosts in declaration emit**

*Preserve non-identifier expando properties, including string, numeric, and symbol keys, when emitting declarations for function-valued variables.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65692](https://github.com/microsoft/TypeScript/pull/65692) (Closed, `For Backlog Bug`)

**Alias an identifier\-valued expando member only when the alias means the same thing**

*Ensure identifier-valued expando members are aliased only when the identifier’s symbol and declared type match the member.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65693](https://github.com/microsoft/TypeScript/pull/65693) (Closed, `For Backlog Bug`)

**Keep \`this\` for wrapped \`super\` calls and \`super\` tags in downlevel async bodies, and detect wrapped \`super\` writes**

*Ensure downlevel async transforms preserve `this` for wrapped `super` calls and tags while correctly handling wrapped writes and nested accesses.*

 * created by **ktfth**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [Issue microsoft/TypeScript#65694](https://github.com/microsoft/TypeScript/issues/65694) (Open)

**Regression from 6\.0: inside a namespace, a lowercase JSX tag is emitted as the namespace member of the same name \(\`\<label\>\` becomes \`createElement\(App\.label\)\`\)**

*TypeScript 7.x regresses JSX emission inside namespaces by resolving lowercase intrinsic tags to same-named namespace members instead of string element names.*

 * created by **ktfth**

### [Issue microsoft/TypeScript#65695](https://github.com/microsoft/TypeScript/issues/65695) (Closed)

**Regression from 6\.0: CommonJS emit leaves imported and exported names unrewritten in the binding of a top\-level \`catch\` clause \(\`ReferenceError\`\)**

*CommonJS emit regressed in TypeScript 7.x by failing to rewrite imported or exported names in top-level catch-clause bindings, causing runtime ReferenceErrors.*

 * created by **ktfth**

### [Issue microsoft/TypeScript#65696](https://github.com/microsoft/TypeScript/issues/65696) (Open, `Suggestion`)

**Feature Request: Scopes in source maps**

*Request TypeScript support for emitting ECMA-426 source map scopes to improve debugging of original names, stack traces, and expression evaluation.*

 * created by **robpalme**

