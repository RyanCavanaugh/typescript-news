# Report for 2026-12-07 (Monday, December 7th, 2026)

26 different users commented on 38 different issues.

## Recommended Actions

 * Response Recommended
    * @nikelborm asked maintainers to take another look at PR #64040 and the issue before the 7.1 release was finalized in [microsoft/TypeScript#56275](https://github.com/microsoft/TypeScript/issues/56275#issuecomment-7496699255)
    * @y0ngha provided reproduction steps and confirmed that #65077 fixes the reported regression in [microsoft/TypeScript#64757](https://github.com/microsoft/TypeScript/issues/64757#issuecomment-7507231777)
    * @Ya-hari reported local validation results and offered to address maintainer feedback in [microsoft/TypeScript#65828](https://github.com/microsoft/TypeScript/pull/65828#issuecomment-7518128205)
    * @AshleyScirra suggested a type-system-based improvement to avoid warnings for disposable types and clarified the intended scope-disposal behavior in [microsoft/TypeScript#65835](https://github.com/microsoft/TypeScript/issues/65835#issuecomment-7510921004)
    * @irfanstract proposed moving `--allow-plugins`, `--plugins`, `--custom-extensions`, and `--language-addons` into configuration and may warrant maintainer consideration in [microsoft/TypeScript#65837](https://github.com/microsoft/TypeScript/issues/65837#issuecomment-7512655993)
    * @remcohaszing highlighted trust-boundary concerns and reported usability difficulties with the required `--runExternalCode` flag in [microsoft/TypeScript#65837](https://github.com/microsoft/TypeScript/issues/65837#issuecomment-7513554924)
    * @Yash-Tamboli asked maintainers to provide any additional considerations before proceeding in [microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7491429939)
    * @Yash-Tamboli requested maintainer feedback and review of PR #65846. in [microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7492828042)
    * @Yash-Tamboli asked for guidance on whether PR #65846 should preserve backward compatibility or follow the new behavior in [microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494452072)
    * @Frulfump reported an issue with incorrect duplicate tags and being unable to delete them from the mobile app in [microsoft/TypeScript#65844](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7491966573)
    * @Yash-Tamboli requested maintainer feedback and review to help move the pull request toward a merge in [microsoft/TypeScript#65846](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7492871065)

## Activity Summary

### [Issue microsoft/TypeScript#56275](https://github.com/microsoft/TypeScript/issues/56275) (Open, `Suggestion`, `Experimentation Needed`)

**Replace Node interface with discriminated unions**

*Replace the TypeScript `Node` interface with discriminated unions so `.kind` checks narrow node types and reduce internal casts.*

 * [3 years ago](https://github.com/microsoft/TypeScript/issues/56275#issuecomment-1787652920) **jakebailey** said "It really goes to show how bad my memory is to not remember that there already was a PR, and also I reviewed it."
 * (3 years ago) **RyanCavanaugh** added labels `Suggestion`, `Experimentation Needed`
 * [today](https://github.com/microsoft/TypeScript/issues/56275#issuecomment-7496699255) **nikelborm** said "Could PR #64040 (Replace Node interface with discriminated unions) and this issue get another look? I believe it's a good time to reconsider before 7.1 is fully released."

### [Issue microsoft/TypeScript#64757](https://github.com/microsoft/TypeScript/issues/64757) (Open, `Needs Investigation`, `Domain: check: Order Dependence`, **ahejlsberg**)

**Regression in 7\.1 \(\#64553\): R inferred as unknown through a generic type alias call signature with a nested same\-type argument**

*TypeScript 7.1 regression causes generic type inference to resolve a nested effect’s type parameter as unknown instead of Req.*

 * [5 weeks ago](https://github.com/microsoft/TypeScript/issues/64757#issuecomment-6546851553) **kennysarnoski-jarvis** reported that #65077 identified and fixed the regression caused by an overly broad recursion check in #64553, added compiler coverage for the affected cases, and restored correct inference across the reported repros
 * [3 weeks ago](https://github.com/microsoft/TypeScript/issues/64757#issuecomment-6849600158) **meehow-m** reported a regression where generic object type aliases infer `T` as `unknown`, allowing invalid writes through `Promise<AsyncIterable<T>>`, and provided reproduction steps, version results, and analysis
 * **jakebailey** added label `Domain: check: Order Dependence`
 * [today](https://github.com/microsoft/TypeScript/issues/64757#issuecomment-7507231777) **y0ngha** reported a regression in recursive conditional deep-readonly inference over nested arrays, provided a minimal reproduction and version comparison, and confirmed that commit 132d27c (#65077) fixed the issue and removed 28 diagnostics

### [Issue microsoft/TypeScript#65503](https://github.com/microsoft/TypeScript/issues/65503) (Closed, `Bug`, `Domain: API`)

**API client: concurrent \`Program\.getSourceFile\` calls for one file stampede the cache, each fetching the file whole**

*Concurrent `Program.getSourceFile` calls for the same file bypass in-flight caching, redundantly fetching and decoding the file multiple times.*

 * (2 weeks ago) **RyanCavanaugh** added labels `Bug`, `Domain: API`, and set milestone to `Backlog`
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65527](https://github.com/microsoft/TypeScript/pull/65527) (Closed, `For Backlog Bug`)

**Fix semicolon hints after Unicode line separators**

*Update SkipTriviaEx to recognize Unicode line separators and decode runes so semicolon hints appear correctly, with regression tests for U+2028 and U+2029.*

 * (3 weeks ago) **RyanCavanaugh** closed the issue
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65527#issuecomment-6951019295) **pawangopallavudya-commits** asked why PR #65527 was closed without being merged and offered to make changes based on feedback
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65527#issuecomment-6953243859) **RyanCavanaugh** said "@pawangopallavudya-commits read the issue that you are fixing..."
 * [today](https://github.com/microsoft/TypeScript/pull/65527#issuecomment-7505741811) **viiccwen** criticized the quoted message as AI-generated filler

### [PR microsoft/TypeScript#65582](https://github.com/microsoft/TypeScript/pull/65582) (Closed, `Author: Team`, `For Uncommitted Bug`, **gabritto**)

**Content mapper docs**

*Request to create or improve documentation for the content mapper.*

 * (2 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65582#issuecomment-7398845682) **andrewbranch** said "One link to add: https://marketplace.visualstudio.com/items?itemName=andrewbranch.vscode-content-mapper-inspector"
 * [today](https://github.com/microsoft/TypeScript/pull/65582#issuecomment-7489889370) **gabritto** explained that the docs would hopefully be hosted on the TypeScript website and would initially be linked from the release post

### [PR microsoft/TypeScript#65650](https://github.com/microsoft/TypeScript/pull/65650) (Closed, `Domain: Performance`, `For Backlog Bug`)

**Coalesce concurrent async source file requests**

*Coalesce concurrent async source-file requests by canonical path, while clearing failed in-flight entries to allow retries.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65650#issuecomment-7120886375) **emerardd** said "@microsoft-github-policy-service agree"
 * [6 days ago](https://github.com/microsoft/TypeScript/pull/65650#issuecomment-7317482590) **andrewbranch** said "Lint is failing"
 * **jakebailey** added label `Domain: Performance`
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65795](https://github.com/microsoft/TypeScript/issues/65795) (Open, `Bug`)

**\`tsc \-\-showConfig\` fails with TS18068 when tsconfig\.json has \`contentMappers\`**

*Fix `tsc --showConfig` to process `contentMappers` without requiring `--runExternalCode`, avoiding TS18068 and preserving resolved configuration output.*

 * created by **colinhacks**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65818](https://github.com/microsoft/TypeScript/pull/65818) (Open, `Domain: Performance`, `For Uncommitted Bug`, **ahejlsberg**)

**Avoid cross\-product expansion of \`U & \(U \| null \| undefined\)\` intersections**

*Prevent intersection expansion from causing exponential type growth by reducing redundant nullable unions and avoiding TS2589/TS2590 errors.*

 * created by **maschwenk**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **jakebailey** added label `Domain: Performance`
 * [later](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7521606265) **maschwenk** reverted the constraint-filtering change, adjusted deferred conditional type handling on the returnMapper path, and reported that MikroORM tests avoided TS2589 while reducing instantiations from 37.39M to 16.68M

### [Issue microsoft/TypeScript#65824](https://github.com/microsoft/TypeScript/issues/65824) (Closed, `Domain: Performance`, `Possible Improvement`)

**\`transpileModule\` through \`typescript/sync\` is ~20% slower per call in 7\.1\.1\-rc than in 7\.1\.0\-beta**

*`transpileModule` calls through `typescript/sync` are approximately 20% slower in TypeScript 7.1.1-rc than 7.1.0-beta, impacting ts-loader cold-build performance.*

 * created by **johnnyreilly**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65824#issuecomment-7441850375) **jakebailey** said "Hm, maybe adding some sort of API usage to PGO would help, but I'm not entirely certain how to integrate it."
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65824#issuecomment-7460928554) **Mllkmoha** reported controlled benchmarks and profiling results showing that PGO slowed the repeated TypeScript API workload, increased stack-growth costs, and produced larger stack frames, while noting that disabling AST inlining was not a demonstrated fix
 * (today) **RyanCavanaugh** added labels `Domain: Performance`, `Possible Improvement`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65825](https://github.com/microsoft/TypeScript/pull/65825) (Closed, `For Backlog Bug`)

**Rewrite relative dynamic imports in scripts**

*Rewrite relative dynamic imports in scripts while preserving script output and CommonJS require calls.*

 * (2 days ago) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65825#issuecomment-7444356488) **MuhammadFaizan-prog** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65825#issuecomment-7488618714) **RyanCavanaugh** said "Bulk agentic activity; please see CONTRIBUTING.md"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65826](https://github.com/microsoft/TypeScript/pull/65826) (Closed, `For Backlog Bug`)

**Deduplicate equivalent auto\-import completions**

*Deduplicate equivalent auto-import completions while preserving distinct module specifiers, import kinds, metadata, and valid named/default import alternatives.*

 * created by **MuhammadFaizan-prog**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65826#issuecomment-7444357670) **MuhammadFaizan-prog** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65826#issuecomment-7488624165) **RyanCavanaugh** said "Bulk agentic activity; please see CONTRIBUTING.md"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65827](https://github.com/microsoft/TypeScript/pull/65827) (Closed, `For Backlog Bug`)

**Fix declaration emit for imported computed unique\-symbol statics**

*Fix declaration emit panics by serializing imported classes’ computed unique-symbol static keys in the destination scope.*

 * created by **MuhammadFaizan-prog**
 * (2 days ago) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65827#issuecomment-7488626004) **RyanCavanaugh** said "Bulk agentic activity; please see CONTRIBUTING.md"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65828](https://github.com/microsoft/TypeScript/pull/65828) (Open, `For Backlog Bug`)

**Fix declaration emit crash with computed unique symbol static**

*Fix declaration emit crashes for computed unique-symbol static accesses by correctly resolving and serializing cross-file key references.*

 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65828#issuecomment-7445981394) **Ya-hari** said "@microsoft-github-policy-service agree"
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65828#issuecomment-7446146052) **Ya-hari** said "Closing this as a duplicate of #65827, which was opened just before this one. Sorry for the noise!"
 * (2 days ago) **Ya-hari** closed the issue
 * (later) **Ya-hari** reopened the issue
 * [later](https://github.com/microsoft/TypeScript/pull/65828#issuecomment-7518128205) **Ya-hari** said "Reopening since #65827 was closed. I picked this issue myself and tested the change locally (including hereby validate --all). Happy to address any feedback."

### [Issue microsoft/TypeScript#65830](https://github.com/microsoft/TypeScript/issues/65830) (Open, `Domain: Performance`, `Possible Improvement`)

**Parse/bind efficiency: ~1/3 of native parser CPU is GC; symbol\-table and node\-list allocation hotspots \(with profiles\)**

*Profiled native parse/bind performance reveals GC, symbol-table allocations, and node-list growth as major costs, with optimization opportunities identified.*

 * created by **demike**
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65830#issuecomment-7456623578) **demike** provided two benchmarked parser hot-path fixes on a branch, describing no-op mark/rewind avoidance and childless-node dispatch skipping that improved declaration-heavy and expression-heavy workloads
 * (today) **RyanCavanaugh** added labels `Domain: Performance`, `Possible Improvement`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65831](https://github.com/microsoft/TypeScript/pull/65831) (Closed, `For Backlog Bug`)

**Fix \`tsc \-\-showConfig\` failing with TS18068 when tsconfig has contentMappers**

*Fix `tsc --showConfig` to ignore the content-mapper security diagnostic while preserving validation for all other errors and normal compilation.*

 * created by **mia03ther**
 * (yesterday) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65831#issuecomment-7489731492) **RyanCavanaugh** said "This is a bot and not a very good one."
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65835](https://github.com/microsoft/TypeScript/issues/65835) (Closed, `Not a Defect`)

**TypeScript 'using' declaration incorrectly marked as value never read**

*TypeScript `using` declarations are incorrectly flagged as unused despite being implicitly referenced for resource disposal.*

 * created by **AshleyScirra**
 * **sbatten** assigned to **dbaeumer**
 * **dbaeumer** unassigned **dbaeumer**
 * **RyanCavanaugh** added label `Not a Defect`
 * [today](https://github.com/microsoft/TypeScript/issues/65835#issuecomment-7489417872) **RyanCavanaugh** argued that unused bindings should be written more explicitly, suggesting a direct disposal call or an `_unused` binding to opt out of the warning
 * [later](https://github.com/microsoft/TypeScript/issues/65835#issuecomment-7510921004) **AshleyScirra** clarified that manually calling `Symbol.dispose` disposed the object immediately rather than at scope exit, noted the underscore-prefixed variable workaround, and suggested suppressing warnings for types with a `Symbol.dispose` method

### [Issue microsoft/TypeScript#65837](https://github.com/microsoft/TypeScript/issues/65837) (Open, `Suggestion`)

**Add shorthand for \`runExternalCode\`**

*Add a `-x` shorthand CLI flag for `--runExternalCode` to simplify enabling content mappers.*

 * created by **remcohaszing**
 * [today](https://github.com/microsoft/TypeScript/issues/65837#issuecomment-7488727498) **RyanCavanaugh** said "--yolo?"
 * **RyanCavanaugh** added label `Suggestion`
 * [later](https://github.com/microsoft/TypeScript/issues/65837#issuecomment-7512655993) **irfanstract** suggested moving plugin and extension-related CLI options into project configuration files such as `tsconfig` or `jsconfig`
 * [later](https://github.com/microsoft/TypeScript/issues/65837#issuecomment-7513554924) **remcohaszing** explained that content mappers weakened `tsc`’s trust boundary and noted that the long `--runExternalCode` flag was inconvenient for frequent use
 * [later](https://github.com/microsoft/TypeScript/issues/65837#issuecomment-7513863759) **MartinJohns** raised a concern that users might run `tsc -b -x` without realizing the risks and suggested retaining the more explicit `--runExternalCode` flag or adding shell argument completion

### [Issue microsoft/TypeScript#65838](https://github.com/microsoft/TypeScript/issues/65838) (Closed, `Design Limitation`)

**Regarding the behavior of \`\(\) =\> never\`**

*Explicitly typed arrow functions returning `never` do not narrow control flow, unlike contextually typed arrows and function declarations.*

 * [today](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7482472356) **abc-abc-ab** said "Take a look: outside of line 14 (i.e., on lines 20 and 26), it becomes x: number, and no error occurs. As I mentioned earlier, functions f and g should behave in the same way."
 * [today](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7482696111) **MartinJohns** explained that calls to functions without explicit types are not treated as `never`-returning for narrowing, and that this limitation is intentional for performance reasons
 * [today](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7483909859) **abc-abc-ab** said "Why is it necessary to explicitly specify the types? If there is no such necessity, then the specifications for functions f and g should be made consistent."
 * [today](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7487967942) **nmain** explained that explicit types were necessary for performance because control-flow graphs were built before type inference, preventing inferred never-returning calls from being modeled as unreachable without adding all calls and incurring excessive slowdown
 * **RyanCavanaugh** added label `Design Limitation`

### [Issue microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 RC regression: \`dict\['constructor'\]\` on an interface assumes the type of \`Object\.prototype\.constructor\`**

*TypeScript 7.1 RC incorrectly treats indexed access to Object.prototype members on string-indexed interfaces as their inherited types.*

 * created by **blickly**
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7491429939) **Yash-Tamboli** offered to investigate the regression introduced in #65059 and submit a targeted fix with regression tests
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7492828042) **Yash-Tamboli** submitted PR #65846 to address the regression, reported passing compiler baseline and regression tests, and requested maintainer review.
 * **ahejlsberg** assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494181479) **ahejlsberg** explained that TypeScript 7.1 RC consistently treated bracket and dot access to inherited `constructor` properties as errors, and suggested casting the key to `string` as a workaround
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494452072) **Yash-Tamboli** asked whether preserving backward compatibility in PR #65846 should be considered or whether the new behavior was intended going forward

### [Issue microsoft/TypeScript#65840](https://github.com/microsoft/TypeScript/issues/65840) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**A \`with\` statement after a bodiless ambient module declaration is parsed as import attributes**

*A regression causes `with` statements after bodiless ambient module declarations to be parsed as import attributes, producing misleading syntax errors and suppressing later diagnostics.*

 * created by **JLHwung**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [PR microsoft/TypeScript#65841](https://github.com/microsoft/TypeScript/pull/65841) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Disambiguate ambient module attributes from with statements**

*Disambiguate `with` statements from import attributes after bodiless ambient module declarations, preserving multiline attribute parsing and adding regression tests.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#65842](https://github.com/microsoft/TypeScript/pull/65842) (Closed, `For Uncommitted Bug`)

**Report a failed tsc \-\-init write instead of claiming success**

*Make `tsc --init` report configuration write failures and exit with status 1 instead of claiming successful creation.*

 * created by **SebTardif**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65842#issuecomment-7491031053) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * [today](https://github.com/microsoft/TypeScript/pull/65842#issuecomment-7493758191) **RyanCavanaugh** said "Please see CONTRIBUTING.md for acceptable bulk-scale activity"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65843](https://github.com/microsoft/TypeScript/issues/65843) (Closed, `Won't Fix`)

**tsc \-\-init reports success when tsconfig\.json cannot be written**

*Fix `tsc --init` to report write failures, suppress the success message, and exit nonzero when `tsconfig.json` cannot be created.*

 * created by **SebTardif**
 * **RyanCavanaugh** added label `Won't Fix`
 * [today](https://github.com/microsoft/TypeScript/issues/65843#issuecomment-7493752370) **RyanCavanaugh** said "Bot-farmed issue"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65844](https://github.com/microsoft/TypeScript/issues/65844) (Closed)

**GitHub Releases doesn't contain what's new**

*The TypeScript v7.1 release notes on GitHub lack a description of what’s new and only link to npm.*

 * created by **Frulfump**
 * **Frulfump** added label `Duplicate`
 * [today](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7491966573) **Frulfump** said "Duplicate tag is wrong and can't delete from the mobile app :/"

### [Issue microsoft/TypeScript#65845](https://github.com/microsoft/TypeScript/issues/65845) (Closed, `Possible Improvement`, `Help Wanted`)

**Allow \`tsc \-\-lsp\` to accept \`\-\-runExternalCode\`**

*Allow `tsc --lsp` to accept `--runExternalCode` so editors and generic LSP clients can enable content mappers without customizing initialization options.*

 * created by **BenGearset**
 * (today) **RyanCavanaugh** added labels `Possible Improvement`, `Help Wanted`, and set milestone to `Backlog`
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65846](https://github.com/microsoft/TypeScript/pull/65846) (Open, `For Uncommitted Bug`)

**Fix index signature resolution for Object\.prototype members**

*Restore string index signature resolution for bracket access to Object.prototype names while preserving explicit members and circularity safeguards.*

 * created by **Yash-Tamboli**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7492871065) **Yash-Tamboli** requested maintainer feedback and review for the regression fix, noting its test coverage and willingness to address changes
 * [today](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7492888356) **Yash-Tamboli** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65847](https://github.com/microsoft/TypeScript/pull/65847) (Closed, `Author: Team`, `For Uncommitted Bug`, **gabritto**)

**Generate compiler options schema and reference it in content mapper schema**

*Generate JSON schema definitions for compiler options and reference them in the content mapper schema instead of using `unknown`.*

 * created by **gabritto**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **gabritto**
 * (today) **gabritto** closed the issue

### [PR microsoft/TypeScript#65848](https://github.com/microsoft/TypeScript/pull/65848) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Fix content mapper bugs with project references**

*Fix content mapper handling for project references by recognizing supplemental outputs and deferring runExternalCode errors until mapper execution.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**

### [PR microsoft/TypeScript#65849](https://github.com/microsoft/TypeScript/pull/65849) (Closed, `For Backlog Bug`)

**Allow \`tsc \-\-lsp\` to accept \`\-\-runExternalCode\`**

*Allow `tsc --lsp` to accept `--runExternalCode`, enabling external code through either the command line or LSP initialization options.*

 * created by **subils**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65849#issuecomment-7499297266) **subils** said "@microsoft-github-policy-service agree"
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65850](https://github.com/microsoft/TypeScript/issues/65850) (Open, `Bug`)

**Organize Imports deletes empty \`import type {}\` declarations \(regression in TS 7\)**

*TypeScript 7’s organize imports incorrectly removes empty type-only imports required for module augmentations, causing missing global type errors.*

 * created by **wjccst**

### [PR microsoft/TypeScript#65851](https://github.com/microsoft/TypeScript/pull/65851) (Open, `For Backlog Bug`)

**Deduplicate equivalent auto\-import completions**

*Deduplicate auto-import completions when equivalent suggestions share the same import, insertion text, kind, and deprecation status.*

 * created by **emerardd**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`

### [Issue microsoft/TypeScript#65852](https://github.com/microsoft/TypeScript/issues/65852) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 regression: contravariant type parameter of mutually recursive interfaces no longer checked**

*TypeScript 7.1 regresses by accepting an invalid assignment involving contravariant type parameters in mutually recursive interfaces.*

 * created by **bryce-easygo**

### [PR microsoft/TypeScript#65853](https://github.com/microsoft/TypeScript/pull/65853) (Open, `For Backlog Bug`)

**Rewrite relative import extensions in script files**

*Rewrite relative import extensions in script files containing dynamic imports or CommonJS require calls when enabled.*

 * created by **caiotheodoro**
 * (later) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`

### [Issue microsoft/TypeScript#65854](https://github.com/microsoft/TypeScript/issues/65854) (Open, `Bug`)

**\`\-\-incremental\` keeps an error about a deleted file after a nested \`node\_modules\` folder is removed**

*Incremental TypeScript builds retain errors referencing a deleted nested node_modules package until the .tsbuildinfo file is removed.*

 * created by **adrienvalcke-ux**

