# Report for 2026-12-12 (Saturday, December 12th, 2026)

11 different users commented on 16 different issues.

## Recommended Actions

 * Response Recommended
    * @RealThanhNguyxn provided validation that the emitted JavaScript ran correctly on Node in [microsoft/TypeScript#65427](https://github.com/microsoft/TypeScript/pull/65427#issuecomment-7665479245)
    * @caiotheodoro provided concrete environment validation and runtime failure details supporting the proposed fix in [microsoft/TypeScript#65853](https://github.com/microsoft/TypeScript/pull/65853#issuecomment-7658013344)
    * @ktfth provided details about the methodology used to identify and validate the proposed fix in [microsoft/TypeScript#65929](https://github.com/microsoft/TypeScript/pull/65929#issuecomment-7658800036)
    * @Arjun2066 volunteered to investigate item 2 and provide a targeted fix with regression tests in [microsoft/TypeScript#65941](https://github.com/microsoft/TypeScript/issues/65941#issuecomment-7670254213)
    * @Arjun2066 asked whether maintainers would be open to a community-contributed fix for the backlog issue in [microsoft/TypeScript#65945](https://github.com/microsoft/TypeScript/issues/65945#issuecomment-7669910236)

## Activity Summary

### [Issue microsoft/TypeScript#64930](https://github.com/microsoft/TypeScript/issues/64930) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 regression: circular type alias accepts an assignment it should reject \(opposite of \#64891\)**

*TypeScript 7.1 regresses by allowing incompatible circular generic handler assignments that should produce TS2322 errors.*

 * (2 days ago) **ahejlsberg** added label `Not a Defect`, and removed labels `Bug`, `Domain: check: Order Dependence`
 * [today](https://github.com/microsoft/TypeScript/issues/64930#issuecomment-7663453109) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [PR microsoft/TypeScript#65427](https://github.com/microsoft/TypeScript/pull/65427) (Open, `For Backlog Bug`)

**Fix downlevel emit for private names in for\-in/for\-of assignment targets**

*Fix downleveling of private names in for-in/of and destructuring assignment targets to avoid invalid loop syntax and preserve evaluation order.*

 * (1 month ago) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65427#issuecomment-7665479245) **RealThanhNguyxn** said "Added es2015 to the target matrix with baselines. I ran the emitted JS on Node and the output is correct."

### [Issue microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 RC regression: \`dict\['constructor'\]\` on an interface assumes the type of \`Object\.prototype\.constructor\`**

*TypeScript 7.1 RC incorrectly treats indexed access to Object.prototype members on string-indexed interfaces as their inherited types.*

 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7562111414) **Yash-Tamboli** followed up on the backward compatibility versus consistency discussion in index signature resolution and requested review of PR #65846, which included regression tests and compiler baseline validation
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7599399361) **ahejlsberg** said "I'm closing this as "Not a defect" as the current behavior is correct."
 * **ahejlsberg** added label `Not a Defect`
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7663452659) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [Issue microsoft/TypeScript#65852](https://github.com/microsoft/TypeScript/issues/65852) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 regression: contravariant type parameter of mutually recursive interfaces no longer checked**

*TypeScript 7.1 regresses by accepting an invalid assignment involving contravariant type parameters in mutually recursive interfaces.*

 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65852#issuecomment-7599010712) **ahejlsberg** described order-dependent variance computation for mutually dependent types, explained the shift from reference-order to declaration-order processing, and provided a TypeScript example demonstrating the issue.
 * (2 days ago) **ahejlsberg** added label `Not a Defect`, and removed label `Needs Investigation`
 * [today](https://github.com/microsoft/TypeScript/issues/65852#issuecomment-7663452266) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [PR microsoft/TypeScript#65853](https://github.com/microsoft/TypeScript/pull/65853) (Open, `For Backlog Bug`)

**Rewrite relative import extensions in script files**

*Rewrite relative import extensions in script files containing dynamic imports or CommonJS require calls when enabled.*

 * (4 days ago) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65853#issuecomment-7524378753) **RyanCavanaugh** said "@caiotheodoro what environment are you running non-modules with import-rewritten import expressions in them in?"
 * [today](https://github.com/microsoft/TypeScript/pull/65853#issuecomment-7658013344) **caiotheodoro** provided end-to-end verification that dynamic import() is valid in classic scripts and bundler/Bun contexts, showed that pre-fix .mts specifiers failed while .mjs specifiers worked, and explained why moduleDetection: "force" was not a substitute

### [Issue microsoft/TypeScript#65886](https://github.com/microsoft/TypeScript/issues/65886) (Open, `Bug`, `Domain: check: Order Dependence`, **ahejlsberg**)

**7\.1 regression: declaration order of two recursive interfaces hides TS2322 \(6\.0\.3 and 7\.0\.2 hide it by check order\)**

*TypeScript 7.1+ incorrectly accepts an invalid assignment between recursive interfaces, with error reporting dependent on declaration order.*

 * (2 days ago) **ahejlsberg** added label `Duplicate`, and removed label `Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65886#issuecomment-7621210766) **vivere-dally** reported an order- and file-order-dependent type-checking bug in 7.1.1-rc and 7.2.0-dev, provided a self-referential generic reproduction, and identified a likely variance-cache issue in `getVariancesWorker`
 * [today](https://github.com/microsoft/TypeScript/issues/65886#issuecomment-7661068488) **ahejlsberg** explained that a missing step for clearing temporary variance assignments caused order-dependent, uncached `TernaryUnknown` results during circular variance computation, and identified the required fix
 * (today) **ahejlsberg** added labels `Bug`, `Domain: check: Order Dependence`, and removed label `Duplicate`

### [PR microsoft/TypeScript#65929](https://github.com/microsoft/TypeScript/pull/65929) (Closed, `For Backlog Bug`)

**Decide whether an async body writes to \`super\` before substituting its \`super\` accesses**

*Compute async bodies’ super-property assignment status before substitution, correctly handling nested arrows, for-in/of heads, non-null assertions, and type assertions.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65929#issuecomment-7630953240) **RyanCavanaugh** argued that the contribution guidelines did not sufficiently discourage low-value, agent-generated third-party PRs and emphasized the project's limited review capacity
 * (yesterday) **RyanCavanaugh** closed the issue
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65929#issuecomment-7636950214) **ktfth** acknowledged the clarification about discouraging low-value, agent-generated third-party PRs
 * [today](https://github.com/microsoft/TypeScript/pull/65929#issuecomment-7658800036) **ktfth** explained that they used a risk map, prior failure analysis, fuzzy testing, and review to target valuable uncovered cases, and stated that they controlled the fix

### [Issue microsoft/TypeScript#65941](https://github.com/microsoft/TypeScript/issues/65941) (Open)

**Pre\-existing iterator/generator issues: union generator next type, cached TS2489/TS2490 suppression, and unannotated yield\* with never next type**

*Reports pre-existing TypeScript generator and iterator bugs involving union next types, cached diagnostic suppression, and unannotated yield* with never.*

 * created by **RyanCavanaugh**
 * [later](https://github.com/microsoft/TypeScript/issues/65941#issuecomment-7670254213) **Arjun2066** stated an intent to investigate the cached iteration-type diagnostics issue, reproduce TS2489/TS2490 suppression, and add regression tests while excluding the other issues

### [Issue microsoft/TypeScript#65945](https://github.com/microsoft/TypeScript/issues/65945) (Open, **ahejlsberg**)

**Literal widened to \`string\` in generic inference when the contextual type comes from an inferred return type**

*TypeScript 7.1 regresses by widening string literals during generic inference when contextual types derive from inferred return types.*

 * created by **olance-mercateam**
 * [later](https://github.com/microsoft/TypeScript/issues/65945#issuecomment-7669910236) **Arjun2066** offered to investigate and contribute a fix, reproduced the TS2322 regression, confirmed that explicitly specifying the generic type avoided it, and proposed adding a regression test based on changes in #65617

### [Issue microsoft/TypeScript#65949](https://github.com/microsoft/TypeScript/issues/65949) (Open)

**\`tsc \-\-lsp\`: a deleted file that is restored stays missing if the client reported its deletion twice**

*`tsc --lsp` fails to recognize a restored file after receiving duplicate deletion notifications, leaving stale diagnostics and types.*

 * created by **YGTao**
 * [today](https://github.com/microsoft/TypeScript/issues/65949#issuecomment-7655999805) **mkhlz** mentioned using the `--single-delete` switch to trace changes after the second delete notification and develop a test for diagnostic recovery when the file returns

### [PR microsoft/TypeScript#65950](https://github.com/microsoft/TypeScript/pull/65950) (Open, `Author: Team`, `For Uncommitted Bug`, **ahejlsberg**)

**Fix reference order dependence in variance computation**

*Remove reference-order dependence in variance computation for types containing multiple circularities.*

 * created by **ahejlsberg**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7661772380) **ahejlsberg** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7661773438) **typescript-automation[bot]** reported that the requested test and performance jobs had started, with results linked for each build
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662143035) **typescript-automation[bot]** reported that the DT tests completed with branch-only errors in the gulp-dart-sass and knex-cleaner packages
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662202741) **typescript-automation[bot]** reported that the user tests comparing the baseline and PR with tsc passed and everything looked good
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662287933) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and pull request
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662926436) **typescript-automation[bot]** reported results from comparing the baseline and PR across the top 400 repositories, highlighting a changed build outcome in apify/crawlee and asking the maintainer to investigate
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662927091) **typescript-automation[bot]** reported additional changes from the top-400 repositories suite, including build failures and TypeScript errors in Bokeh projects
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662927743) **typescript-automation[bot]** reported additional changes and build failures found while running the top 400 repositories suite, including unresolved module errors in nexu-io/open-design
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662928333) **typescript-automation[bot]** reported additional changes from the top 400 repositories suite, including build failures and TypeScript errors in paperclipai/paperclip
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662928988) **typescript-automation[bot]** reported top-400-repository suite results showing widespread build failures and specific TypeScript errors in vercel-labs/json-render
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662929651) **typescript-automation[bot]** reported additional TypeScript changes and build failures found while running the top 400 repositories suite, including errors in vercel/ai

### [PR microsoft/TypeScript#65951](https://github.com/microsoft/TypeScript/pull/65951) (Open, `For Backlog Bug`)

**Narrow dependent destructured bindings with defaults**

*Improve narrowing of dependent destructured bindings by preserving discriminant-based types while correctly handling defaults across object and tuple patterns.*

 * created by **huadeng408**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65952](https://github.com/microsoft/TypeScript/pull/65952) (Open, `For Backlog Bug`)

**Preserve U\+FEFF in the native API WTF\-8 decoder**

*Ensure the native API’s WTF-8 decoder preserves U+FEFF consistently, including WASM decoding, string tables, MessagePack strings, and file reads.*

 * created by **huadeng408**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [Issue microsoft/TypeScript#65953](https://github.com/microsoft/TypeScript/issues/65953) (Open)

**\`tsc \-\-incremental\` points to the wrong column in related information after two blank\-line edits**

*Incremental TypeScript builds report a stale related-diagnostic column after consecutive blank-line edits, while fresh metadata reports the correct position.*

 * created by **DreamGenX**

### [Issue microsoft/TypeScript#65954](https://github.com/microsoft/TypeScript/issues/65954) (Open)

**\`tsc \-\-incremental \-\-noEmit\` misses TS2322 after removing a file that shadows a re\-export target**

*Incremental no-emit compilation misses TS2322 after removing a file that temporarily shadowed a re-export target, while fresh metadata detects it.*

 * created by **DreamGenX**

### [PR microsoft/TypeScript#65955](https://github.com/microsoft/TypeScript/pull/65955) (Open, `For Backlog Bug`)

**Don't encode a function's JSDoc full signature as a child**

*Fix child encoding traversal to skip function JSDoc full signatures, keeping node indices synchronized and preventing incorrect method body decoding.*

 * created by **ninadvyas**
 * **typescript-automation[bot]** added label `For Backlog Bug`

