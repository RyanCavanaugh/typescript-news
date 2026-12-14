# Report for 2026-12-11 (Friday, December 11th, 2026)

19 different users commented on 51 different issues.

## Recommended Actions

 * Response Recommended
    * @Rudxain reported a type inference limitation and suggested preserving tuple index unions in callback parameters in [microsoft/TypeScript#29841](https://github.com/microsoft/TypeScript/issues/29841#issuecomment-7650249452)
    * @YevheniiKotyrlo provided a proposed patch addressing the Windows synchronous pipe polling issue in [microsoft/TypeScript#65346](https://github.com/microsoft/TypeScript/issues/65346#issuecomment-7634707909)

## Activity Summary

### [Issue microsoft/TypeScript#29841](https://github.com/microsoft/TypeScript/issues/29841) (Open, `Needs Investigation`, `Rescheduled`, **DanielRosenwasser**)

**Improve typings of Array\.map when called on tuples**

*Improve TypeScript’s Array.map typings so mapping a tuple preserves its fixed length and returns a tuple type.*

 * [52 weeks ago](https://github.com/microsoft/TypeScript/issues/29841#issuecomment-3642875750) **petdomaa100** suggested fixing the issue and proposed a dedicated `mapTuple` method or a utility function as workarounds for large-tuple performance concerns
 * [40 weeks ago](https://github.com/microsoft/TypeScript/issues/29841#issuecomment-3980542123) **BarthPaleologue** said "That would be a great feature! Maybe the advent of go for TSC will help make this a reality?"
 * **jakebailey** removed label `Fix Available`
 * [later](https://github.com/microsoft/TypeScript/issues/29841#issuecomment-7650249452) **Rudxain** suggested inferring callback indices for tuple methods as unions of valid unsigned integer literals and provided examples involving `forEach` and `reduce`

### [Issue microsoft/TypeScript#42777](https://github.com/microsoft/TypeScript/issues/42777) (Open, `Docs`)

**Documentation on Supported Version\(s\)**

*Request documentation specifying supported TypeScript versions and which versions would receive security patches.*

 * [5.8 years ago](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-778325490) **davidbarratt** asked whether security fixes covered 2–4 major or minor versions, including whether versions 3.5 and 3.6 would receive patches
 * [5.8 years ago](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-778333672) **RyanCavanaugh** said "Minor. 3.6 would be too old."
 * [yesterday](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-7611063579) **yangmilove2024-cpu** asked the TypeScript team to confirm the security backport policy and servicing cutoff for the TypeScript 5.9.x npm release line, and to provide release-specific third-party component, license, attribution, or SBOM materials for typescript@5.9.3
 * [today](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-7630899592) **RyanCavanaugh** explained that security fixes were generally backported only to the latest version and applicable Visual Studio versions, and clarified that NOTICE.txt contained applicable notices while LICENSE contained the license

### [Issue microsoft/TypeScript#47679](https://github.com/microsoft/TypeScript/issues/47679) (Open, `Needs Investigation`, `Rescheduled`, **sandersn**)

**TypeScript class method decorator not rendering properly in version \>= 1\.63\.2**

*TypeScript method decorators in JSDoc examples render incorrectly in VS Code version 1.63.2 and later.*

 * [1 year ago](https://github.com/microsoft/TypeScript/issues/47679#issuecomment-3495360975) **lionel-rowe** clarified that the underlying bug involved parsing multiline JSDoc tags containing `@`, affecting both EOF and triple-backtick delimiters
 * [1 year ago](https://github.com/microsoft/TypeScript/issues/47679#issuecomment-3495389667) **apendua** explained that a prior attempt to implement vanilla Markdown was rejected because unbalanced backticks in existing JSDoc comments could break, making syntax consensus—not multiline parsing—the primary blocker
 * **jakebailey** removed label `Fix Available`
 * [today](https://github.com/microsoft/TypeScript/issues/47679#issuecomment-7645876879) **chbybnwr** said "put semicolon before decorator"

### [Issue microsoft/TypeScript#49273](https://github.com/microsoft/TypeScript/issues/49273) (Closed, `Bug`, `Domain: JSDoc`)

**\`@\` character in code block renders poorly in tooltip**

*The `@` character in nested code blocks renders incorrectly in VS Code’s hover tooltip, causing malformed documentation display.*

 * **RyanCavanaugh** added label `Needs Human Review`
 * (13 weeks ago) **RyanCavanaugh** closed the issue
 * **RyanCavanaugh** removed label `Needs Human Review`
 * [today](https://github.com/microsoft/TypeScript/issues/49273#issuecomment-7645880438) **chbybnwr** said "put semicolon before decorator"

### [Issue microsoft/TypeScript#65114](https://github.com/microsoft/TypeScript/issues/65114) (Closed, `Needs Investigation`, **andrewbranch**)

**Content mappers that run \`node\` need it on the PATH in VS Code, while tsserver never did**

*TypeScript 7 content mappers fail in VS Code when Node is unavailable on PATH, unlike tsserver plugins that used VS Code’s bundled Node.*

 * created by **alvaro-cuesta**
 * (5 weeks ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65302](https://github.com/microsoft/TypeScript/pull/65302) (Open, `For Backlog Bug`)

**\[api\] Parse a new owner cache entry without holding its lock**

*Avoid deadlocks by parsing new or expired owner-cache entries without holding locks, while preserving safe caching and ownership behavior.*

 * (5 weeks ago) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65302#issuecomment-7630069083) **maschwenk** reported a concurrency edge case in `LoadAndAcquire` that can leak extended-config ownership when concurrent snapshots parse different files, provided a reproducible failing test, and suggested conditionally returning `entry.value`
 * [today](https://github.com/microsoft/TypeScript/pull/65302#issuecomment-7646522639) **cplieger** explained that the leak reproduced in 50 of 50 plain and `-race` runs, described the implemented cache behavior and test adjustment, and reported that the test passed with the fix and failed without it

### [PR microsoft/TypeScript#65304](https://github.com/microsoft/TypeScript/pull/65304) (Open, `For Milestone Bug`, **johnfav03**)

**\[api\] Own the configs a cached extended config extends**

*Fix cached extended-config ownership to prevent snapshot cloning panics when inherited configs lack or lose cache entries, including circular extends.*

 * (5 weeks ago) **typescript-automation[bot]** added label `For Milestone Bug`, and assigned to **johnfav03**
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65304#issuecomment-7597134401) **maschwenk** reported that the branch fix eliminated the n8n language server crash, passing 50/50 reproduction runs and reducing crashes on 7.1.1-rc from 49/50 to 0/50
 * [today](https://github.com/microsoft/TypeScript/pull/65304#issuecomment-7630069776) **maschwenk** reported three reproducible ownership bugs in `ParseAndAcquire` involving unreleased entries and a `Clone` panic, with failing concurrency tests from a Rust port
 * [today](https://github.com/microsoft/TypeScript/pull/65304#issuecomment-7643786769) **cplieger** reported reproducing all three issues consistently, integrating fixes for the reparse leak, reverse `Clone` panic, and partial ownership, and documenting one narrow race condition that remained open; added tests that failed without the fixes and passed with them.

### [Issue microsoft/TypeScript#65346](https://github.com/microsoft/TypeScript/issues/65346) (Open, `Bug`, `Domain: API`)

**Sync API on Windows: "timed out connecting to named pipe" seconds after the server process already exited**

*On Windows, the Sync API reports a named-pipe timeout instead of promptly detecting that the server process exited before pipe initialization.*

 * (1 month ago) **RyanCavanaugh** added labels `Bug`, `Domain: API`, and set milestone to `Backlog`
 * [today](https://github.com/microsoft/TypeScript/issues/65346#issuecomment-7634707909) **YevheniiKotyrlo** provided a proposed patch for Windows pipe polling that checks whether the child process is still running, treats EPERM as running, rethrows non-ENOENT errors, and removes the fixed retry limit and timeout

### [PR microsoft/TypeScript#65582](https://github.com/microsoft/TypeScript/pull/65582) (Closed, `Author: Team`, `For Uncommitted Bug`, **gabritto**)

**Content mapper docs**

*Request to create or improve documentation for the content mapper.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65582#issuecomment-7398845682) **andrewbranch** said "One link to add: https://marketplace.visualstudio.com/items?itemName=andrewbranch.vscode-content-mapper-inspector"
 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65582#issuecomment-7489889370) **gabritto** explained that the docs would hopefully be hosted on the TypeScript website and would initially be linked from the release post
 * (today) **gabritto** closed the issue

### [PR microsoft/TypeScript#65656](https://github.com/microsoft/TypeScript/pull/65656) (Closed, `For Backlog Bug`)

**Add tests for uncovered module resolution and specifier paths**

*Adds compiler tests covering three previously untested module resolution and declaration-emission paths without changing compiler behavior.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65656#issuecomment-7137693605) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * (2 weeks ago) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65657](https://github.com/microsoft/TypeScript/issues/65657) (Closed, `Possible Improvement`)

**No tests cover some module resolution and module specifier cases**

*Add compiler tests covering previously untested module resolution and module specifier code paths, based on bugs found in tsrs.*

 * (2 weeks ago) **RyanCavanaugh** added label `Possible Improvement`, and set milestone to `Backlog`
 * [2 weeks ago](https://github.com/microsoft/TypeScript/issues/65657#issuecomment-7167049728) **magurotuna** said "Thanks! I submitted #65667 with 25 more test cases that we added to tsrs."
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65667](https://github.com/microsoft/TypeScript/pull/65667) (Closed, `For Backlog Bug`)

**Add tests for path edge cases in resolution, emit, and builds**

*Add comprehensive compiler and Go tests covering path edge cases in resolution, declaration emit, source maps, configuration, and builds.*

 * created by **magurotuna**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65873](https://github.com/microsoft/TypeScript/pull/65873) (Open, `For Uncommitted Bug`)

**feat: adds support for package maps**

*Add a TypeScript compiler option to resolve modules exclusively through Node.js package maps, supporting package-manager and Bazel workflows.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7551680572) **typescript-automation[bot]** said "The TypeScript team hasn't accepted the linked issue #64827. If you can get it accepted, this PR will have a better chance of being reviewed."
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7612884419) **iamricard** said "@microsoft-github-policy-service agree company="EngFlow Inc.""
 * [today](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7629669057) **jakebailey** said "This is already very little code (yay) but I'm actually a bit surprised it's all addition and not piggy backing off of the static resolution object we already have?"

### [PR microsoft/TypeScript#65906](https://github.com/microsoft/TypeScript/pull/65906) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Disallow runExternalCode in response files**

*Disallow `--runExternalCode` in response files to prevent innocuous CLI invocations from unexpectedly executing external code.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`
 * (yesterday) **jakebailey** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65906#issuecomment-7637456311) **jakebailey** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65906#issuecomment-7637458258) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and provided the build results link
 * [today](https://github.com/microsoft/TypeScript/pull/65906#issuecomment-7637604166) **typescript-automation[bot]** said "Hey, @jakebailey! I've created #65946 for you."

### [PR microsoft/TypeScript#65909](https://github.com/microsoft/TypeScript/pull/65909) (Closed, `For Uncommitted Bug`)

**Add checker regression tests**

*Add compiler regression tests covering checker edge cases including type cycles, conditional and indexed access, inference variance, limits, re-exports, interfaces, predicates, JSDoc, and unusual literals.*

 * (yesterday) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65909#issuecomment-7600595680) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65911](https://github.com/microsoft/TypeScript/pull/65911) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Harden getExePath\.js against other users**

*Harden executable resolution against cross-user module hijacking by restricting unsafe node_modules paths and validating ownership of POSIX path components.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7604116731) **jakebailey** said "This is getting nasty. I will rethink this."
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7605863305) **jakebailey** said "Well, the only thing I can say here is "I'm sorry"."
 * (today) **jakebailey** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7635743654) **jakebailey** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7635745741) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and completed with results available
 * [today](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7635898904) **typescript-automation[bot]** said "Hey, @jakebailey! I've created #65943 for you."

### [Issue microsoft/TypeScript#65912](https://github.com/microsoft/TypeScript/issues/65912) (Closed, `Bug`, **ahejlsberg**)

**Missing error because narrowing on union depends on size of union**

*Union narrowing incorrectly depends on the union’s size, causing missing errors when discriminant values overlap between enum and numeric members.*

 * **DanielRosenwasser** assigned to **ahejlsberg**
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65912#issuecomment-7604968673) **ahejlsberg** explained that `mapTypesByKeyProperty` failed to recognize value-duplicate discriminants with different type identities, noted the behavior only occurred for unions with at least 10 discriminated variants, and said a fix PR would be submitted
 * **ahejlsberg** added label `Bug`
 * (today) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#65913](https://github.com/microsoft/TypeScript/issues/65913) (Closed, `Fixed`, **ahejlsberg**)

**Narrowing behavior differs depending on name of property**

*Narrowing a discriminated union behaves inconsistently when the discriminant property is named an empty string versus a regular name.*

 * (yesterday) **ahejlsberg** added label `Needs More Info`, and removed label `Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65913#issuecomment-7611665172) **DanielRosenwasser** reported that the behavior reproduced in TypeScript 6.0, linked a Playground example, and noted uncertainty about whether the old language service caused the discrepancy
 * [today](https://github.com/microsoft/TypeScript/issues/65913#issuecomment-7628385571) **ahejlsberg** said "It seems 6.0 had issues around "" property names. Wouldn't be surprised that a falsy check somewhere should have been a check against undefined. Anyways, issue no longer exists best I can tell."
 * (today) **ahejlsberg** added label `Fixed`, and removed label `Needs More Info`
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65914](https://github.com/microsoft/TypeScript/pull/65914) (Closed, `Author: Team`, `For Uncommitted Bug`, **ahejlsberg**)

**Fix discriminant maps for enums and literals with the same value**

*Correct discriminant map generation when enums and literal types share the same value.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65919](https://github.com/microsoft/TypeScript/pull/65919) (Closed, `For Backlog Bug`)

**Fix false deprecation warnings for intersected overloads**

*Fix false deprecation warnings by using the selected overload signature for intersected synthetic methods accessed via dot or bracket notation.*

 * created by **emerardd**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65919#issuecomment-7633341251) **RyanCavanaugh** said "Closing in favor of #65931"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65923](https://github.com/microsoft/TypeScript/issues/65923) (Open)

**Proposal: \`sealed\` classes and members for explicit inheritance contracts**

*Proposes adding `sealed` classes and members to TypeScript to explicitly prevent inheritance or overriding while preserving public construction and controlled extension points.*

 * created by **splincode**

### [Issue microsoft/TypeScript#65924](https://github.com/microsoft/TypeScript/issues/65924) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**Reverse mapped type keeps ECMAScript private names as string keys; since \#64594 they reach \`keyof\` for classes with \`private\` members**

*Reverse mapped types incorrectly expose ECMAScript private names as string keys in `keyof`, regressing class behavior after #64594.*

 * created by **Flarette**
 * [today](https://github.com/microsoft/TypeScript/issues/65924#issuecomment-7630356733) **RyanCavanaugh** said "@Flarette thanks, please have your agent use the agent issue template next time (no worries on this one)"
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [PR microsoft/TypeScript#65925](https://github.com/microsoft/TypeScript/pull/65925) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Use VS Code with ELECTRON\_RUN\_AS\_NODE for content mappers that exec \`node\`**

*Enable VS Code to use ELECTRON_RUN_AS_NODE so content mappers that execute `node` work correctly.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65925#issuecomment-7632336917) **andrewbranch** said "@typescript-bot cherry-pick to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65925#issuecomment-7632339162) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and produced failed results
 * [today](https://github.com/microsoft/TypeScript/pull/65925#issuecomment-7632480215) **typescript-automation[bot]** reported being unable to cherry-pick the PR and provided build logs

### [Issue microsoft/TypeScript#65926](https://github.com/microsoft/TypeScript/issues/65926) (Open)

**\`OwnerCache\.Release\` can delete a newer entry for the same config, and \`createSnapshot\` panics with \`AddOwner: entry not found\`**

*Concurrent OwnerCache.Release calls can remove newer entries, causing createSnapshot to panic when AddOwner cannot find the entry.*

 * created by **maschwenk**

### [PR microsoft/TypeScript#65927](https://github.com/microsoft/TypeScript/pull/65927) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Speed up the parser**

*Optimize the parser using performance improvements identified during development of an alternative code-generating parser.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7630271090) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7630273314) **typescript-automation[bot]** said "Hey @jakebailey, this PR is in an unmergable state, so is missing a merge commit to run against; please resolve conflicts and try again."
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7630304435) **jakebailey** called someone a liar and requested that the TypeScript bot run a faster performance test
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7630307013) **typescript-automation[bot]** reported that the performance test job started and completed with failing results
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7631654334) **typescript-automation[bot]** said "@jakebailey, the perf run you requested failed. You can check the log here."
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7632997106) **typescript-automation[bot]** provided the requested performance-run results, including compiler comparison metrics for the baseline and pull request
 * [today](https://github.com/microsoft/TypeScript/pull/65927#issuecomment-7634264375) **jakebailey** noted that speculative parsing failed to reset parser node counters, affecting checker affinity calculations and retaining discarded nodes

### [PR microsoft/TypeScript#65928](https://github.com/microsoft/TypeScript/pull/65928) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Skip ECMAScript private names when resolving reverse mapped type members**

*Exclude ECMAScript private names when resolving reverse mapped type members so `keyof` does not expose internal symbol names.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65928#issuecomment-7635305954) **RyanCavanaugh** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65928#issuecomment-7635309446) **typescript-automation[bot]** reported that the requested test and build jobs started and provided links to their results, with performance results still pending review
 * [today](https://github.com/microsoft/TypeScript/pull/65928#issuecomment-7636065862) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, linking to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65928#issuecomment-7636075832) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed without issues
 * [today](https://github.com/microsoft/TypeScript/pull/65928#issuecomment-7636336023) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR comparison data
 * [today](https://github.com/microsoft/TypeScript/pull/65928#issuecomment-7637783150) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [PR microsoft/TypeScript#65929](https://github.com/microsoft/TypeScript/pull/65929) (Closed, `For Backlog Bug`)

**Decide whether an async body writes to \`super\` before substituting its \`super\` accesses**

*Compute async bodies’ super-property assignment status before substitution, correctly handling nested arrows, for-in/of heads, non-null assertions, and type assertions.*

 * created by **ktfth**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65929#issuecomment-7630953240) **RyanCavanaugh** argued that the contribution guidelines did not sufficiently discourage low-value, agent-generated third-party PRs and emphasized the project's limited review capacity
 * (today) **RyanCavanaugh** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65929#issuecomment-7636950214) **ktfth** acknowledged the clarification about discouraging low-value, agent-generated third-party PRs

### [PR microsoft/TypeScript#65930](https://github.com/microsoft/TypeScript/pull/65930) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**\[api\] Add checker\.getSymbolFlags, sf\.commonJsModuleIndicator, @deprecated/@internal option markers**

*Expose checker.getSymbolFlags and SourceFile.commonJsModuleIndicator, and add @deprecated/@internal API option markers to improve API tracking.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65930#issuecomment-7632344255) **andrewbranch** said "@typescript-bot cherry-pick to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65930#issuecomment-7632345957) **typescript-automation[bot]** reported that the cherry-pick job to release-7.1 started and completed with failed results
 * [today](https://github.com/microsoft/TypeScript/pull/65930#issuecomment-7632471447) **typescript-automation[bot]** reported that it was unable to cherry-pick the PR and provided a link to the build logs

### [PR microsoft/TypeScript#65931](https://github.com/microsoft/TypeScript/pull/65931) (Open, `Author: Team`, `For Backlog Bug`, **RyanCavanaugh**)

**Respect selected overload deprecation on intersected methods**

*Fix deprecation diagnostics for overloaded methods in intersections so only the selected deprecated overload triggers warnings.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Backlog Bug`, and assigned to **RyanCavanaugh**
 * [today](https://github.com/microsoft/TypeScript/pull/65931#issuecomment-7645850322) **emerardd** said "Thanks for improving the fix and expanding the test coverage! Since this builds on my implementation and regression tests in #65919, would you mind including me as a co-author when merging?"

### [Issue microsoft/TypeScript#65932](https://github.com/microsoft/TypeScript/issues/65932) (Open)

**API: clarify getTypeAtPosition token semantics and consider an expression\-level alternative**

*Clarify that getTypeAtPosition reports token-level types and consider an expression-level alternative for retrieving complete expression types.*

 * created by **shining-mind**

### [Issue microsoft/TypeScript#65933](https://github.com/microsoft/TypeScript/issues/65933) (Open)

**Stack overflow in getDeclaredTypeOfAlias when JSDoc {@link} references a namespace merged with a self\-targeting export alias**

*TypeScript crashes with a stack overflow when a JSDoc {@link} references a namespace merged with a self-targeting export alias.*

 * created by **trevorade**

### [PR microsoft/TypeScript#65934](https://github.com/microsoft/TypeScript/pull/65934) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**More attempts at dissuading undirected agentic PRs**

*Requests further contribution-guidance updates to discourage agents from generating issue lists and submitting undirected pull requests.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65935](https://github.com/microsoft/TypeScript/pull/65935) (Open, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**\[api\] Fix two error recovery bugs**

*Fixes API error recovery by propagating callback failures safely and rejecting pending asynchronous requests when the server crashes.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * [today](https://github.com/microsoft/TypeScript/pull/65935#issuecomment-7631975210) **andrewbranch** said "@typescript-bot perf test"
 * [today](https://github.com/microsoft/TypeScript/pull/65935#issuecomment-7631977600) **typescript-automation[bot]** reported that the `perf test` job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65935#issuecomment-7633269022) **typescript-automation[bot]** provided the requested performance benchmark results comparing the baseline and PR

### [PR microsoft/TypeScript#65936](https://github.com/microsoft/TypeScript/pull/65936) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**🤖 Pick PR \#65925 \(Use VS Code with ELECTRON\_RUN\_AS\_NO\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65925, which enables VS Code usage with ELECTRON_RUN_AS_NODE, into the release-7.1 branch.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65937](https://github.com/microsoft/TypeScript/pull/65937) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**🤖 Pick PR \#65930 \(\[api\] Add checker\.getSymbolFlags, s\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65930, which adds api.checker.getSymbolFlags, into the release-7.1 branch after reviewing its changes.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65938](https://github.com/microsoft/TypeScript/issues/65938) (Open)

**\`tsc \-\-incremental\` silently returns exit 0 after editing ambient \`\.d\.ts\` type, interface, or namespace declarations \(7\.0\.2\)**

*TypeScript 7.0.2 incremental builds fail to detect ambient `.d.ts` declaration changes, silently returning exit 0 with stale diagnostics.*

 * created by **vuln-1**

### [Issue microsoft/TypeScript#65939](https://github.com/microsoft/TypeScript/issues/65939) (Open)

**\`tsc \-\-incremental\` silently returns exit 0 after editing \`declare global\` inside a \`\.ts\` module file \(7\.0\.2\)**

*Incremental TypeScript builds fail to invalidate consumers after edits to undeclared-imported `declare global` definitions, silently returning exit code 0 despite stale type errors.*

 * created by **vuln-1**

### [Issue microsoft/TypeScript#65940](https://github.com/microsoft/TypeScript/issues/65940) (Open)

**\`tsc \-\-incremental\` drops \`TS2451\` diagnostic in existing \`\.ts\` file when a conflicting ambient \`\.d\.ts\` file is added \(7\.0\.2\)**

*TypeScript incremental builds omit the existing file’s TS2451 redeclaration diagnostic when a conflicting ambient declaration is newly added.*

 * created by **vuln-1**

### [Issue microsoft/TypeScript#65941](https://github.com/microsoft/TypeScript/issues/65941) (Open)

**Pre\-existing iterator/generator issues: union generator next type, cached TS2489/TS2490 suppression, and unannotated yield\* with never next type**

*Reports pre-existing TypeScript generator and iterator bugs involving union next types, cached diagnostic suppression, and unannotated yield* with never.*

 * created by **RyanCavanaugh**

### [PR microsoft/TypeScript#65942](https://github.com/microsoft/TypeScript/pull/65942) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Restore node, text, and identifier counts on parser rewind**

*Restore node, text, and identifier counts during parser rewind to prevent speculative parsing from causing inaccurate counts and checker affinity changes.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65942#issuecomment-7635656902) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65942#issuecomment-7635659027) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65942#issuecomment-7636922540) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR compiler comparison metrics

### [PR microsoft/TypeScript#65943](https://github.com/microsoft/TypeScript/pull/65943) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65911 \(Harden getExePath\.js against other \.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65911, which hardens getExePath.js, into the release-7.1 branch after reviewing its changes.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65944](https://github.com/microsoft/TypeScript/issues/65944) (Open)

**\[ServerErrors\]\[JavaScript\] main**

*Main reports JavaScript server errors detected while analyzing 300 popular TypeScript repositories, with 16 showing notable changes.*

 * created by **typescript-automation[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636279233) **typescript-automation[bot]** reported a panic in the custom/textDocument/sourceDefinition handler when processing a KindBinaryExpression and identified the affected Vimium repository with error and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636280630) **typescript-automation[bot]** reported a panic in textDocument/documentHighlight caused by an unexpected KindIdentifier in KindCallExpression trivia
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636282003) **typescript-automation[bot]** reported a panic in the TypeScript language service while handling a cross-project textDocument/implementation request
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636283312) **typescript-automation[bot]** reported a panic while handling textDocument/diagnostic requests, identified prettier/prettier as affected, and provided artifact and replay references showing the old server completed successfully
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636284663) **typescript-automation[bot]** reported a panic during cross-project handling involving an unexpected KindIdentifier in a binary expression’s trivia, with a language service stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636286070) **typescript-automation[bot]** reported a panic during cross-project handling when processing references for a call expression
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636287453) **typescript-automation[bot]** reported a panic in `textDocument/completion` caused by an unexpected AST trivia state, affecting `react/create-react-app`
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636288757) **typescript-automation[bot]** reported a panic during textDocument/completion in Unitech/pm2, including a stack trace showing an unexpected AST trivia kind
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636290163) **typescript-automation[bot]** reported a panic during textDocument/completion caused by an unexpected AST trivia structure, with a stack trace and affected repository
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636291526) **typescript-automation[bot]** reported a textDocument/completion panic involving unexpected trivia in the TypeScript language service, affecting the gildas-lormeau/SingleFile repository
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636292882) **typescript-automation[bot]** reported a flaky panic in textDocument/diagnostic handling for ajaxorg/ace, including a stack trace, artifact links, and replay commands
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636294307) **typescript-automation[bot]** reported a panic while handling textDocument/hover for the bigskysoftware/htmx repository and provided stack-trace, artifact, and replay details
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636295731) **typescript-automation[bot]** reported a panic during cross-project handling involving an unexpected KindArrayLiteralExpression trivia token and included a language-service stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636297105) **typescript-automation[bot]** reported a flaky panic while handling a `textDocument/diagnostic` request in Chart.js and provided stack-trace, artifact, and replay information
 * [today](https://github.com/microsoft/TypeScript/issues/65944#issuecomment-7636298423) **typescript-automation[bot]** reported a panic in TypeScript's textDocument/implementation handling during cross-project processing

### [Issue microsoft/TypeScript#65945](https://github.com/microsoft/TypeScript/issues/65945) (Open, **ahejlsberg**)

**Literal widened to \`string\` in generic inference when the contextual type comes from an inferred return type**

*TypeScript 7.1 regresses by widening string literals during generic inference when contextual types derive from inferred return types.*

 * created by **olance-mercateam**

### [PR microsoft/TypeScript#65946](https://github.com/microsoft/TypeScript/pull/65946) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65906 \(Disallow runExternalCode in respons\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65906, which disallows runExternalCode in responses, into the release-7.1 branch after reviewing its changes.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65947](https://github.com/microsoft/TypeScript/pull/65947) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Avoid throwing away nodes in parse**

*Optimize parsing by avoiding temporary AST node creation and verify node counts accurately reflect the final syntax tree.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [Issue microsoft/TypeScript#65948](https://github.com/microsoft/TypeScript/issues/65948) (Open)

**\[ServerErrors\]\[TypeScript\] main**

*TypeScript’s main branch produced server errors while analyzing 300 popular repositories, with many timeouts and failures reported.*

 * created by **typescript-automation[bot]**
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639712043) **typescript-automation[bot]** reported a panic in custom/textDocument/sourceDefinition involving an unexpected KindCallExpression trivia node and provided affected-repository details with artifact and replay references
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639713198) **typescript-automation[bot]** reported a panic in `textDocument/documentHighlight` caused by an unexpected `KindIdentifier` in `KindImportDeclaration` trivia
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639714250) **typescript-automation[bot]** reported a slice-bounds panic in cross-project textDocument/references handling and included the Go stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639715461) **typescript-automation[bot]** reported a panic during textDocument/definition caused by an unexpected KindBinaryExpression trivia state and provided affected-repository artifact and replay references
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639716480) **typescript-automation[bot]** reported a panic in the TypeScript language service while handling a cross-project `textDocument/implementation` request
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639717605) **typescript-automation[bot]** reported a panic during cross-project handling involving an unexpected KindElementAccessExpression trivia kind in the TypeScript language service
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639718854) **typescript-automation[bot]** reported a panic during textDocument/completion in vitejs/vite, including the stack trace and affected repository details
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639720013) **typescript-automation[bot]** reported a panic during `textDocument/completion` caused by an unexpected AST trivia kind and identified `gitroomhq/postiz-app` as an affected repository
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639721208) **typescript-automation[bot]** reported a panic during textDocument/completion caused by an unexpected KindIdentifier in KindCallExpression trivia, affecting sequelize/sequelize
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639722346) **typescript-automation[bot]** reported a panic while handling `textDocument/hover` in the Puppeteer repository, including the stack trace and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639723628) **typescript-automation[bot]** reported a textDocument/hover panic involving an unexpected KindCallExpression trivia state in reduxjs/redux, along with stack traces and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639724614) **typescript-automation[bot]** reported a panic in `textDocument/typeDefinition` caused by an unexpected AST trivia kind and provided affected-repository replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639725658) **typescript-automation[bot]** reported a panic in the TypeScript language server while handling a textDocument/typeDefinition request and provided affected repository details with error and replay artifacts
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639726783) **typescript-automation[bot]** reported a panic during textDocument/rangeFormatting caused by the assertion failure “Token end is child end”
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639727950) **typescript-automation[bot]** reported an unhandled panic in textDocument/codeAction while organizing imports, affecting babel/babel and including a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639729027) **typescript-automation[bot]** reported a nil pointer dereference panic in the TypeScript checker with a stack trace
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639730062) **typescript-automation[bot]** reported a premature server connection closure with an undefined error for openclaw/openclaw and provided artifact references, recent requests, and reproduction steps
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639731180) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely with an undefined error while processing Rocket.Chat, and provided artifact links, replay commands, and recent LSP requests for investigation
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639732199) **typescript-automation[bot]** reported that the TypeScript server connection closed prematurely while processing react-navigation/react-navigation, including artifact links, recent requests, and reproduction steps
 * [today](https://github.com/microsoft/TypeScript/issues/65948#issuecomment-7639733196) **typescript-automation[bot]** reported a panic in `textDocument/formatting` caused by the failed assertion "Token end is child end"

### [Issue microsoft/TypeScript#65949](https://github.com/microsoft/TypeScript/issues/65949) (Open)

**\`tsc \-\-lsp\`: a deleted file that is restored stays missing if the client reported its deletion twice**

*`tsc --lsp` fails to recognize a restored file after receiving duplicate deletion notifications, leaving stale diagnostics and types.*

 * created by **YGTao**

