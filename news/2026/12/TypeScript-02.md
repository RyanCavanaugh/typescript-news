# Report for 2026-12-02 (Wednesday, December 2nd, 2026)

20 different users commented on 55 different issues.

## Recommended Actions

 * Moderation
    * @kevin-easygo posted content requiring moderation (Decision-1 score 0.294) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7360528703)
    * @simonbuchan posted content requiring moderation (Decision-1 score 0.881) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7361442657)
    * @simonbuchan posted content requiring moderation (Decision-1 score 0.974) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7369010484)
    * @50rayn posted content requiring moderation (Decision-1 score 0.867) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7374209533)
    * @sosoba posted content requiring moderation (Decision-1 score 0.438) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7376001347)
 * Response Recommended
    * @smikitky asked whether the team recognizes the proposed standard library’s typing requirements as a valid use case and whether further justification is still needed in [microsoft/TypeScript#32277](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-7374583752)
    * @sosoba reported that the Copilot analysis result failed to fetch and provided build logs for investigation in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7376001347)
    * @Shreya657 asked to be assigned the issue in [microsoft/TypeScript#65684](https://github.com/microsoft/TypeScript/issues/65684#issuecomment-7352700769)
    * @Mllkmoha requested approval of the pending workflows and review of the updated PR in [microsoft/TypeScript#65755](https://github.com/microsoft/TypeScript/pull/65755#issuecomment-7354600541)

## Activity Summary

### [Issue microsoft/TypeScript#32277](https://github.com/microsoft/TypeScript/issues/32277) (Open, `Suggestion`, `Awaiting More Feedback`)

**Allow Inifinity and \-Infinity as number literal types**

*Request support for `Infinity` and `-Infinity` as TypeScript numeric literal types, enabling unbounded numeric range declarations.*

 * [1.6 years ago](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-2794156126) **scibioulian** expressed a long-standing desire to represent positive and negative infinity as proper types instead of using a string literal
 * [1.6 years ago](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-2799567875) **smikitky** argued that `Infinity` is an IEEE 754-standard floating-point value interoperable across languages and should be supported as a TypeScript literal type
 * [1.4 years ago](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-3016315376) **petamoriken** reported that Stage 2 `Iterator.range` appeared to require an `Infinity` type in its TypeScript declaration
 * [later](https://github.com/microsoft/TypeScript/issues/32277#issuecomment-7374583752) **smikitky** asked whether the team still required additional use cases for distinguishing `Infinity` from finite numbers in TypeScript, citing TC39’s Stage 2 `Iterator.range` proposal and the need to type its behavior before advancement

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [6 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7197592991) **jakebailey** said "We pushed the RC until Thanksgiving, please chill"
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7257946476) **li-jia-nan** asked for the current target date or release window for the TypeScript 7.1 stable release and an update on remaining work or blockers
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7351146673) **erlichmen** said "We got GTA6 before typescript 7.1 #sorry-not-sorry"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7355452636) **DanielRosenwasser** said "@typescript-bot sync release-7.1"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7355455613) **typescript-automation[bot]** reported that the `sync release-7.1` job failed because `typescriptbot-github3` lacked permission to queue builds for the Azure DevOps pipeline
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7356708059) **DanielRosenwasser** said "@typescript-bot sync release-7.1"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7356710594) **typescript-automation[bot]** reported that the `sync release-7.1` job started and failed
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7357981426) **typescript-automation[bot]** reported being unable to merge main into release-7.1 and provided a link to the build logs
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7360528703) **kevin-easygo** said "Love the features of Typescript 7.1, but I think what I love most is watching Daniel interact with the AI bots and being let down consistently 😂"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7361101586) **DanielRosenwasser** said "@typescript-bot sync release-7.1"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7361103424) **typescript-automation[bot]** reported that the `sync release-7.1` job started and completed with failed results
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7361442657) **simonbuchan** mentioned that the bots were simple automated bots and corrected the specific output link
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7361825528) **typescript-automation[bot]** reported being unable to merge main into release-7.1 and provided build logs
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7363303877) **DanielRosenwasser** said "@typescript-bot sync release-7.1"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7363305218) **typescript-automation[bot]** reported that the `sync release-7.1` job started and completed with failed results
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7363972146) **typescript-automation[bot]** reported being unable to merge main into release-7.1 and provided build logs
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7367623115) **DanielRosenwasser** said "@typescript-bot sync release-7.1"
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7367624384) **typescript-automation[bot]** reported that the `sync release-7.1` job started and completed with results available
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7368312790) **typescript-automation[bot]** said "Hey, @DanielRosenwasser! I've pulled main into release-7.1 for you."
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7368974894) **DanielRosenwasser** celebrated proving doubters wrong and requested that the TypeScript bot bump release-7.1
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7368976151) **typescript-automation[bot]** reported that the `bump release-7.1` job started and produced results
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7369010484) **simonbuchan** praised the automation bot approach over the existing manual process
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7369099007) **typescript-automation[bot]** reported being unable to set the version and linked the build logs
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7374209533) **50rayn** suggested that it was time for a seasonal change and shared a festive image
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7376001347) **sosoba** reported a failed Copilot analysis fetch and provided a link to the build logs

### [PR microsoft/TypeScript#64375](https://github.com/microsoft/TypeScript/pull/64375) (Open, `Author: Team`, `For Uncommitted Bug`, **weswigham**)

**Negated Types**

*Proposes adding negated types with `not T` syntax and control-flow support to preserve constraints and improve union filtering.*

 * [1 week ago](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7144504191) **weswigham** announced that negated type control-flow behavior would be merged behind an opt-in compiler flag, while broader changes to invertible type guards would require future explicit syntax due to compatibility concerns
 * (1 week ago) **weswigham** closed the issue
 * (1 week ago) **weswigham** reopened the issue
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7353714392) **weswigham** explained that the new `--strictControlFlowRefinement` flag preserved negated types in control flow, was enabled by `--strict`, and could be disabled to restore contextual behavior
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7353810740) **weswigham** said "@typescript-bot test this"
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7354179276) **typescript-automation[bot]** reported that automated test jobs had started and linked to their build results
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7354327556) **typescript-automation[bot]** reported that the requested test and performance jobs had started and linked to their build results
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7355083142) **typescript-automation[bot]** reported that the DefinitelyTyped tests were ready and identified branch-only errors in the xcode and amap-js-api-riding packages
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7355169409) **typescript-automation[bot]** reported that the DefinitelyTyped tests were ready and identified branch-only errors in the xcode and amap-js-api-riding packages
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7355171745) **typescript-automation[bot]** reported user-test differences between the baseline and PR, including missing and newly introduced TypeScript errors, and requested review of the changes
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7355382254) **typescript-automation[bot]** provided the requested performance run results, showing increased errors, symbols, types, and memory usage for the Compiler-Unions native scenario
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7355623817) **typescript-automation[bot]** reported user-test differences between the baseline and PR, including missing and newly introduced TypeScript errors, and requested review of the changes
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7355749195) **typescript-automation[bot]** provided the requested performance run results, including tsc baseline-versus-PR comparisons showing increased errors, symbols, types, and memory usage
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7356992564) **typescript-automation[bot]** reported results from comparing the baseline and PR TypeScript compiler runs across the top 400 repositories and flagged unexpected changes for review
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7356993892) **typescript-automation[bot]** provided additional top-400-repos suite results, including TypeScript build failures and property errors in kortix-ai/CompanyOS
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7356995378) **typescript-automation[bot]** reported additional changes from the top 400 repositories suite, including VS Code projects that failed to build with the old TypeScript compiler and their associated errors
 * [today](https://github.com/microsoft/TypeScript/pull/64375#issuecomment-7356996676) **typescript-automation[bot]** reported additional TypeScript build failures discovered while running the top 400 repositories suite, including failures in Stirling-PDF projects

### [PR microsoft/TypeScript#64749](https://github.com/microsoft/TypeScript/pull/64749) (Closed, `Author: Team`, `For Uncommitted Bug`, **iisaduan**)

**script to fill out missing api functions**

*Add a script to identify missing API functions and document renames, omissions, and recommended replacements.*

 * (7 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **iisaduan**
 * (today) **iisaduan** closed the issue

### [Issue microsoft/TypeScript#64769](https://github.com/microsoft/TypeScript/issues/64769) (Closed, `Won't Fix`)

**Refactor \> \.\.\.  does nothing /  fails silently for \.tsx components that consume css module style\(s\)**

*VS Code’s “Move to New File” refactoring silently fails for TSX components importing CSS modules, triggering a TypeScript server error.*

 * **vs-code-engineering[bot]** assigned to **dbaeumer**
 * **dbaeumer** unassigned **dbaeumer**
 * **RyanCavanaugh** added label `Bug`
 * (today) **RyanCavanaugh** added label `Won't Fix`, and removed label `Bug`
 * [today](https://github.com/microsoft/TypeScript/issues/64769#issuecomment-7354697358) **RyanCavanaugh** said "This doesn't meet the bar for a 6.0 servicing release"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65646](https://github.com/microsoft/TypeScript/pull/65646) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Normalize URI\-valued DocumentIdentifier inputs**

*Normalize and validate URI-valued DocumentIdentifier inputs by delegating JSON unmarshalling to lsproto.DocumentUri.*

 * (1 week ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65674](https://github.com/microsoft/TypeScript/issues/65674) (Open, `Bug`, `Domain: Parser`)

**Auto\-accessors named get or set consume the following class member across a newline**

*Parser incorrectly treats a newline after an auto-accessor named `get` as part of a getter declaration, consuming the following class method.*

 * created by **camc314**
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65674#issuecomment-7174144096) **camc314** mentioned changing oxc’s behavior to align with TypeScript, then reconsidering it as a TypeScript bug and planning to submit a PR
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Parser`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65678](https://github.com/microsoft/TypeScript/issues/65678) (Closed, `Duplicate`)

**panic on invalid thenable yields in async generators**

*TypeScript panics when an async generator yields a thenable-like object followed by a regular value.*

 * created by **camc314**
 * [today](https://github.com/microsoft/TypeScript/issues/65678#issuecomment-7353164966) **RyanCavanaugh** said "Appears to be a duplicate of https://github.com/microsoft/TypeScript/issues/65378 . Non-wasm stacks would be more helpful probably"
 * **RyanCavanaugh** added label `Duplicate`
 * [later](https://github.com/microsoft/TypeScript/issues/65678#issuecomment-7373443242) **camc314** confirmed that the issue appeared to match #65378 but lacked non-WASM stack traces

### [PR microsoft/TypeScript#65679](https://github.com/microsoft/TypeScript/pull/65679) (Open, `For Backlog Bug`)

**Apply ASI after auto\-accessors named \`get\` or \`set\`**

*Fix parsing so line breaks apply automatic semicolon insertion after auto-accessor fields named `get` or `set`.*

 * created by **camc314**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65683](https://github.com/microsoft/TypeScript/issues/65683) (Open, `Bug`, `Domain: JS Emit`, **RyanCavanaugh**, **Copilot**)

**CommonJS emit does not update an exported binding when the assignment target is parenthesized or wrapped in \`as\`, \`\!\`, \`satisfies\` or \`\<T\>\`**

*CommonJS emission fails to update exported bindings when assignment, update, or destructuring targets are parenthesized or wrapped in TypeScript operators.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JS Emit`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65684](https://github.com/microsoft/TypeScript/issues/65684) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**Hover shows the text of \`@default\` JSDoc tag as Markdown instead of code in TS 7**

*TypeScript 7 renders JSDoc `@default` values as Markdown in VS Code hovers, dropping HTML-like text and collapsing multiline objects instead of preserving code formatting.*

 * created by **andreww2012**
 * [today](https://github.com/microsoft/TypeScript/issues/65684#issuecomment-7352700769) **Shreya657** asked to be assigned the issue while offering to reproduce the behavior, trace `@default` hover documentation rendering, and add a fix with regression tests
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65686](https://github.com/microsoft/TypeScript/issues/65686) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**API: getTypeAtLocation returns the error type for an identifier inside a type reference**

*getTypeAtLocation incorrectly returns the error type for identifiers within type references, while the enclosing type reference resolves correctly.*

 * created by **LukasTy**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65694](https://github.com/microsoft/TypeScript/issues/65694) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**Regression from 6\.0: inside a namespace, a lowercase JSX tag is emitted as the namespace member of the same name \(\`\<label\>\` becomes \`createElement\(App\.label\)\`\)**

*TypeScript 7.x regresses JSX emission inside namespaces by resolving lowercase intrinsic tags to same-named namespace members instead of string element names.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65696](https://github.com/microsoft/TypeScript/issues/65696) (Open, `Suggestion`)

**Feature Request: Scopes in source maps**

*Request TypeScript support for emitting ECMA-426 source map scopes to improve debugging of original names, stack traces, and expression evaluation.*

 * created by **robpalme**
 * **RyanCavanaugh** added label `Suggestion`

### [Issue microsoft/TypeScript#65710](https://github.com/microsoft/TypeScript/issues/65710) (Closed, `Not a Defect`)

**TS2563 drops errors in a later file depending on file order and \`\-\-checkers\`**

*TS2563 in an oversized first file suppresses the expected TS2322 diagnostic in a later file depending on file order and checker count.*

 * created by **maschwenk**
 * **RyanCavanaugh** added label `Not a Defect`
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65710#issuecomment-7284922075) **RyanCavanaugh** said "Hitting boundary condition edges differently depending on checker count is why the checker count flag isn't dynamic in the first place - it's an expected non-invariant."
 * [today](https://github.com/microsoft/TypeScript/issues/65710#issuecomment-7364271282) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [Issue microsoft/TypeScript#65711](https://github.com/microsoft/TypeScript/issues/65711) (Open, `Needs Investigation`, **johnfav03**)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors detected while analyzing 300 popular TypeScript repositories, with results from 238 successfully analyzed repositories.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228898952) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely with an undefined error for tastejs/todomvc and provided affected-repository details, recent requests, and reproduction steps
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228899664) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition caused by an unexpected KindBinaryExpression trivia node, affecting mrdoob/three.js and providing raw error and replay artifacts
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228900536) **typescript-automation[bot]** reported a runtime slice-bounds panic while handling a cross-project `textDocument/implementation` request
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **johnfav03**

### [Issue microsoft/TypeScript#65712](https://github.com/microsoft/TypeScript/issues/65712) (Open, `Needs Investigation`, **johnfav03**)

**\[ServerErrors\]\[TypeScript\] main**

*Main reports server errors while analyzing 300 popular TypeScript repositories, with most failures caused by timeouts and unknown errors.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230700450) **typescript-automation[bot]** reported a panic in the TypeScript language server while handling a custom/textDocument/sourceDefinition request, affecting apache/echarts and providing raw error and replay artifacts
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230701122) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition when processing a KindCallExpression, affecting the ReactiveX/rxjs repository and providing artifact and replay references
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230701817) **typescript-automation[bot]** reported a panic during `textDocument/formatting` caused by a failed "Token end is child end" assertion and included a stack trace
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **johnfav03**

### [Issue microsoft/TypeScript#65717](https://github.com/microsoft/TypeScript/issues/65717) (Open, `Bug`, `Domain: tsc: --incremental`)

**\`\-\-incremental\` keeps a stale TS2451 after a module augmentation is removed**

*Incremental TypeScript builds retain stale TS2451 duplicate-declaration errors after a conflicting module augmentation is removed, until the build-info file is deleted.*

 * created by **abrahamguo**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: tsc: --incremental`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65728](https://github.com/microsoft/TypeScript/issues/65728) (Open, `Bug`, `Domain: JSDoc`)

**JS: \`import\(\)\` type in a JSDoc cast under a top\-level \`await\` reports TS2307**

*Top-level await causes module resolution to fail for import() types in JSDoc casts, producing TS2307 instead of validating the resulting value.*

 * created by **johnsoncodehk**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: JSDoc`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65729](https://github.com/microsoft/TypeScript/issues/65729) (Open, `Needs More Info`)

**tsc\.exe on Windows fails to resolve @types/\* junctions \(TS2688\) when run from a long path**

*On Windows, tsc.exe fails with TS2688 resolving @types packages represented by junctions when installed under long paths because it lacks longPathAware support.*

 * created by **maciej-perplexity**
 * **RyanCavanaugh** added label `Needs More Info`
 * [today](https://github.com/microsoft/TypeScript/issues/65729#issuecomment-7353291567) **RyanCavanaugh** reported being unable to reproduce the issue on Windows build 26300 with versions 7.0.2 and 7.1.0-beta, including long executable paths, and requested trace output, junction and target paths, and the PowerShell version

### [PR microsoft/TypeScript#65741](https://github.com/microsoft/TypeScript/pull/65741) (Closed, `For Backlog Bug`)

**Reject U\+0085 and U\+200B as source whitespace**

*Reject U+0085 and U+200B as invalid JavaScript and TypeScript source whitespace, reporting TS1127 with updated scanner tests and fixtures.*

 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65741#issuecomment-7290950884) **arminazimi** said "@microsoft-github-policy-service agree"
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65741#issuecomment-7292927956) **RyanCavanaugh** said "Why not remove those cases from IsWhiteSpaceSingleLine instead?"
 * [today](https://github.com/microsoft/TypeScript/pull/65741#issuecomment-7360072126) **RyanCavanaugh** said "Closing in favor of #65764"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65742](https://github.com/microsoft/TypeScript/issues/65742) (Open, `Bug`, `Domain: check: Contextual Types`)

**\`\(\) =\> NoInfer\<T\>\` rejects \`async \(\) =\> Promise\.reject\(\.\.\.\)\`, which \`\(\) =\> T\` accepts**

*TypeScript rejects an async callback returning Promise.reject with NoInfer<T>, despite accepting equivalent non-NoInfer or explicitly typed callbacks.*

 * created by **jordanburke**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65742#issuecomment-7292745534) **RyanCavanaugh** said "Why are you writing U | NoInfer in the first place?"
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65742#issuecomment-7293568449) **jordanburke** clarified the repro with a two-type-parameter `fold`, explained that `NoInfer<T>` rejects async callbacks for mixed value-and-promise types, and noted the issue had been updated with a simpler reproduction
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: check: Contextual Types`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65743](https://github.com/microsoft/TypeScript/pull/65743) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Allow private identifiers in optional chains and lower them correctly**

*Enable optional chaining with private identifiers and correctly preserve short-circuiting, receiver binding, deletion, and mixed-chain behavior during lowering.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7328040387) **RyanCavanaugh** said "@copilot you're duplicating code here with the es2020 transform, try to refactor this so it's not so duplicative"
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7328767670) **Copilot** reported refactoring the ES2020 lowering logic into a shared `optionalChainLowering` engine, removing duplication while preserving existing behavior, and noted an uncovered emit change for optional call chains
 * [today](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7355051267) **RyanCavanaugh** asked Copilot to address its self-feedback and highlighted Wes's concern about avoiding duplicate optional-chain traversal in the class fields transformer
 * [today](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7355597008) **Copilot** explained that commit dbb3d5a2c addressed the feedback by preserving class-fields handling for optional chains and adding regression coverage for non-null assertions
 * [today](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7362251062) **RyanCavanaugh** said "@copilot fix the CR comments, or if they're already addressed, mark them as such"
 * [today](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7362326914) **Copilot** reported that all seven review items were addressed in commit 8b37bcd15, including regression coverage and a test rename, but the threads remained open because they could not mark them resolved

### [Issue microsoft/TypeScript#65747](https://github.com/microsoft/TypeScript/issues/65747) (Closed, `Bug`, `Domain: Declaration Emit`, **RyanCavanaugh**, **Copilot**)

**tsgo: panic "Unhandled top\-level node in declaration emit: KindBindingElement" when a destructured binding shadowing a function gets a property assignment**

*TypeScript 7’s declaration emitter panics on a destructured binding shadowing a function when the binding receives a property assignment.*

 * created by **mistyhey**
 * (today) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65751](https://github.com/microsoft/TypeScript/issues/65751) (Closed, `External`)

**TS7 LSP: closing one URI of a file drops the open text of another URI naming the same file \(file:///D:/… and file:///d:/…\)**

*TS7 mishandles case-variant Windows file URIs, so closing one URI removes another’s open overlay and causes crashes or stale text.*

 * created by **YevheniiKotyrlo**
 * [today](https://github.com/microsoft/TypeScript/issues/65751#issuecomment-7353458342) **RyanCavanaugh** explained that the host should use a consistent URI, keep one open document buffer, and send `didClose` only after the final editor session closes it; argued that crashing appropriately signals a spec-violating client
 * **RyanCavanaugh** added label `External`

### [PR microsoft/TypeScript#65753](https://github.com/microsoft/TypeScript/pull/65753) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Fix NodeBuilder porting bug**

*Fix a NodeBuilder porting bug identified during review of nearby code.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65754](https://github.com/microsoft/TypeScript/pull/65754) (Closed, `Author: Team`, `For Milestone Bug`, **ahejlsberg**)

**Fix issue related to canonicalization of type references in relation caches**

*Fixes canonicalization of type references in relation caches, resolving an associated type ordering bug.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7331193529) **typescript-automation[bot]** provided the requested performance-run results, including baseline-versus-PR compiler metrics
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7332177814) **typescript-automation[bot]** reported that testing the top 400 repositories with `tsc` showed no differences between the baseline and PR and that everything looked good
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7333350310) **jakebailey** described another type-collision case involving constrained generics and reported that keying on actual types appeared performance-neutral on xstate/vscode
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365075839) **ahejlsberg** explained that recent commits made `isTypeReferenceWithGenericArguments` fully determine canonicalization eligibility, track constrained type parameters, and simplified `writeGenericTypeReferences`; added regression tests for newly handled cases
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365080212) **ahejlsberg** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365081719) **typescript-automation[bot]** reported that the requested test and performance jobs had started, with results links provided or pending
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365604547) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365696687) **typescript-automation[bot]** reported that the user tests comparing the baseline and PR with tsc passed and everything looked good
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365895947) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR metrics
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7366662707) **typescript-automation[bot]** reported that testing the top 400 repositories with `tsc` showed no differences between the baseline and PR and that everything looked good

### [PR microsoft/TypeScript#65755](https://github.com/microsoft/TypeScript/pull/65755) (Open, `For Backlog Bug`)

**fix\(compiler\): invalidate diagnostics for changed module augmentations**

*Fix incremental builds retaining stale TS2451 diagnostics when module augmentations are removed or changed by persisting fingerprints and invalidating affected caches.*

 * created by **Mllkmoha**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65755#issuecomment-7335010956) **Mllkmoha** said "@microsoft-github-policy-service agree"
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65755#issuecomment-7354600541) **Mllkmoha** reported follow-up fixes and regression tests for all three review findings, confirmed the Go test suite passed, and requested workflow approval and maintainer review

### [PR microsoft/TypeScript#65757](https://github.com/microsoft/TypeScript/pull/65757) (Closed, `For Uncommitted Bug`)

**Fix 64769**

*Fixes Move to new file import handling for CSS modules, ambient declarations, CommonJS imports, and cross-directory module resolution.*

 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65757#issuecomment-7341377841) **divyanshutata09** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65757#issuecomment-7352870432) **jakebailey** said "We are not going to be merging any new updates to 6 and below"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65758](https://github.com/microsoft/TypeScript/pull/65758) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**Remove overly\-strong agent validation instructions**

*Relax agent validation instructions to avoid requiring the full test suite for trivial comment-only changes.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65759](https://github.com/microsoft/TypeScript/pull/65759) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Synchronize CommonJS exports for wrapped assignment targets**

*Fix CommonJS emit to synchronize exports when assignments, updates, or destructuring target identifiers wrapped in parentheses or erased TypeScript expressions.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65760](https://github.com/microsoft/TypeScript/pull/65760) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Respect lexical shadowing when binding expando assignments**

*Fix expando assignment binding to respect lexical shadowing and prevent declaration-emit panics, including incremental noEmit signature generation.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `Author: Team`
 * [today](https://github.com/microsoft/TypeScript/pull/65760#issuecomment-7360303541) **RyanCavanaugh** questioned whether `lookupName` was actually the broken function and asked for the assumptions behind the fix to be reconsidered
 * [today](https://github.com/microsoft/TypeScript/pull/65760#issuecomment-7360373104) **Copilot** clarified that `lookupName` handled expando-only resolution, identified the defect in the caller’s skipped loop-scope probe, and confirmed the patch corrected that search without affecting general identifier resolution

### [PR microsoft/TypeScript#65761](https://github.com/microsoft/TypeScript/pull/65761) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Return declared type from getTypeAtLocation for names inside type references**

*Fix getTypeAtLocation to return referenced symbols’ declared types for names within type references instead of error types.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `Author: Team`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65762](https://github.com/microsoft/TypeScript/pull/65762) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Avoid qualifying intrinsic JSX tag names**

*Prevent intrinsic JSX tag names from being namespace-qualified while preserving qualification for components and JSX expressions across runtime modes.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#65763](https://github.com/microsoft/TypeScript/pull/65763) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Render \`@default\` JSDoc tag text as a code block in hover**

*Render JSDoc `@default` tag content as a TSX code block in hover and completion documentation, preserving existing code blocks.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#65764](https://github.com/microsoft/TypeScript/pull/65764) (Closed, `Author: Team`, `For Backlog Bug`, **RyanCavanaugh**)

**Don't treat U\+0085 and U\+200B as whitespace**

*Correct whitespace handling by excluding U+0085 NEXT LINE and U+200B ZERO WIDTH SPACE from scanners, formatting, and JSX processing.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Backlog Bug`, and assigned to **RyanCavanaugh**

### [PR microsoft/TypeScript#65765](https://github.com/microsoft/TypeScript/pull/65765) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Use the work disk for temp files in release maintenance**

*Redirect TMPDIR to the work disk during release maintenance to ensure sufficient space for builds.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65766](https://github.com/microsoft/TypeScript/pull/65766) (Closed, `Author: Team`, `For Uncommitted Bug`, **navya9singh**)

**Fix native Visual Studio Find All References grouping and metadata**

*Fix native Visual Studio Find All References by correcting the capability name and including resolution status metadata for grouped, typed results.*

 * created by **navya9singh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **navya9singh**
 * (today) **navya9singh** closed the issue

### [PR microsoft/TypeScript#65767](https://github.com/microsoft/TypeScript/pull/65767) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Use exact files in virtual tsconfig for public API check test**

*Update the virtual tsconfig for public API checks to include only exact target files and exclude lib.d.ts files.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65768](https://github.com/microsoft/TypeScript/pull/65768) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Make release maintenance parameters optional when run manually**

*Allow release maintenance parameters to be optional during manual runs instead of requiring a space-filled default value.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65769](https://github.com/microsoft/TypeScript/pull/65769) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Fix \`isNameFirst\` effect on Go VisitEachChild and RemoteNode\.forEachChild**

*Restore source-order traversal for JSDoc property and parameter tags in Go VisitEachChild and client RemoteNode.forEachChild.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65770](https://github.com/microsoft/TypeScript/pull/65770) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Rehash recently modified codegen inputs**

*Rehash recently modified code-generation inputs to avoid stale fingerprint-cache results when coarse timestamps and unchanged file sizes hide content changes.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **DanielRosenwasser** closed the issue

### [Issue microsoft/TypeScript#65771](https://github.com/microsoft/TypeScript/issues/65771) (Closed)

**False positive on invalid assignment on partial record**

*TypeScript incorrectly accepts assigning a scalar value to a computed property of a partial record requiring array values.*

 * created by **hkleungai**
 * [today](https://github.com/microsoft/TypeScript/issues/65771#issuecomment-7368228904) **MartinJohns** said "Duplicate of #38663."
 * [today](https://github.com/microsoft/TypeScript/issues/65771#issuecomment-7368408466) **hkleungai** said "Closing the issue. "
 * (today) **hkleungai** closed the issue
 * (today) **hkleungai** closed the issue

