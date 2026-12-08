# Report for 2026-12-03 (Thursday, December 3rd, 2026)

16 different users commented on 58 different issues.

## Recommended Actions

 * Response Recommended
    * @panther7 reported that the iteration plan was outdated and the release candidate was still unavailable in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7410566706)
    * @neoLsH provided reproduction results, described the fix and added regression coverage, and reported that the full test suite passed in [microsoft/TypeScript#65784](https://github.com/microsoft/TypeScript/pull/65784#issuecomment-7401928334)

## Activity Summary

### [Issue microsoft/TypeScript#32063](https://github.com/microsoft/TypeScript/issues/32063) (Open, `Suggestion`, `Awaiting More Feedback`)

**import ConstJson from '\./config\.json' as const;**

*Request support for importing JSON with const assertions so literal values, such as locale arrays, infer precise union types instead of broad strings.*

 * [6 weeks ago](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-6328209063) **frolic** said "Looks like @colinhacks released a similar library: https://github.com/colinhacks/motherload"
 * [3 weeks ago](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-6715589767) **DetachHead** suggested allowing users to override the built-in JSON content mapper or use an extension such as `.const.json` to narrow JSON types
 * [yesterday](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-7347680200) **DIEGOHORVATTI** said "Haven't they resolved this yet? o god"
 * [later](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-7414101330) **jens-ox** suggested supporting const types for JSON imports to enable type-safe OpenAPI client interactions with inferred endpoints, inputs, and return types

### [Issue microsoft/TypeScript#58373](https://github.com/microsoft/TypeScript/issues/58373) (Closed, `Bug`, `Fixed`, `Domain: Performance`, **ahejlsberg**)

**TS hangs up entire computer, type of variables stuck at "Loading\.\.\."**

*TypeScript 5.4.5 hangs the computer and leaves type inference stuck on “Loading...” when opening a specific bot command file.*

 * [1.7 years ago](https://github.com/microsoft/TypeScript/issues/58373#issuecomment-2691885192) **jakebailey** reported a major TypeScript 5.4+ memory increase when compiling DefinitelyTyped’s styled-components types, identified #57345 as the likely regression, and suggested investigating possible improvements.
 * [1.7 years ago](https://github.com/microsoft/TypeScript/issues/58373#issuecomment-2691908270) **jakebailey** said "That and it makes tsc 4x slower to check the types."
 * **RyanCavanaugh** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/issues/58373#issuecomment-7384095891) **ahejlsberg** reported that the issue appeared fixed, citing compile-time improvements in a replacement reproduction repository and attributing the fix to PR #64499
 * **ahejlsberg** added label `Fixed`
 * (today) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [yesterday](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7369099007) **typescript-automation[bot]** reported being unable to set the version and linked the build logs
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7374209533) **50rayn** suggested that it was time for a seasonal change and shared a festive image
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7376001347) **sosoba** reported a failed Copilot analysis fetch and provided a link to the build logs
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7387557679) **DanielRosenwasser** said "@typescript-bot bump release-7.1"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7387560141) **typescript-automation[bot]** reported that the release-7.1 bump job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7388561198) **typescript-automation[bot]** said "Hey, @DanielRosenwasser! I've set the version of release-7.1 to 7.1.1-rc for you."
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7393957930) **DanielRosenwasser** explained that publishing delays resulted from changes to internal security requirements, said the release candidate was nearly ready, and encouraged users to try a nightly release
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7410566706) **panther7** said "Iteration plan is not updated, now is 2026-12-04 and RC is not still available."
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7410621284) **DarthGigi** noted that the release candidate could be tried through a nightly release while awaiting the updated iteration plan

### [Issue microsoft/TypeScript#63779](https://github.com/microsoft/TypeScript/issues/63779) (Closed, `Not a Defect`, `Domain: check: Order Dependence`, **ahejlsberg**)

**The last overload gave the following error\. Type 'unknown' is not assignable to type 'Foo'**

*VS Code’s updated native preview extension introduces an Angular overload error where `unknown` is incompatible with the expected `Foo` type.*

 * (52 weeks ago) **RyanCavanaugh** removed label `Needs More Info`, and assigned to **ahejlsberg**
 * [52 weeks ago](https://github.com/microsoft/TypeScript/issues/63779#issuecomment-5351499092) **RyanCavanaugh** provided a minimal TypeScript reproduction demonstrating the issue with Angular-style injection and generic dialog references
 * (today) **ahejlsberg** added labels `Not a Defect`, `Domain: check: Order Dependence`
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#63929](https://github.com/microsoft/TypeScript/pull/63929) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Preserve class bindings in computed member names**

*Fix legacy decorator emit to preserve class bindings in direct computed member names while retaining aliases for deferred references.*

 * (15 weeks ago) **Copilot** assigned to **Copilot**, **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Milestone Bug`
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#63933](https://github.com/microsoft/TypeScript/pull/63933) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Add regression coverage for first\-open pull diagnostics**

*Add regression coverage ensuring first-open pull diagnostics report semantic errors after source-file replacement.*

 * (15 weeks ago) **Copilot** assigned to **Copilot**, **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Milestone Bug`
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#63948](https://github.com/microsoft/TypeScript/pull/63948) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Fix discriminated union inference ordering issue with flatMap**

*Preserve widened object-literal metadata to fix discriminated-union inference ordering in flatMap without regressing asymmetric assignability cases.*

 * (14 weeks ago) **Copilot** assigned to **Copilot**, **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64019](https://github.com/microsoft/TypeScript/pull/64019) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Use workspace tsdk settings without an additional prompt**

*Use workspace-configured TypeScript SDKs automatically in trusted workspaces while preserving security restrictions and user preferences.*

 * (14 weeks ago) **Copilot** assigned to **Copilot**, **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64030](https://github.com/microsoft/TypeScript/pull/64030) (Open, `Author: Team`, `For Milestone Bug`, **RyanCavanaugh**, **Copilot**)

**\[WIP\] Fix TS5097 error for require\(\) in checked JS**

*Restore TS5097 diagnostics for .ts extensions in checked JavaScript require() calls and clause-less side-effect imports.*

 * (14 weeks ago) **Copilot** assigned to **Copilot**, **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Milestone Bug`
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64035](https://github.com/microsoft/TypeScript/pull/64035) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Prefer index barrels for relative auto\-imports**

*Prefer index barrel files over direct files when selecting equivalent relative auto-import candidates, with updated ranking logic and regression tests.*

 * (14 weeks ago) **Copilot** assigned to **Copilot**, **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **typescript-automation[bot]** added label `Author: Team`
 * [today](https://github.com/microsoft/TypeScript/pull/64035#issuecomment-7394632565) **andrewbranch** clarified that excluding `.mts` and `.cts` index files was intentional because `index` has no special meaning in `.mjs` or `.cjs` filenames
 * [today](https://github.com/microsoft/TypeScript/pull/64035#issuecomment-7394649607) **andrewbranch** said "@copilot tests are failing"
 * [today](https://github.com/microsoft/TypeScript/pull/64035#issuecomment-7394946325) **Copilot** fixed two CI failures by excluding ambient and package imports from the index-barrel preference and reported that the affected tests passed locally

### [PR microsoft/TypeScript#64176](https://github.com/microsoft/TypeScript/pull/64176) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Fix tsconfig \`include\` silently dropping files that differ only by base\-name case**

*Fix case-insensitive tsconfig include handling so files differing only by base-name case are not silently dropped during extension-priority deduplication.*

 * (12 weeks ago) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64200](https://github.com/microsoft/TypeScript/pull/64200) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Error on conflicting global test directives; fix tests with duplicate directives**

*Reject conflicting duplicate global test directives and correct three affected compiler tests with duplicate or mistaken directives.*

 * (12 weeks ago) **typescript-automation[bot]** added label `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * [12 weeks ago](https://github.com/microsoft/TypeScript/pull/64200#issuecomment-5591110687) **Copilot** added validation for legal enum and boolean compiler-option directive values, preserved supported legacy values, gated the check to compiler/transpile parsing, and handled trailing semicolons in existing tests
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64328](https://github.com/microsoft/TypeScript/pull/64328) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Remove Date\#getVarDate from scripthost lib**

*Remove the nonexistent Date#getVarDate declaration from the Script Host library and add regression tests ensuring it is rejected.*

 * (10 weeks ago) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64330](https://github.com/microsoft/TypeScript/pull/64330) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Accept union replacement values in String\.replace**

*Update String.replace overloads to accept union-typed string or callback replacements, including custom Symbol.replace objects, with regression tests.*

 * (10 weeks ago) **typescript-automation[bot]** added label `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * [10 weeks ago](https://github.com/microsoft/TypeScript/pull/64330#issuecomment-5824369770) **graphemecluster** said "An identical patch should be applied to replaceAll (I did in #64442, but even if my fix weren't desirable after all, aligning replace with replaceAll would still be worthwhile.)"
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64606](https://github.com/microsoft/TypeScript/pull/64606) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Fix tsc launcher compatibility with Node\.js 16 and 18**

*Update the TypeScript ESM package launcher to use a .js extension for Node.js 16 and 18 compatibility, with regression tests.*

 * **Copilot** assigned to **RyanCavanaugh**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [8 weeks ago](https://github.com/microsoft/TypeScript/pull/64606#issuecomment-5960941253) **jakebailey** suggested that the breakage resulted from leaving `bin/tsc` as a replacement for `bin/tsgo.js` during the repository move and noted that direct invocation through the shebang or `node node_modules/bin/tsc` should still work
 * **typescript-automation[bot]** added label `Author: Team`

### [PR microsoft/TypeScript#64694](https://github.com/microsoft/TypeScript/pull/64694) (Closed, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Bound recursive array and tuple type printing**

*Bound recursive array and tuple serialization depth to prevent stack overflows and downstream type-checking issues during printing.*

 * [7 weeks ago](https://github.com/microsoft/TypeScript/pull/64694#issuecomment-6090272100) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [7 weeks ago](https://github.com/microsoft/TypeScript/pull/64694#issuecomment-6090282721) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR comparison metrics
 * [7 weeks ago](https://github.com/microsoft/TypeScript/pull/64694#issuecomment-6090885423) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#64698](https://github.com/microsoft/TypeScript/pull/64698) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**AST nodes as handles, offsets into areanas**

*Work in progress to represent AST nodes as handles using offsets into arenas.*

 * [8 weeks ago](https://github.com/microsoft/TypeScript/pull/64698#issuecomment-6069775426) **jakebailey** said "@typescript-bot perf test this"
 * [8 weeks ago](https://github.com/microsoft/TypeScript/pull/64698#issuecomment-6069776858) **typescript-automation[bot]** reported that the performance test job started and would be updated with build results
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64699](https://github.com/microsoft/TypeScript/pull/64699) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Intern symbol names as pointer\-free IDs**

*Intern symbol names as pointer-free IDs to reduce memory usage, hashing overhead, and garbage-collector scanning across the compiler.*

 * [5 weeks ago](https://github.com/microsoft/TypeScript/pull/64699#issuecomment-6482754322) **jakebailey** said "@typescript-bot perf test this faster"
 * [5 weeks ago](https://github.com/microsoft/TypeScript/pull/64699#issuecomment-6482756042) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [5 weeks ago](https://github.com/microsoft/TypeScript/pull/64699#issuecomment-6483710274) **typescript-automation[bot]** reported the requested performance run results, including a 1.23% reduction in memory usage with no changes to errors, symbols, or types
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64767](https://github.com/microsoft/TypeScript/pull/64767) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Replace most ID usage with pointers**

*Replace most ID-based references with pointers to reduce atomic operations and improve locality with minimal performance or memory impact.*

 * [7 weeks ago](https://github.com/microsoft/TypeScript/pull/64767#issuecomment-6143647694) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [7 weeks ago](https://github.com/microsoft/TypeScript/pull/64767#issuecomment-6144129514) **typescript-automation[bot]** reported the requested performance run results, including baseline-versus-PR compiler metrics
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#64863](https://github.com/microsoft/TypeScript/issues/64863) (Open, `Bug`, **andrewbranch**)

**Panic in \`getSignaturesOfType\` on a decorator's contextual type in JS API**

*Calling getSignaturesOfType on a decorator’s contextual type causes a nil-pointer panic in the JavaScript API.*

 * (6 weeks ago) **RyanCavanaugh** set milestone to `TypeScript 7.1.1 RC`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **andrewbranch** assigned to **andrewbranch**, and unassigned **weswigham**, **RyanCavanaugh**, **Copilot**

### [PR microsoft/TypeScript#64870](https://github.com/microsoft/TypeScript/pull/64870) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Checker affinity tweaks**

*Work-in-progress changes are proposed to adjust checker affinity behavior.*

 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64870#issuecomment-6297490582) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64870#issuecomment-6298053666) **typescript-automation[bot]** reported the requested performance-run results, including baseline-versus-PR compiler metrics
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64904](https://github.com/microsoft/TypeScript/pull/64904) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Prevent panic when serializing decorator contextual signatures**

*Prevent serialization panics for decorator contextual signatures by omitting source-less declarations while preserving signatures and adding regression tests.*

 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64904#issuecomment-6323771495) **weswigham** suggested investigating whether synthetic signature declarations in the checker could be made less synthetic so the API could serialize them
 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64904#issuecomment-6324576232) **Copilot** reported that synthetic call-signature declarations were moved into a shared virtual source-file AST, with synthesized positions preserved, tests added, and API validation passing
 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64904#issuecomment-6326380379) **weswigham** asked @andrewbranch for an opinion on the proposed approach
 * [today](https://github.com/microsoft/TypeScript/pull/64904#issuecomment-7389470366) **andrewbranch** identified several problems with the proposed approach and mentioned prototyping an alternative solution
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65327](https://github.com/microsoft/TypeScript/pull/65327) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Reset pooled relaters in place**

*Reset pooled relaters field-by-field to reduce garbage-collector write-barrier overhead during frequent relater recycling.*

 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65327#issuecomment-6647727959) **typescript-automation[bot]** reported that the performance test job had started and linked to its results
 * **jakebailey** added label `Domain: Performance`
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65327#issuecomment-6648506327) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-to-PR compiler comparison data
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65378](https://github.com/microsoft/TypeScript/issues/65378) (Closed, `Bug`, `Domain: Crashes`)

**Crash on async generator that yields a thenable and another value**

*TypeScript crashes when checking an async generator that yields a thenable followed by another value instead of reporting TS1321.*

 * (3 weeks ago) **RyanCavanaugh** added labels `Bug`, `Domain: Crashes`, and set milestone to `Backlog`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65398](https://github.com/microsoft/TypeScript/pull/65398) (Closed, `For Backlog Bug`)

**fix\(checker\): avoid crashing on invalid async generator yields**

*Prevent the native checker from crashing on invalid async generator yields by ignoring nil yielded types while preserving TS1321 diagnostics and inference.*

 * (3 weeks ago) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * (today) **RyanCavanaugh** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65398#issuecomment-7387987306) **DanielRosenwasser** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65398#issuecomment-7387989868) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and linked its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65398#issuecomment-7388159965) **typescript-automation[bot]** said "Hey, @DanielRosenwasser! I've created #65773 for you."

### [Issue microsoft/TypeScript#65402](https://github.com/microsoft/TypeScript/issues/65402) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**False TS7027 and wrong narrowing when the left operand of \`??\` is falsy but not nullish**

*Nullish coalescing incorrectly narrows falsy non-nullish left operands, causing false TS7027 unreachable-code errors and missed type errors.*

 * (3 weeks ago) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65403](https://github.com/microsoft/TypeScript/pull/65403) (Closed, `For Milestone Bug`, **RyanCavanaugh**)

**Add a false path for a falsy, non\-nullish left operand of \`??\`**

*Fix nullish-coalescing control-flow analysis to track falsy, non-nullish left operands and correctly model branching, narrowing, and unreachable code.*

 * (3 weeks ago) **typescript-automation[bot]** added label `For Milestone Bug`, removed label `For Uncommitted Bug`, and assigned to **RyanCavanaugh**
 * [today](https://github.com/microsoft/TypeScript/pull/65403#issuecomment-7388866232) **cplieger** said "Superseded by #65409, which fixes #65402 for both ?? and ??=. Closing this one."
 * (today) **cplieger** closed the issue

### [PR microsoft/TypeScript#65409](https://github.com/microsoft/TypeScript/pull/65409) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Add flow path for a falsy, non\-nullish left operand of \`??\` and \`??=\`**

*Add flow analysis for falsy, non-nullish operands of ?? and ??= to prevent false reachability errors and incorrect narrowing.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65409#issuecomment-6959251563) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR comparison metrics
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65409#issuecomment-6959388671) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65409#issuecomment-6960952769) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65487](https://github.com/microsoft/TypeScript/pull/65487) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update DOM types**

*Update DOM library types with the latest web platform APIs, interfaces, options, and compatibility changes across browser features.*

 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7295686545) **jakebailey** reported that the failures were acceptable and attributed the performance regression to checker affinity, which they were investigating
 * (3 days ago) **jakebailey** closed the issue
 * (3 days ago) **jakebailey** reopened the issue
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65582](https://github.com/microsoft/TypeScript/pull/65582) (Open, `Author: Team`, `For Uncommitted Bug`, **gabritto**)

**Content mapper docs**

*Request to create or improve documentation for the content mapper.*

 * (2 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **gabritto**
 * [today](https://github.com/microsoft/TypeScript/pull/65582#issuecomment-7398845682) **andrewbranch** said "One link to add: https://marketplace.visualstudio.com/items?itemName=andrewbranch.vscode-content-mapper-inspector"

### [PR microsoft/TypeScript#65665](https://github.com/microsoft/TypeScript/pull/65665) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fix more LS escaping related bugs**

*Fix additional escaping-related bugs in LS across several areas, with isolated commits separating tests from implementation changes.*

 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7295503807) **jakebailey** said "Opened #65744"
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7326718821) **DanielRosenwasser** said ""Escaping" == "qualifying"/"rewriting"?"
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7326886642) **jakebailey** said "Sort of, it's more about "some text makes it into the user code via a completion or code action""
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7396991843) **DanielRosenwasser** said "Cherry pick this if you feel like it's good to go. I don't want to kick it off prematurely."

### [Issue microsoft/TypeScript#65678](https://github.com/microsoft/TypeScript/issues/65678) (Closed, `Duplicate`)

**panic on invalid thenable yields in async generators**

*TypeScript panics when an async generator yields a thenable-like object followed by a regular value.*

 * [yesterday](https://github.com/microsoft/TypeScript/issues/65678#issuecomment-7353164966) **RyanCavanaugh** said "Appears to be a duplicate of https://github.com/microsoft/TypeScript/issues/65378 . Non-wasm stacks would be more helpful probably"
 * **RyanCavanaugh** added label `Duplicate`
 * [today](https://github.com/microsoft/TypeScript/issues/65678#issuecomment-7373443242) **camc314** confirmed that the issue appeared to match #65378 but lacked non-WASM stack traces
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65748](https://github.com/microsoft/TypeScript/pull/65748) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update HTML Sanitizer and WebTransport DOM types**

*Refine the previous DOM update by updating HTML Sanitizer and WebTransport DOM type definitions.*

 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7303537191) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR compiler metrics
 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7304546796) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7320452551) **jakebailey** said "Even this is enough to perturb negatively..."
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65752](https://github.com/microsoft/TypeScript/issues/65752) (Closed, `Bug`, **ahejlsberg**)

**Assignability of generic references depends on an earlier check of different type parameters \(unsound\)**

*TypeScript unsoundly caches generic assignability and overload resolution results, allowing earlier checks on different type parameters to affect later type checking.*

 * **ahejlsberg** added label `Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65752#issuecomment-7330117334) **ahejlsberg** explained that a nine-year-old issue stemmed from #17984 incorrectly reusing relation results when canonicalized type parameter references also appeared in non-canonicalized nested type arguments
 * **ahejlsberg** added to milestone `TypeScript 7.1.1 RC`
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65754](https://github.com/microsoft/TypeScript/pull/65754) (Closed, `Author: Team`, `For Milestone Bug`, **ahejlsberg**)

**Fix issue related to canonicalization of type references in relation caches**

*Fixes canonicalization of type references in relation caches, resolving an associated type ordering bug.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365696687) **typescript-automation[bot]** reported that the user tests comparing the baseline and PR with tsc passed and everything looked good
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365895947) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR metrics
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7366662707) **typescript-automation[bot]** reported that testing the top 400 repositories with `tsc` showed no differences between the baseline and PR and that everything looked good
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65772](https://github.com/microsoft/TypeScript/pull/65772) (Open, `For Backlog Bug`)

**Preserve JSDoc imports when reparsing top\-level await**

*Preserve JSDoc imports and clone mappings when reparsing top-level await so external module references remain correctly resolved.*

 * created by **adharxhs**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65772#issuecomment-7385554471) **adharxhs** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65773](https://github.com/microsoft/TypeScript/pull/65773) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65398 \(fix\(checker\): avoid crashing on inv\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65398, which fixes a checker crash on invalid input, into the release-7.1 branch.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **DanielRosenwasser** closed the issue

### [PR microsoft/TypeScript#65774](https://github.com/microsoft/TypeScript/pull/65774) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**Bump version to 7\.2\.**

*Update the project version number to 7.2.*

 * created by **DanielRosenwasser**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65775](https://github.com/microsoft/TypeScript/issues/65775) (Open, `Bug`)

**\-\-rewriteRelativeImportExtensions helpers not emitted for global/script files**

*The --rewriteRelativeImportExtensions option fails to emit its helper or rewrite dynamic imports in global or script files.*

 * created by **DanielRosenwasser**

### [PR microsoft/TypeScript#65776](https://github.com/microsoft/TypeScript/pull/65776) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Skip return\-type inference once parameters infer all type arguments**

*Skip return-type inference when parameter inference has resolved all type arguments, preventing spurious recursion errors and improving checker performance.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7391312103) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7391315362) **typescript-automation[bot]** reported that the requested test and performance jobs had started and linked their build results
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7392433363) **typescript-automation[bot]** reported the requested performance benchmark results for the pull request
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7392503300) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7392520987) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7392652041) **jakebailey** said "Followup was a bad term, I should have said "found while looking at", because this fell out of a profile on a test of interest (complexRecursiveCollections)."
 * [today](https://github.com/microsoft/TypeScript/pull/65776#issuecomment-7393773789) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [PR microsoft/TypeScript#65777](https://github.com/microsoft/TypeScript/pull/65777) (Closed, `Author: Team`, `For Backlog Bug`, **jakebailey**)

**Keep target type parameters when relating generic signatures**

*Preserve cloned target type parameters when relating generic signatures to prevent variable capture, constraint mismatches, and hidden type errors.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Backlog Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7391313773) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7391316804) **typescript-automation[bot]** reported the status and results of automated test and performance jobs
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7392189484) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7392497788) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7392777912) **typescript-automation[bot]** provided the requested performance benchmark results for the pull request
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7392950820) **jakebailey** said "I'll note that #65776 basically cancels out the increases above"
 * [today](https://github.com/microsoft/TypeScript/pull/65777#issuecomment-7393941706) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [PR microsoft/TypeScript#65778](https://github.com/microsoft/TypeScript/pull/65778) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**astnav: Expand coverage, remove Node dependency, fix bugs**

*Expand astnav token-navigation baselines, remove Node-dependent testing, and fix two bugs revealed by JSX and JSDoc coverage.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**

### [PR microsoft/TypeScript#65779](https://github.com/microsoft/TypeScript/pull/65779) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Temporarily disable 1ES SDL ESLint**

*Temporarily disable the broken 1ES SDL ESLint integration until it can be fixed.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65779#issuecomment-7394631800) **jakebailey** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65779#issuecomment-7394633917) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and completed with results available
 * [today](https://github.com/microsoft/TypeScript/pull/65779#issuecomment-7394712539) **typescript-automation[bot]** said "Hey, @jakebailey! I've created #65780 for you."

### [PR microsoft/TypeScript#65780](https://github.com/microsoft/TypeScript/pull/65780) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65779 \(Temporarily disable 1ES SDL ESLint\) into release\-7\.1**

*Cherry-pick PR #65779 into release-7.1 to temporarily disable 1ES SDL ESLint after reviewing its changes.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65781](https://github.com/microsoft/TypeScript/issues/65781) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**Assertion failure for document highlights on decorator preceding non\-class expression**

*Document highlight requests trigger an assertion failure when a decorator precedes a non-class expression.*

 * created by **DanielRosenwasser**

### [Issue microsoft/TypeScript#65782](https://github.com/microsoft/TypeScript/issues/65782) (Open, `Bug`)

**Missing \`WebAssembly\.Suspending\` and \`WebAssembly\.promising\`**

*Add TypeScript declarations for WebAssembly.Suspending and WebAssembly.promising, including support in instantiateStreaming import objects.*

 * created by **loynoir**

### [PR microsoft/TypeScript#65783](https://github.com/microsoft/TypeScript/pull/65783) (Open, `For Backlog Bug`)

**Fix async super assignments in for\-in/for\-of heads**

*Fix async downleveling so for-in and for-of loops assigning to super properties correctly emit setters and avoid runtime errors.*

 * created by **neoLsH**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65784](https://github.com/microsoft/TypeScript/pull/65784) (Open, `For Backlog Bug`)

**Treat class references in static blocks as uses**

*Treat class references within static blocks as genuine uses to prevent incorrect noUnusedLocals diagnostics while preserving method self-reference behavior.*

 * created by **neoLsH**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65784#issuecomment-7401928334) **neoLsH** confirmed the issue was reproduced and fixed the lookup-boundary check, added regression and IIFE tests, and reported that the full test suite passed

### [Issue microsoft/TypeScript#65785](https://github.com/microsoft/TypeScript/issues/65785) (Open, `Bug`)

**Auto\-import offers an export twice when a module augmentation with a non\-relative name declares it too**

*Auto-import completions duplicate exports when a non-relative module augmentation redeclares a name exported by the augmented module.*

 * created by **johnsoncodehk**

### [PR microsoft/TypeScript#65786](https://github.com/microsoft/TypeScript/pull/65786) (Open, `For Backlog Bug`)

**Fix declaration emit for duplicate package subpath exports**

*Fix declaration emit to use package.json public subpath exports for duplicate package installations while preserving TS2883 for mismatched versions.*

 * created by **Pyeong-an**
 * (later) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65786#issuecomment-7410639683) **Pyeong-an** said "@microsoft-github-policy-service agree"

### [Issue microsoft/TypeScript#65787](https://github.com/microsoft/TypeScript/issues/65787) (Closed)

**"Extract to constant" is offered on a literal type inside a conditional type and produces TS2749**

*“Extract to constant” is incorrectly offered for literal types in conditional types, generating an invalid value reference and TS2749.*

 * created by **wjccst**

