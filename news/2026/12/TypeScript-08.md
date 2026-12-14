# Report for 2026-12-08 (Tuesday, December 8th, 2026)

28 different users commented on 56 different issues.

## Recommended Actions

 * Response Recommended
    * @mrgrain requested official support for tuning `GOGC` through the programmatic API and provided performance data in [microsoft/TypeScript#63821](https://github.com/microsoft/TypeScript/issues/63821#issuecomment-7526012658)
    * @rudy-07 requested a maintainer follow-up on the issue in [microsoft/TypeScript#65392](https://github.com/microsoft/TypeScript/pull/65392#issuecomment-7554782311)
    * @alex-red provided detailed reproduction steps, affected versions, stack trace, and a real-world failing configuration that should be acknowledged in [microsoft/TypeScript#65651](https://github.com/microsoft/TypeScript/issues/65651#issuecomment-7530527154)
    * @Frulfump provided feedback that GitHub releases should include or link to release notes because they are often their first contact with a new release in [microsoft/TypeScript#65844](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7529296655)

## Activity Summary

### [Issue microsoft/TypeScript#56275](https://github.com/microsoft/TypeScript/issues/56275) (Open, `Suggestion`, `Experimentation Needed`)

**Replace Node interface with discriminated unions**

*Replace the TypeScript `Node` interface with discriminated unions so `.kind` checks narrow node types and reduce internal casts.*

 * (3.1 years ago) **RyanCavanaugh** added labels `Suggestion`, `Experimentation Needed`
 * [yesterday](https://github.com/microsoft/TypeScript/issues/56275#issuecomment-7496699255) **nikelborm** said "Could PR #64040 (Replace Node interface with discriminated unions) and this issue get another look? I believe it's a good time to reconsider before 7.1 is fully released."
 * [today](https://github.com/microsoft/TypeScript/issues/56275#issuecomment-7534715163) **irfanstract** argued that PR #64040’s union-based approach violated abstraction and semantics, and advocated for proper sealed types in TypeScript

### [Issue microsoft/TypeScript#63821](https://github.com/microsoft/TypeScript/issues/63821) (Open, `Possible Improvement`)

**Experiment with alternative values of \`GOGC\`**

*Experiment with alternative GOGC settings to evaluate their effects on compile times, language server responsiveness, and peak memory usage.*

 * created by **DanielRosenwasser**
 * **DanielRosenwasser** added label `Possible Improvement`
 * **RyanCavanaugh** added label `Possible Improvement`
 * [today](https://github.com/microsoft/TypeScript/issues/63821#issuecomment-7526012658) **mrgrain** said "Small data point: Compiling aws-cdk-lib using jsii via API, GOGC=400 saves 1.0 s and costs 1.3 GB more peak memory. Would be nice to be officially able to tweak this on the programmatic API."

### [Issue microsoft/TypeScript#64034](https://github.com/microsoft/TypeScript/issues/64034) (Closed, `Needs More Info`, **andrewbranch**, **RyanCavanaugh**, **Copilot**)

**Auto\-import prioritizes files alphabetically before index\.ts inside a folder, ignoring the barrel**

*Auto-import selects direct files alphabetically before folder index.ts barrels, causing inconsistent import paths across symbol casing and filenames.*

 * **andrewbranch** added label `Needs More Info`
 * [14 weeks ago](https://github.com/microsoft/TypeScript/issues/64034#issuecomment-5429857364) **alexicum** provided steps to reproduce inconsistent AutoFix and QuickFix import suggestions under NodeNext resolution and described the expected `.js` directory import paths
 * [14 weeks ago](https://github.com/microsoft/TypeScript/issues/64034#issuecomment-5497652884) **alexicum** said "Related issue #46134"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#64035](https://github.com/microsoft/TypeScript/pull/64035) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Prefer index barrels for relative auto\-imports**

*Prefer index barrel files over direct files when selecting equivalent relative auto-import candidates, with updated ranking logic and regression tests.*

 * [5 days ago](https://github.com/microsoft/TypeScript/pull/64035#issuecomment-7394632565) **andrewbranch** clarified that excluding `.mts` and `.cts` index files was intentional because `index` has no special meaning in `.mjs` or `.cjs` filenames
 * [5 days ago](https://github.com/microsoft/TypeScript/pull/64035#issuecomment-7394649607) **andrewbranch** said "@copilot tests are failing"
 * [5 days ago](https://github.com/microsoft/TypeScript/pull/64035#issuecomment-7394946325) **Copilot** fixed two CI failures by excluding ambient and package imports from the index-barrel preference and reported that the affected tests passed locally
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#64110](https://github.com/microsoft/TypeScript/pull/64110) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Preserve numeric const assertion text in declarations**

*Preserve numeric const assertion text when emitting declaration files.*

 * (14 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/64110#issuecomment-7529187703) **jakebailey** said "@typescript-bot pack this"
 * [today](https://github.com/microsoft/TypeScript/pull/64110#issuecomment-7529190484) **typescript-automation[bot]** reported that the `pack this` job started and completed with results available
 * [today](https://github.com/microsoft/TypeScript/pull/64110#issuecomment-7529474435) **github-actions[bot]** provided an installable npm package and playground for testing commit e721d162ef22962979ffd644ecdaf3c26c7e8682

### [Issue microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533) (Closed, `API Request`, **andrewbranch**)

**\[API\] Expose some type checker features  that were available in TS6**

*Expose four TypeScript checker APIs for union origins, symbol formatting, unique symbol names, and conditional-type infer parameters.*

 * [1 week ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7248642229) **eshaanjain26** provided additional evidence that four read-only checker APIs would benefit documentation tooling, recommended prioritizing `UnionType.getOrigin()`, and offered to prepare an API review note
 * (1 week ago) **andrewbranch** closed the issue
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7433053478) **eshaanjain26** requested consideration for contributor recognition for the analysis and fix, while noting that no recognition was acceptable
 * [today](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7532488123) **eshaanjain26** said "Following up on my note above from Dec 4. If the TypeScript team keeps any contributor acknowledgement I could be considered for, I would appreciate it. If not, no problem at all."
 * [today](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7533536442) **andrewbranch** said "We don't, sorry"

### [PR microsoft/TypeScript#65392](https://github.com/microsoft/TypeScript/pull/65392) (Open, `For Milestone Bug`, **johnfav03**)

**Fix object literal method with bigint property name omitted in declaration emit \(\#61769\)**

*Fix declaration emit and type checking for object literal methods using bigint literal property names.*

 * created by **rudy-07**
 * (1 month ago) **typescript-automation[bot]** added label `For Milestone Bug`, and assigned to **johnfav03**
 * [later](https://github.com/microsoft/TypeScript/pull/65392#issuecomment-7554782311) **rudy-07** said "friendly ping on this!"

### [Issue microsoft/TypeScript#65514](https://github.com/microsoft/TypeScript/issues/65514) (Closed, `Bug`, `Domain: classes`)

**TS2729 when a field initializer reads an inherited property redeclared with \`declare\`**

*TypeScript incorrectly reports TS2729 when a derived field initializer reads an inherited property redeclared with `declare`, despite the property being initialized by the base class.*

 * (3 weeks ago) **RyanCavanaugh** added labels `Bug`, `Domain: classes`, and set milestone to `Backlog`
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65651](https://github.com/microsoft/TypeScript/issues/65651) (Open, `Bug`, `Domain: Content Mappers`)

**tsc panics when a content mapper reports an option diagnostic for a \`contentMappers\` entry inherited through \`extends\`**

*TypeScript’s compiler crashes when a content mapper reports an invalid option for a contentMappers entry inherited through extends.*

 * (1 week ago) **RyanCavanaugh** added labels `Bug`, `Domain: Content Mappers`, and set milestone to `Backlog`
 * [today](https://github.com/microsoft/TypeScript/issues/65651#issuecomment-7530527154) **alex-red** reported that the issue still reproduced in TypeScript 7.1.1-rc and tsrs 7.1.0-rc.2, provided a real-world Vue content mapper reproduction causing a nil-pointer crash for extended configs, and noted that direct configuration reported the diagnostic correctly

### [Issue microsoft/TypeScript#65706](https://github.com/microsoft/TypeScript/issues/65706) (Closed, `Needs Investigation`, **andrewbranch**)

**Content mappers: the editor reports TS6307 for a supplemental output of a file in a referenced project**

*Content mappers incorrectly trigger TS6307 for supplemental outputs from files in referenced projects, causing type-aware linting results to disappear.*

 * created by **magurotuna**
 * (1 week ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65707](https://github.com/microsoft/TypeScript/issues/65707) (Closed, `Needs Investigation`, **andrewbranch**)

**Content mappers: \`tsc \-p\` reports TS6307 for a mapped file of a referenced project, but \`tsc \-b\` does not**

*`tsc -p` incorrectly reports TS6307 for content-mapped files in referenced composite projects, while `tsc -b` succeeds.*

 * created by **magurotuna**
 * (1 week ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65794](https://github.com/microsoft/TypeScript/issues/65794) (Open, `Bug`)

**typescript/sync 7\.1\.0\-beta exposes JSDoc type as a JavaScript method body**

*TypeScript 7.1.0-beta incorrectly exposes a JSDoc type annotation as a JavaScript method body, causing AST visitors to fail.*

 * created by **devin-ai-integration[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65794#issuecomment-7525455145) **RyanCavanaugh** said "Who's directing this bot?"
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65797](https://github.com/microsoft/TypeScript/issues/65797) (Open, **johnfav03**)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors detected while analyzing 300 popular TypeScript repositories, with 11 showing interesting changes.*

 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425655095) **typescript-automation[bot]** reported a panic in `textDocument/implementation` during cross-project handling, caused by an unexpected AST trivia kind
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425656117) **typescript-automation[bot]** reported a panic in the custom/textDocument/sourceDefinition handler caused by an unexpected AST trivia relationship, affecting the phaserjs/phaser repository and providing raw error and replay artifacts
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65797#issuecomment-7425657157) **typescript-automation[bot]** reported a panic in the TypeScript language server while handling `textDocument/documentHighlight`, including a stack trace and affected repository artifact details
 * **RyanCavanaugh** assigned to **johnfav03**

### [Issue microsoft/TypeScript#65816](https://github.com/microsoft/TypeScript/issues/65816) (Open, **johnfav03**)

**\[ServerErrors\]\[TypeScript\] main**

*TypeScript’s main branch produced server errors while analyzing 300 popular repositories, with many timeouts and unknown failures.*

 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428060244) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely for Rocket.Chat and provided affected-repository details, artifacts, recent requests, and reproduction steps
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428061136) **typescript-automation[bot]** reported a panic in `textDocument/completion` caused by an unexpected `KindIdentifier` in `KindCallExpression` trivia, including a stack trace and an affected repository
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/65816#issuecomment-7428062047) **typescript-automation[bot]** reported a panic in cross-project textDocument/implementation handling caused by an unexpected AST trivia kind
 * **RyanCavanaugh** assigned to **johnfav03**

### [Issue microsoft/TypeScript#65817](https://github.com/microsoft/TypeScript/issues/65817) (Open, `Needs Investigation`, **ahejlsberg**)

**\#65617 causes excessive instantiations and TS2589/TS2590 in nested generic calls**

*Regression #65617 causes excessive generic instantiations, slower checking, and TS2589/TS2590 errors in nested generic calls with union types.*

 * created by **maschwenk**
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **ahejlsberg**

### [PR microsoft/TypeScript#65818](https://github.com/microsoft/TypeScript/pull/65818) (Open, `Domain: Performance`, `For Uncommitted Bug`, **ahejlsberg**)

**Avoid cross\-product expansion of \`U & \(U \| null \| undefined\)\` intersections**

*Prevent intersection expansion from causing exponential type growth by reducing redundant nullable unions and avoiding TS2589/TS2590 errors.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7521606265) **maschwenk** reverted the constraint-filtering change, adjusted deferred conditional type handling on the returnMapper path, and reported that MikroORM tests avoided TS2589 while reducing instantiations from 37.39M to 16.68M
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7527756071) **DanielRosenwasser** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7527760013) **typescript-automation[bot]** reported that the requested test and performance jobs had started and provided links to their build results
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7528478604) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7528670718) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7528930663) **typescript-automation[bot]** reported the requested performance run results, including baseline-versus-PR compiler comparison metrics
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7530321105) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no issues between the baseline and PR
 * **typescript-automation[bot]** assigned to **ahejlsberg**
 * [later](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7555695109) **maschwenk** described dropping the conditional-type check and reducing union expansion from N^4 to N^2, resolving several repros and lowering MikroORM test memory from 37.39M to 17.23M while preserving non-nullable narrowing behavior

### [Issue microsoft/TypeScript#65819](https://github.com/microsoft/TypeScript/issues/65819) (Closed, `Bug`)

**JSDoc auto\-import use import type syntax in content\-mapper file**

*JSDoc auto-imports in content-mapped files incorrectly generate TypeScript-only imports instead of JavaScript-compatible `import()` type references.*

 * created by **jasonlyu123**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65821](https://github.com/microsoft/TypeScript/issues/65821) (Open, `Bug`)

**Nil pointer crash in \`checkSpreadPropOverrides\` spreading a class instance whose base is \`typeof\` a namespace with \`export type \*\`**

*TypeScript crashes with a nil-pointer dereference when spreading a class instance extending a constructor typed as a namespace with `export type *`.*

 * created by **maschwenk**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65823](https://github.com/microsoft/TypeScript/pull/65823) (Open, `For Backlog Bug`)

**Exclude \`export type \*\` members from module namespace properties**

*Exclude `export type *` symbols from module namespace properties while preserving their availability in type-only positions.*

 * created by **maschwenk**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65829](https://github.com/microsoft/TypeScript/issues/65829) (Open, `Possible Improvement`)

**Native API: parsed default\-lib documents are evicted on last snapshot disposal, making every create/dispose cycle re\-parse the libs**

*Retain parsed default-library documents in the native API’s session cache after disposal to avoid costly re-parsing across create/dispose cycles.*

 * created by **demike**
 * (today) **RyanCavanaugh** added label `Possible Improvement`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65834](https://github.com/microsoft/TypeScript/pull/65834) (Closed, `For Backlog Bug`)

**Allow reading an inherited property redeclared with declare in a field initializer**

*Allow TypeScript to read inherited properties redeclared with `declare` in field initializers without incorrectly reporting use-before-initialization errors.*

 * created by **par333k**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65834#issuecomment-7474504385) **par333k** said "@microsoft-github-policy-service agree"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65836](https://github.com/microsoft/TypeScript/pull/65836) (Closed, `For Backlog Bug`)

**Unwrap NoInfer when computing awaited types**

*Fix awaited type computation to unwrap NoInfer types.*

 * created by **Andarist**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7525340094) **RyanCavanaugh** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7525343983) **typescript-automation[bot]** reported the status of automated test, user test, DefinitelyTyped, and performance test jobs, including links to their results
 * [today](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7526173770) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed without issues
 * [today](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7526468653) **typescript-automation[bot]** reported that the DT tests completed with unchanged results and linked the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7526502510) **typescript-automation[bot]** reported the requested performance-run results, including baseline-versus-PR compiler metrics

### [Issue microsoft/TypeScript#65844](https://github.com/microsoft/TypeScript/issues/65844) (Closed)

**GitHub Releases doesn't contain what's new**

*The TypeScript v7.1 release notes on GitHub lack a description of what’s new and only link to npm.*

 * created by **Frulfump**
 * **Frulfump** added label `Duplicate`
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7491966573) **Frulfump** said "Duplicate tag is wrong and can't delete from the mobile app :/"
 * [today](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7525295645) **RyanCavanaugh** said "I don't think this is a requirement? The blog exists, the iteration plan issues exist, etc."
 * **DanielRosenwasser** removed label `Duplicate`
 * [today](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7529296655) **Frulfump** suggested linking to the release notes at minimum, while preferring full notes in GitHub releases, and explained that releases are often their first source of information about new versions
 * [today](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7535256079) **RyanCavanaugh** said "Yeah, I think we just forgot to fill this into the form on this particular one as the release process recently changed. I've updated it with the link to the blog."

### [PR microsoft/TypeScript#65848](https://github.com/microsoft/TypeScript/pull/65848) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Fix content mapper bugs with project references**

*Fix content mapper handling for project references by recognizing supplemental outputs and deferring runExternalCode errors until mapper execution.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * [today](https://github.com/microsoft/TypeScript/pull/65848#issuecomment-7523703029) **andrewbranch** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65848#issuecomment-7523707270) **typescript-automation[bot]** reported that the cherry-pick job failed because PR #65848 had not been merged
 * [today](https://github.com/microsoft/TypeScript/pull/65848#issuecomment-7524031472) **andrewbranch** said "Ah right, I saw that the #65849 test was going to conflict with this, and then forgot to merge main anyway"
 * (today) **andrewbranch** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65848#issuecomment-7525630107) **andrewbranch** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65848#issuecomment-7525632458) **typescript-automation[bot]** reported that the release-7.1 cherry-pick job started and failed
 * [today](https://github.com/microsoft/TypeScript/pull/65848#issuecomment-7525828936) **typescript-automation[bot]** reported being unable to cherry-pick the PR and provided a link to the build logs

### [Issue microsoft/TypeScript#65850](https://github.com/microsoft/TypeScript/issues/65850) (Open, `Bug`)

**Organize Imports deletes empty \`import type {}\` declarations \(regression in TS 7\)**

*TypeScript 7’s organize imports incorrectly removes empty type-only imports required for module augmentations, causing missing global type errors.*

 * created by **wjccst**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65852](https://github.com/microsoft/TypeScript/issues/65852) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 regression: contravariant type parameter of mutually recursive interfaces no longer checked**

*TypeScript 7.1 regresses by accepting an invalid assignment involving contravariant type parameters in mutually recursive interfaces.*

 * created by **bryce-easygo**
 * [today](https://github.com/microsoft/TypeScript/issues/65852#issuecomment-7524918634) **RyanCavanaugh** said "Bisects to https://github.com/microsoft/typescript-go/pull/4820, but doesn't repro under STO in 6.0"
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **ahejlsberg**

### [PR microsoft/TypeScript#65853](https://github.com/microsoft/TypeScript/pull/65853) (Open, `For Backlog Bug`)

**Rewrite relative import extensions in script files**

*Rewrite relative import extensions in script files containing dynamic imports or CommonJS require calls when enabled.*

 * created by **caiotheodoro**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65853#issuecomment-7524378753) **RyanCavanaugh** said "@caiotheodoro what environment are you running non-modules with import-rewritten import expressions in them in?"

### [Issue microsoft/TypeScript#65855](https://github.com/microsoft/TypeScript/issues/65855) (Open, `Bug`)

**\`tsc \-b\` exits 0 after a referenced project is changed to \`"composite": false\`; a clean build reports TS6306**

*`tsc -b` incorrectly exits successfully after a referenced project changes to `composite: false`, while a clean build reports TS6306.*

 * created by **YGTao**

### [Issue microsoft/TypeScript#65856](https://github.com/microsoft/TypeScript/issues/65856) (Open, `Bug`)

**\`tsc \-\-incremental \-\-pretty\` crashes with \`slice bounds out of range\` after an imported file is emptied**

*TypeScript’s incremental pretty build crashes with a “slice bounds out of range” panic after an imported file is emptied.*

 * created by **YGTao**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65857](https://github.com/microsoft/TypeScript/issues/65857) (Open, `Bug`)

**\`tsc \-\-incremental\` keeps "Cannot find module" after the package is installed without type declarations; a clean build passes**

*Incremental TypeScript builds retain a stale “Cannot find module” error after an untyped package is installed, while clean builds succeed.*

 * created by **YGTao**

### [PR microsoft/TypeScript#65858](https://github.com/microsoft/TypeScript/pull/65858) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**🤖 Pick PR \#65848 \(Fix content mapper bugs with projec\.\.\.\) into release\-7\.1**

*Cherry-pick PR #65848 into release-7.1 after resolving merge conflicts and reviewing the resulting diff for unexpected changes.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**

### [PR microsoft/TypeScript#65859](https://github.com/microsoft/TypeScript/pull/65859) (Closed, `For Backlog Bug`)

**Restore semicolon hint after Unicode line breaks**

*Restore semicolon hints after Unicode line separators by stopping trivia scanning correctly and decoding preceding UTF-8 runes.*

 * created by **YAF61**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * (today) **RyanCavanaugh** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65859#issuecomment-7533768794) **RyanCavanaugh** said "The user should read the linked issue before asking to have it fixed"

### [PR microsoft/TypeScript#65860](https://github.com/microsoft/TypeScript/pull/65860) (Open, `For Backlog Bug`)

**fix\(65850\): preserve empty named imports in organize imports**

*Preserve empty named imports when organizing imports to resolve issue #65850.*

 * created by **a-tarasyuk**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`

### [Issue microsoft/TypeScript#65861](https://github.com/microsoft/TypeScript/issues/65861) (Open, `Bug`)

**change\.Tracker\.Delete panics with "changes overlap" on adjacent same\-line statements and removes spaces around single bare arrow parameters**

*Fix change.Tracker.Delete panics on adjacent same-line statement deletions and incorrectly removes spaces around single bare arrow-function parameters.*

 * created by **trevorade**

### [Issue microsoft/TypeScript#65862](https://github.com/microsoft/TypeScript/issues/65862) (Closed)

**format\.GetContainingList returns nil for FunctionType parameters, causing change\.Tracker\.Delete to panic**

*format.GetContainingList returns nil for FunctionType type or value parameters, causing change.Tracker.Delete to panic instead of removing nodes cleanly.*

 * created by **trevorade**

### [PR microsoft/TypeScript#65863](https://github.com/microsoft/TypeScript/pull/65863) (Open, `For Backlog Bug`)

**Keep references to imported files that are not modules in incremental builds**

*Preserve references to imported files that cease being modules so incremental builds correctly invalidate dependent diagnostics without panics.*

 * created by **subils**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65864](https://github.com/microsoft/TypeScript/pull/65864) (Closed, `For Uncommitted Bug`)

**fix\(65862\): handle function types in signature list**

*Handle function types correctly when processing signature lists.*

 * created by **a-tarasyuk**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65865](https://github.com/microsoft/TypeScript/pull/65865) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Comment enums and schemas that are part of content mapper protocol**

*Document content mapper protocol enums and schemas, preserving removed compiler options or enum values in generated schemas for compatibility.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65866](https://github.com/microsoft/TypeScript/pull/65866) (Closed, `For Backlog Bug`)

**Use JSDoc type imports in files mapped to JavaScript**

*Update JSDoc auto-import completions to use inline type imports when content-mapped files are exposed as JavaScript.*

 * created by **kokbee**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65866#issuecomment-7537220987) **kokbee** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65866#issuecomment-7542865536) **jakebailey** asked why keeping memory usage low during local testing was requested
 * [today](https://github.com/microsoft/TypeScript/pull/65866#issuecomment-7543011835) **kokbee** explained that the request was intended to reduce local memory usage during tests and that the note was removed from the PR description

### [Issue microsoft/TypeScript#65867](https://github.com/microsoft/TypeScript/issues/65867) (Open, `Bug`)

**Rename on a \`\.d\.ts\` export rewrites \`\.js\` re\-exports without updating the sibling \`\.js\` implementation**

*Renaming an export in a declaration file incorrectly rewrites JavaScript re-exports without updating the co-located implementation, causing runtime failures.*

 * created by **wjccst**

### [Issue microsoft/TypeScript#65868](https://github.com/microsoft/TypeScript/issues/65868) (Open, `Bug`)

**False deprecation warning on a non\-deprecated intersected overload**

*Intersection types involving `Omit` incorrectly propagate deprecation warnings from deprecated overloads to otherwise non-deprecated overloads.*

 * created by **maxpatiiuk**
 * [today](https://github.com/microsoft/TypeScript/issues/65868#issuecomment-7538624667) **maxpatiiuk** said "Discovered by @iyouth-rdlnds "

### [Issue microsoft/TypeScript#65869](https://github.com/microsoft/TypeScript/issues/65869) (Open)

**Confusing error TS6310 "Referenced project \.\.\. may not disable emit\." is reported for all referenced project with \-\-noEmit**

*TypeScript reports confusing TS6310 errors for referenced projects when running `tsc --build --noEmit`, instead of clearly rejecting or supporting the option.*

 * created by **simonbuchan**

### [PR microsoft/TypeScript#65870](https://github.com/microsoft/TypeScript/pull/65870) (Open, `For Backlog Bug`)

**Emit expando identifier aliases only when the target matches in the host scope**

*Emit expando property aliases only when the identifier safely resolves to the matching host-scope symbol, deduplicating members and avoiding declaration conflicts.*

 * created by **dielenol**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65870#issuecomment-7539589214) **dielenol** said "@microsoft-github-policy-service agree"

### [Issue microsoft/TypeScript#65871](https://github.com/microsoft/TypeScript/issues/65871) (Open, `Bug`, **jakebailey**)

**\`tsc \-\-api\` and \`tsc \-\-lsp\` on stdio can stop answering for up to 60 s \(Go 1\.26/1\.27 runtime regression\)**

*TypeScript’s stdio-based `tsc --api` and `tsc --lsp` can become unresponsive for up to 60 seconds due to a Go 1.26/1.27 runtime regression.*

 * created by **ADolkun**

### [Issue microsoft/TypeScript#65872](https://github.com/microsoft/TypeScript/issues/65872) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**tsc \-\-lsp on Windows sometimes hangs on shutdown after project file changes**

*On Windows, `tsc --lsp` intermittently hangs during shutdown when project files are modified shortly beforehand, particularly in CI.*

 * created by **colinhacks**

### [PR microsoft/TypeScript#65873](https://github.com/microsoft/TypeScript/pull/65873) (Open, `For Uncommitted Bug`)

**feat: adds support for package maps**

*Add a TypeScript compiler option to resolve modules exclusively through Node.js package maps, supporting package-manager and Bazel workflows.*

 * created by **iamricard**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7551680572) **typescript-automation[bot]** said "The TypeScript team hasn't accepted the linked issue #64827. If you can get it accepted, this PR will have a better chance of being reviewed."

### [Issue microsoft/TypeScript#65874](https://github.com/microsoft/TypeScript/issues/65874) (Open)

**TS 7: declaration emit writes pkg/src/\.\.\. instead of pkg/lib/\.\.\. when a sibling file of the referenced project imports the declaring file relatively**

*TypeScript 7 incorrectly emits declaration imports pointing to a referenced package’s `src` files instead of its configured `lib` output.*

 * created by **sedlakr**

### [Issue microsoft/TypeScript#65875](https://github.com/microsoft/TypeScript/issues/65875) (Open)

**A named re\-export from a module that also uses \`export =\` becomes untyped without an error in TypeScript 7 \(TypeScript 6 keeps the type\)**

*TypeScript 7 silently loses types for named re-exports from modules combining `export =`, whereas TypeScript 6 reports type errors as expected.*

 * created by **erennyuksell**

### [Issue microsoft/TypeScript#65876](https://github.com/microsoft/TypeScript/issues/65876) (Open)

**\`tsc \-\-lsp\`: after a package folder under \`node\_modules\` is deleted, the server keeps TS7016 naming the deleted \`index\.js\` instead of TS2307**

*Language server diagnostics remain TS7016 for a deleted node_modules package instead of updating to TS2307 until restart.*

 * created by **YGTao**

