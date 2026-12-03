# Report for 2026-11-27 (Friday, November 27th, 2026)

10 different users commented on 17 different issues.

## Recommended Actions

 * Moderation
    * @ag7120040-del posted content requiring moderation (Decision-1 score 0.932) in [microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233444122)
    * @ag7120040-del posted content requiring moderation (Decision-1 score 0.469) in [microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233451881)
    * @ag7120040-del posted content requiring moderation (Decision-1 score 0.940) in [microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233457792)
    * @ag7120040-del posted content requiring moderation (Decision-1 score 0.407) in [microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233467013)
    * @ag7120040-del posted content requiring moderation (Decision-1 score 0.706) in [microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233475070)
 * Response Recommended
    * @Plecra provided technical clarification about handling divergence and offered to walk through additional examples in [microsoft/TypeScript#26914](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-7238942590)

## Activity Summary

### [Issue microsoft/TypeScript#26242](https://github.com/microsoft/TypeScript/issues/26242) (Open, `Suggestion`, `Needs Proposal`, **weswigham**)

**Proposal: Partial Type Argument Inference**

*Proposes syntax for partial type argument inference, allowing selected generic parameters to be explicitly specified while others are inferred.*

 * [34 weeks ago](https://github.com/microsoft/TypeScript/issues/26242#issuecomment-4184161483) **eduardocque** suggested extending TypeScript generic inference to cover this scenario
 * [34 weeks ago](https://github.com/microsoft/TypeScript/issues/26242#issuecomment-4184231167) **RobMayer** clarified that the cited proposal already covered the use case and illustrated type inference with a TypeScript example
 * [34 weeks ago](https://github.com/microsoft/TypeScript/issues/26242#issuecomment-4184239189) **eduardocque** said "alright, thanks for the clarification in that case, will keep an eye in this issue"
 * [later](https://github.com/microsoft/TypeScript/issues/26242#issuecomment-7241177205) **Atulin** said "10 years in a limbo, whew"

### [Issue microsoft/TypeScript#26914](https://github.com/microsoft/TypeScript/issues/26914) (Open, `Bug`, `Domain: check: Control Flow`, `Cursed?`)

**Control flow analysis should "work" in unreachable code**

*TypeScript should perform control-flow narrowing in unreachable code instead of reporting impossible errors after an unconditional return.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-7080495698) **Plecra** outlined a proposition-based control-flow and reachability analysis model for TypeScript type checking, including how unreachable code could be represented
 * **RyanCavanaugh** added label `Cursed?`
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-7170655935) **RyanCavanaugh** explained that `where false` does not establish the type of `x`, challenged the proposed reasoning around unreachable code and `HasFoo`, and clarified that the unresolved case involves a preceding `typeof` check and preserving narrowing after an unconditional return
 * [later](https://github.com/microsoft/TypeScript/issues/26914#issuecomment-7238942590) **Plecra** clarified that divergence adds a separate fact to the type environment without changing types, supports later conversions and subtyping checks, and can coexist with Flow node inference

### [Issue microsoft/TypeScript#63227](https://github.com/microsoft/TypeScript/issues/63227) (Closed, `Not a Defect`, **ahejlsberg**)

**Inference from result of generic function no longer produces a union**

*Generic function inference no longer produces the expected union type in TypeScript 6.0, causing a valid deepEqual call to fail.*

 * [2 days ago](https://github.com/microsoft/TypeScript/issues/63227#issuecomment-7167408434) **ahejlsberg** explained that the behavior was an intended effect of #62502, resulting from how inference candidates and regular versus literal object types were prioritized
 * (2 days ago) **ahejlsberg** added label `Not a Defect`, and removed label `Needs Investigation`
 * [today](https://github.com/microsoft/TypeScript/issues/63227#issuecomment-7231455378) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [PR microsoft/TypeScript#64726](https://github.com/microsoft/TypeScript/pull/64726) (Open, `For Backlog Bug`)

**Improve error when an unresolved import matches a global namespace**

*Improve unresolved non-relative import errors by suggesting matching global namespaces and clarifying that they are not importable ambient modules.*

 * (6 weeks ago) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64726#issuecomment-6098553897) **mahesh-desu** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/64726#issuecomment-7236045487) **typescript-automation[bot]** said "The TypeScript team hasn't accepted the linked issue #23185. If you can get it accepted, this PR will have a better chance of being reviewed."

### [Issue microsoft/TypeScript#65703](https://github.com/microsoft/TypeScript/issues/65703) (Closed, `Bug`, **ahejlsberg**, **Copilot**)

**TS 7 folds \`\(2 \*\* 63\) \*\* 3\` in an enum to a negative value**

*TypeScript 7 incorrectly folds enum expressions involving odd powers of 2^63 to negative values instead of JavaScript’s positive results.*

 * created by **pedroteixeira**
 * (later) **ahejlsberg** assigned to **Copilot**, **ahejlsberg**

### [Issue microsoft/TypeScript#65708](https://github.com/microsoft/TypeScript/issues/65708) (Closed, `Not a Defect`)

**Duplicated \`undefined\` in hover**

*TypeScript hover output duplicates `undefined` in optional properties processed through mapped types when `exactOptionalPropertyTypes` is enabled.*

 * created by **cieplypolar**
 * [later](https://github.com/microsoft/TypeScript/issues/65708#issuecomment-7240999402) **ahejlsberg** said "This has been fixed and no longer reproduces in TS 7.0."
 * **ahejlsberg** added label `Not a Defect`

### [Issue microsoft/TypeScript#65709](https://github.com/microsoft/TypeScript/issues/65709) (Closed, `Working as Intended`)

**Regression in TypeScript 7: generic inference for a Ref/tuple intersection**

*TypeScript 7 regresses generic inference for Ref/tuple intersections, inferring from tuple elements instead of the Ref type and rejecting valid calls.*

 * created by **piyota6**
 * [later](https://github.com/microsoft/TypeScript/issues/65709#issuecomment-7240892805) **ahejlsberg** explained that the issue arose from type ordering during inference between `ModelRef<Item[]>` and `Ref<T[]> | T[]`, noting that stable type ordering in TS 7.0 and later selected a different candidate
 * **ahejlsberg** added label `Working as Intended`

### [Issue microsoft/TypeScript#65710](https://github.com/microsoft/TypeScript/issues/65710) (Closed, `Not a Defect`)

**TS2563 drops errors in a later file depending on file order and \`\-\-checkers\`**

*TS2563 in an oversized first file suppresses the expected TS2322 diagnostic in a later file depending on file order and checker count.*

 * created by **maschwenk**

### [Issue microsoft/TypeScript#65711](https://github.com/microsoft/TypeScript/issues/65711) (Open, `Needs Investigation`, **johnfav03**)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors detected while analyzing 300 popular TypeScript repositories, with results from 238 successfully analyzed repositories.*

 * created by **typescript-automation[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228894742) **typescript-automation[bot]** reported a panic while handling a `textDocument/diagnostic` request in the TypeScript language server for the Chart.js repository
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228895424) **typescript-automation[bot]** reported a panic in textDocument/prepareCallHierarchy for Modernizr/Modernizr and provided artifact and replay references
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228896163) **typescript-automation[bot]** reported a panic while handling a textDocument/diagnostic request affecting the ajaxorg/ace repository, including replay artifacts and recent request details
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228896752) **typescript-automation[bot]** reported a panic in `textDocument/typeDefinition` caused by an unexpected AST trivia state, reproduced it in `moment/moment`, and provided artifact and replay references while noting the old server succeeded
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228897488) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition caused by a path containing a URL query or fragment
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228898235) **typescript-automation[bot]** reported a panic in textDocument/documentHighlight caused by an unexpected KindIdentifier in a KindBinaryExpression’s trivia, affecting the nwjs/nw.js repository and including artifact and replay references
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228898952) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely with an undefined error for tastejs/todomvc and provided affected-repository details, recent requests, and reproduction steps
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228899664) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition caused by an unexpected KindBinaryExpression trivia node, affecting mrdoob/three.js and providing raw error and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65711#issuecomment-7228900536) **typescript-automation[bot]** reported a runtime slice-bounds panic while handling a cross-project `textDocument/implementation` request

### [Issue microsoft/TypeScript#65712](https://github.com/microsoft/TypeScript/issues/65712) (Open, `Needs Investigation`, **johnfav03**)

**\[ServerErrors\]\[TypeScript\] main**

*Main reports server errors while analyzing 300 popular TypeScript repositories, with most failures caused by timeouts and unknown errors.*

 * created by **typescript-automation[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230690680) **typescript-automation[bot]** reported a panic in textDocument/formatting caused by the assertion "Token end is child end" and included a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230691327) **typescript-automation[bot]** reported a panic in textDocument/implementation during cross-project handling caused by an unexpected KindIdentifier in a KindCallExpression's trivia
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230691954) **typescript-automation[bot]** reported a panic during cross-project handling of a textDocument/references request, caused by an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230692681) **typescript-automation[bot]** reported a runtime slice-bounds panic during cross-project handling in the language service
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230693291) **typescript-automation[bot]** reported a compiler panic caused by a path containing a URL query or fragment, including a module-resolution stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230693975) **typescript-automation[bot]** reported a panic during `textDocument/formatting` caused by the failed assertion "Token end is child end"
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230694623) **typescript-automation[bot]** reported a panic in textDocument/documentHighlight caused by an unexpected KindIdentifier in KindBinaryExpression trivia
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230695269) **typescript-automation[bot]** reported a panic in textDocument/documentHighlight caused by an unexpected KindIdentifier in the trivia of a KindArrayLiteralExpression
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230695945) **typescript-automation[bot]** reported a panic in textDocument/formatting caused by the failed assertion "Token end is child end" and included a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230696597) **typescript-automation[bot]** reported a panic while handling `textDocument/hover` in drizzle-orm, including stack-trace details and replay artifacts; noted that the old server completed successfully
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230697295) **typescript-automation[bot]** reported that the server connection closed prematurely with an undefined error for openclaw/openclaw and provided request logs, artifact links, and reproduction steps
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230697910) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely while processing RocketChat/Rocket.Chat, including recent requests and artifact links
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230698576) **typescript-automation[bot]** reported a panic in `textDocument/implementation` during cross-project handling, involving an unexpected `KindIdentifier` in an array literal’s trivia
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230699178) **typescript-automation[bot]** reported a panic in textDocument/implementation during cross-project handling caused by an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230699801) **typescript-automation[bot]** reported a panic in `custom/textDocument/sourceDefinition` caused by an unexpected AST trivia kind, including the stack trace and affected `immich-app/immich` repository artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230700450) **typescript-automation[bot]** reported a panic in the TypeScript language server while handling a custom/textDocument/sourceDefinition request, affecting apache/echarts and providing raw error and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230701122) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition when processing a KindCallExpression, affecting the ReactiveX/rxjs repository and providing artifact and replay references
 * [today](https://github.com/microsoft/TypeScript/issues/65712#issuecomment-7230701817) **typescript-automation[bot]** reported a panic during `textDocument/formatting` caused by a failed "Token end is child end" assertion and included a stack trace

### [Issue microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713) (Closed)

**Error undefined**

*Reports an undefined error involving a trigonometric expression with π, cosine, sine, and square-root notation.*

 * created by **ag7120040-del**
 * [today](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233444122) **ag7120040-del** said "My comment is this asociarse with me proffesion"
 * [today](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233451881) **ag7120040-del** said "Speak English and fransh"
 * [today](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233457792) **ag7120040-del** said "Study un the university sena"
 * [today](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233467013) **ag7120040-del** said "More expensive and study un the Canada "
 * [today](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233475070) **ag7120040-del** said "Thanks My people i'm latín american"

### [Issue microsoft/TypeScript#65714](https://github.com/microsoft/TypeScript/issues/65714) (Closed)

**My latín american great**

*The issue contains an unclear, non-reproducible report with insufficient information to identify the requested change or problem.*

 * created by **ag7120040-del**

### [PR microsoft/TypeScript#65715](https://github.com/microsoft/TypeScript/pull/65715) (Closed, `For Backlog Bug`)

**fix\(65433\): restore ASI semicolon hint for U\+2028/U\+2029**

*Restore TypeScript’s missing-semicolon hint across U+2028 and U+2029 line separators by fixing trivia scanning and UTF-8 character detection.*

 * created by **smg99**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65716](https://github.com/microsoft/TypeScript/pull/65716) (Closed, `Author: Team`, `For Uncommitted Bug`, **ahejlsberg**, **Copilot**)

**Fix enum exponentiation folding at the int64 boundary**

*Fix enum exponentiation folding at the int64 boundary to prevent overflow while preserving valid negative endpoint values and adding coverage.*

 * created by **ahejlsberg**
 * (later) **ahejlsberg** assigned to **Copilot**, **ahejlsberg**
 * (later) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65717](https://github.com/microsoft/TypeScript/issues/65717) (Open, `Bug`, `Domain: tsc: --incremental`)

**\`\-\-incremental\` keeps a stale TS2451 after a module augmentation is removed**

*Incremental TypeScript builds retain stale TS2451 duplicate-declaration errors after a conflicting module augmentation is removed, until the build-info file is deleted.*

 * created by **abrahamguo**

### [PR microsoft/TypeScript#65718](https://github.com/microsoft/TypeScript/pull/65718) (Open, `For Backlog Bug`)

**Preserve dependency invalidation after large watch batches**

*Preserve dependency invalidation during large watch-event batches to prevent stale diagnostics when files switch between disk and unsaved contents.*

 * created by **benjibunbun**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65718#issuecomment-7241804056) **benjibunbun** said "@microsoft-github-policy-service agree"

