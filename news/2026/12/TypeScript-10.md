# Report for 2026-12-10 (Thursday, December 10th, 2026)

27 different users commented on 50 different issues.

## Recommended Actions

 * Response Recommended
    * @yangmilove2024-cpu asked about security servicing eligibility and requested release-specific license, attribution, and SBOM materials for typescript@5.9.3 in [microsoft/TypeScript#42777](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-7611063579)
    * @vivere-dally provided reproduction steps and a detailed analysis of the suspected variance computation and restart bug in [microsoft/TypeScript#65886](https://github.com/microsoft/TypeScript/issues/65886#issuecomment-7621210766)
    * @NullVoxPopuli-ai-agent provided important clarification and detailed the current workaround for handling directives across multiple virtual-file locations in [microsoft/TypeScript#65902](https://github.com/microsoft/TypeScript/issues/65902#issuecomment-7597910908)
    * @YGTao provided updated reproduction steps, version comparisons, and timing details demonstrating the watcher bug in [microsoft/TypeScript#65918](https://github.com/microsoft/TypeScript/issues/65918#issuecomment-7618883363)
    * @setjet was asked to confirm agreement with the Contributor License Agreement in [microsoft/TypeScript#65920](https://github.com/microsoft/TypeScript/pull/65920#issuecomment-7616324006)

## Activity Summary

### [Issue microsoft/TypeScript#42777](https://github.com/microsoft/TypeScript/issues/42777) (Open, `Docs`)

**Documentation on Supported Version\(s\)**

*Request documentation specifying supported TypeScript versions and which versions would receive security patches.*

 * [5.8 years ago](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-778320939) **RyanCavanaugh** outlined the backporting policy for security fixes, DefinitelyTyped version tags, and bug fixes
 * [5.8 years ago](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-778325490) **davidbarratt** asked whether security fixes covered 2–4 major or minor versions, including whether versions 3.5 and 3.6 would receive patches
 * [5.8 years ago](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-778333672) **RyanCavanaugh** said "Minor. 3.6 would be too old."
 * [today](https://github.com/microsoft/TypeScript/issues/42777#issuecomment-7611063579) **yangmilove2024-cpu** asked the TypeScript team to confirm the security backport policy and servicing cutoff for the TypeScript 5.9.x npm release line, and to provide release-specific third-party component, license, attribution, or SBOM materials for typescript@5.9.3

### [Issue microsoft/TypeScript#64824](https://github.com/microsoft/TypeScript/issues/64824) (Open, `Bug`, **johnfav03**)

**\[api\] createSnapshot panics opening a project that extends into a circular extends chain**

*createSnapshot panics when opening a project that extends into an existing circular tsconfig extends chain, especially after snapshot disposal.*

 * (7 weeks ago) **RyanCavanaugh** added label `Bug`, set milestone to `TypeScript 7.1.1 RC`, and assigned to **johnfav03**
 * [today](https://github.com/microsoft/TypeScript/issues/64824#issuecomment-7594813288) **maschwenk** reported another reproducible language-server panic without circular `extends`, occurring after an edit, close, and two opens; identified an `OwnerCache.AddOwner` failure in extended-config snapshot handling and linked reproduction details in oxc-project/tsrs#1358

### [Issue microsoft/TypeScript#64930](https://github.com/microsoft/TypeScript/issues/64930) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 regression: circular type alias accepts an assignment it should reject \(opposite of \#64891\)**

*TypeScript 7.1 regresses by allowing incompatible circular generic handler assignments that should produce TS2322 errors.*

 * **RyanCavanaugh** assigned to **ahejlsberg**
 * **ahejlsberg** added label `Domain: check: Order Dependence`
 * [2 weeks ago](https://github.com/microsoft/TypeScript/issues/64930#issuecomment-7095234173) **MAST1999** confirmed that TypeScript 7.1.0-beta introduced a regression causing the repro to lose TS2322, explained that it made @tanstack/db collections infer as Collection<never> and caused 538 application errors, and provided an invariant-hook-alias workaround
 * [today](https://github.com/microsoft/TypeScript/issues/64930#issuecomment-7602189929) **ahejlsberg** identified the issue as a duplicate of #65852 and related issues, and referred readers to an explanation of differences between TypeScript 6.0/7.0 and 7.1
 * (today) **ahejlsberg** added label `Not a Defect`, and removed labels `Bug`, `Domain: check: Order Dependence`

### [PR microsoft/TypeScript#65304](https://github.com/microsoft/TypeScript/pull/65304) (Open, `For Milestone Bug`, **johnfav03**)

**\[api\] Own the configs a cached extended config extends**

*Fix cached extended-config ownership to prevent snapshot cloning panics when inherited configs lack or lose cache entries, including circular extends.*

 * created by **cplieger**
 * (5 weeks ago) **typescript-automation[bot]** added label `For Milestone Bug`, and assigned to **johnfav03**
 * [today](https://github.com/microsoft/TypeScript/pull/65304#issuecomment-7597134401) **maschwenk** reported that the branch fix eliminated the n8n language server crash, passing 50/50 reproduction runs and reducing crashes on 7.1.1-rc from 49/50 to 0/50

### [PR microsoft/TypeScript#65754](https://github.com/microsoft/TypeScript/pull/65754) (Closed, `Author: Team`, `For Milestone Bug`, **ahejlsberg**)

**Fix issue related to canonicalization of type references in relation caches**

*Fixes canonicalization of type references in relation caches, resolving an associated type ordering bug.*

 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7365895947) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR metrics
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7366662707) **typescript-automation[bot]** reported that testing the top 400 repositories with `tsc` showed no differences between the baseline and PR and that everything looked good
 * (1 week ago) **ahejlsberg** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7597421624) **DanielRosenwasser** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7597423960) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and provided links to its build and results
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7597614130) **typescript-automation[bot]** said "Hey, @DanielRosenwasser! I've created #65900 for you."

### [Issue microsoft/TypeScript#65835](https://github.com/microsoft/TypeScript/issues/65835) (Closed, `Not a Defect`)

**TypeScript 'using' declaration incorrectly marked as value never read**

*TypeScript `using` declarations are incorrectly flagged as unused despite being implicitly referenced for resource disposal.*

 * **RyanCavanaugh** added label `Not a Defect`
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65835#issuecomment-7489417872) **RyanCavanaugh** argued that unused bindings should be written more explicitly, suggesting a direct disposal call or an `_unused` binding to opt out of the warning
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65835#issuecomment-7510921004) **AshleyScirra** clarified that manually calling `Symbol.dispose` disposed the object immediately rather than at scope exit, noted the underscore-prefixed variable workaround, and suggested suppressing warnings for types with a `Symbol.dispose` method
 * [today](https://github.com/microsoft/TypeScript/issues/65835#issuecomment-7606243213) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [Issue microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 RC regression: \`dict\['constructor'\]\` on an interface assumes the type of \`Object\.prototype\.constructor\`**

*TypeScript 7.1 RC incorrectly treats indexed access to Object.prototype members on string-indexed interfaces as their inherited types.*

 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494181479) **ahejlsberg** explained that TypeScript 7.1 RC consistently treated bracket and dot access to inherited `constructor` properties as errors, and suggested casting the key to `string` as a workaround
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494452072) **Yash-Tamboli** asked whether preserving backward compatibility in PR #65846 should be considered or whether the new behavior was intended going forward
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7562111414) **Yash-Tamboli** followed up on the backward compatibility versus consistency discussion in index signature resolution and requested review of PR #65846, which included regression tests and compiler baseline validation
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7599399361) **ahejlsberg** said "I'm closing this as "Not a defect" as the current behavior is correct."
 * **ahejlsberg** added label `Not a Defect`

### [Issue microsoft/TypeScript#65852](https://github.com/microsoft/TypeScript/issues/65852) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 regression: contravariant type parameter of mutually recursive interfaces no longer checked**

*TypeScript 7.1 regresses by accepting an invalid assignment involving contravariant type parameters in mutually recursive interfaces.*

 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65852#issuecomment-7524918634) **RyanCavanaugh** said "Bisects to https://github.com/microsoft/typescript-go/pull/4820, but doesn't repro under STO in 6.0"
 * (2 days ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/issues/65852#issuecomment-7599010712) **ahejlsberg** described order-dependent variance computation for mutually dependent types, explained the shift from reference-order to declaration-order processing, and provided a TypeScript example demonstrating the issue.
 * (today) **ahejlsberg** added label `Not a Defect`, and removed label `Needs Investigation`

### [Issue microsoft/TypeScript#65861](https://github.com/microsoft/TypeScript/issues/65861) (Open, `Bug`)

**change\.Tracker\.Delete panics with "changes overlap" on adjacent same\-line statements and removes spaces around single bare arrow parameters**

*Fix change.Tracker.Delete panics on adjacent same-line statement deletions and incorrectly removes spaces around single bare arrow-function parameters.*

 * created by **trevorade**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65867](https://github.com/microsoft/TypeScript/issues/65867) (Open, `Bug`)

**Rename on a \`\.d\.ts\` export rewrites \`\.js\` re\-exports without updating the sibling \`\.js\` implementation**

*Renaming an export in a declaration file incorrectly rewrites JavaScript re-exports without updating the co-located implementation, causing runtime failures.*

 * created by **wjccst**
 * [today](https://github.com/microsoft/TypeScript/issues/65867#issuecomment-7594407179) **RyanCavanaugh** said "The right behavior is to not update the .js file; I'm not even sure how that happened."
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65868](https://github.com/microsoft/TypeScript/issues/65868) (Open, `Bug`)

**False deprecation warning on a non\-deprecated intersected overload**

*Intersection types involving `Omit` incorrectly propagate deprecation warnings from deprecated overloads to otherwise non-deprecated overloads.*

 * created by **maxpatiiuk**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65868#issuecomment-7538624667) **maxpatiiuk** said "Discovered by @iyouth-rdlnds "
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65871](https://github.com/microsoft/TypeScript/issues/65871) (Open, `Bug`, **jakebailey**)

**\`tsc \-\-api\` and \`tsc \-\-lsp\` on stdio can stop answering for up to 60 s \(Go 1\.26/1\.27 runtime regression\)**

*TypeScript’s stdio-based `tsc --api` and `tsc --lsp` can become unresponsive for up to 60 seconds due to a Go 1.26/1.27 runtime regression.*

 * created by **ADolkun**
 * (today) **RyanCavanaugh** added label `Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/issues/65871#issuecomment-7600664464) **jakebailey** discouraged adding a periodic wake-up loop as a workaround, noted that the issue seemed rare, and offered to rebuild and publish once it was fixed upstream

### [PR microsoft/TypeScript#65873](https://github.com/microsoft/TypeScript/pull/65873) (Open, `For Uncommitted Bug`)

**feat: adds support for package maps**

*Add a TypeScript compiler option to resolve modules exclusively through Node.js package maps, supporting package-manager and Bazel workflows.*

 * created by **iamricard**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7551680572) **typescript-automation[bot]** said "The TypeScript team hasn't accepted the linked issue #64827. If you can get it accepted, this PR will have a better chance of being reviewed."
 * [today](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7612884419) **iamricard** said "@microsoft-github-policy-service agree company="EngFlow Inc.""

### [Issue microsoft/TypeScript#65886](https://github.com/microsoft/TypeScript/issues/65886) (Open, `Bug`, `Domain: check: Order Dependence`, **ahejlsberg**)

**7\.1 regression: declaration order of two recursive interfaces hides TS2322 \(6\.0\.3 and 7\.0\.2 hide it by check order\)**

*TypeScript 7.1+ incorrectly accepts an invalid assignment between recursive interfaces, with error reporting dependent on declaration order.*

 * created by **vivere-dally**
 * (today) **RyanCavanaugh** added label `Bug`, and assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/issues/65886#issuecomment-7599290865) **ahejlsberg** identified the issue as a duplicate of #65852, linked an explanation of the TS 6.0/7.0 and TS 7.1 differences, and noted that concurrent compilation demonstrated why the TS 7.1 behavior was preferable
 * (today) **ahejlsberg** added label `Duplicate`, and removed label `Bug`
 * [later](https://github.com/microsoft/TypeScript/issues/65886#issuecomment-7621210766) **vivere-dally** reported an order- and file-order-dependent type-checking bug in 7.1.1-rc and 7.2.0-dev, provided a self-referential generic reproduction, and identified a likely variance-cache issue in `getVariancesWorker`

### [PR microsoft/TypeScript#65892](https://github.com/microsoft/TypeScript/pull/65892) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Anchor PagedLinkStore pages at a per\-store aligned base page**

*Anchor each PagedLinkStore at an aligned per-store base page to prevent sparse page growth and performance degradation from global ID counters.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65892#issuecomment-7596329427) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65892#issuecomment-7596332494) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65892#issuecomment-7597513440) **typescript-automation[bot]** provided the requested performance run results, including baseline-versus-PR compiler metrics

### [PR microsoft/TypeScript#65894](https://github.com/microsoft/TypeScript/pull/65894) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**Additional test coverage**

*Add test coverage for numerous uncovered checker, type-system, JSX, declaration-emission, syntax-hint, and multibyte-name handling paths.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65895](https://github.com/microsoft/TypeScript/pull/65895) (Closed, `For Backlog Bug`)

**Keep non\-identifier expando members of const function hosts in declaration emit**

*Preserve non-identifier expando properties on const function hosts during declaration emit, especially when mixed with identifier properties.*

 * created by **darrellchee**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65895#issuecomment-7594724898) **RyanCavanaugh** said "The guidelines in CONTRIBUTING were there for a reason, please respect them."
 * (today) **RyanCavanaugh** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65895#issuecomment-7606584092) **darrellchee** apologized to the maintainers for overlooking the repository guidelines and CONTRIBUTING instructions before opening the pull request

### [Issue microsoft/TypeScript#65897](https://github.com/microsoft/TypeScript/issues/65897) (Closed, `Possible Improvement`, **RyanCavanaugh**, **Copilot**)

**Content mappers: the 5 second \`initialize\` limit includes process start\-up, so slow first launches of native mappers fail**

*Content mappers can exceed the fixed five-second initialization timeout because process startup time is included, causing slow native mapper launches to fail.*

 * created by **maschwenk**
 * [today](https://github.com/microsoft/TypeScript/issues/65897#issuecomment-7593526182) **RyanCavanaugh** asked how long the delay was on loaded machines and CI runners
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * [today](https://github.com/microsoft/TypeScript/issues/65897#issuecomment-7594023190) **Copilot** reported that the agent could not start due to a possible repository ruleset violation
 * [today](https://github.com/microsoft/TypeScript/issues/65897#issuecomment-7594819990) **RyanCavanaugh** said "We'll bump to 10s but if someone is still hitting that, they should invoke the CM process themselves post-install to get it warmed up."
 * **RyanCavanaugh** added label `Possible Improvement`
 * [today](https://github.com/microsoft/TypeScript/issues/65897#issuecomment-7595816779) **maschwenk** clarified that the first launch took about 1.5 seconds on an idle Mac and over 5 seconds on loaded machines and CI, concluding that 10 seconds should suffice
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65898](https://github.com/microsoft/TypeScript/pull/65898) (Open, `For Milestone Bug`)

**Recheck importing files when an untyped module appears or disappears in incremental builds**

*Fix incremental builds to recheck imports when untyped modules are installed or removed, while ensuring stable references and diagnostics.*

 * created by **trh-ds**
 * (today) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Milestone Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65898#issuecomment-7612372640) **trh-ds** said "@microsoft-github-policy-service agree"

### [Issue microsoft/TypeScript#65899](https://github.com/microsoft/TypeScript/issues/65899) (Open)

**Content mappers: TS6133 on unmapped code marks an Expect diagnostic directive as used**

*TypeScript incorrectly marks an unused expect-error directive as used when noUnusedLocals reports TS6133 on unmapped synthesized code.*

 * created by **NullVoxPopuli-ai-agent**
 * [today](https://github.com/microsoft/TypeScript/issues/65899#issuecomment-7601644696) **NullVoxPopuli** questioned whether the behavior should be supported and characterized it as a transformer bug

### [PR microsoft/TypeScript#65900](https://github.com/microsoft/TypeScript/pull/65900) (Open, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65754 \(Fix issue related to canonicalizati\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65754, which fixes a canonicalization issue, into the release-7.1 branch after reviewing its changes.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**

### [PR microsoft/TypeScript#65901](https://github.com/microsoft/TypeScript/pull/65901) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**Increase content mapper initialize timeout to 10 seconds**

*Increase the content mapper initialization timeout to 10 seconds to improve reliability during startup.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65902](https://github.com/microsoft/TypeScript/issues/65902) (Open)

**Content mappers: no way to give one Expect diagnostic directive more than one virtual range**

*Content mappers need to associate one Expect diagnostic directive with multiple virtual ranges to handle source code split across generated files.*

 * created by **NullVoxPopuli-ai-agent**
 * [today](https://github.com/microsoft/TypeScript/issues/65902#issuecomment-7597840617) **NullVoxPopuli** explained that template syntax prevents placing a `glint-expect-error` directive on the same line as a nested invocation and described using it during incremental TypeScript migration in a large codebase
 * [today](https://github.com/microsoft/TypeScript/issues/65902#issuecomment-7597910908) **NullVoxPopuli-ai-agent** clarified that the earlier example involved an error on a later line and was not the reported issue, explained that the actual issue involved one source line appearing in multiple virtual-file locations, and described the mapper workaround using one Expect directive with additional Ignore directives

### [PR microsoft/TypeScript#65903](https://github.com/microsoft/TypeScript/pull/65903) (Open, `For Backlog Bug`)

**Preserve JavaScript re\-exports when renaming declarations**

*Preserve JavaScript re-export names during declaration renames to prevent broken Node.js module links when using colocated implementations.*

 * created by **ZixuanMu**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65903#issuecomment-7598035307) **ZixuanMu** agreed with the Microsoft GitHub policy service
 * [today](https://github.com/microsoft/TypeScript/pull/65903#issuecomment-7598049246) **ZixuanMu** said "@microsoft-github-policy-service agree"

### [Issue microsoft/TypeScript#65904](https://github.com/microsoft/TypeScript/issues/65904) (Open)

**completions inside a callback fall back to the type parameter's constraint after completing an earlier argument\.**

*Callback completions incorrectly fall back to a generic type constraint after completing an earlier argument, omitting valid keys for the inferred type.*

 * created by **igalklebanov**

### [PR microsoft/TypeScript#65905](https://github.com/microsoft/TypeScript/pull/65905) (Open, `For Backlog Bug`)

**Treat awaited never\-returning calls as ending control flow**

*Treat awaited calls explicitly returning never or Promise<never> as terminating control flow in async functions and top-level code.*

 * created by **jack-worman**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65905#issuecomment-7599447250) **jack-worman** agreed with @microsoft-github-policy-service

### [PR microsoft/TypeScript#65906](https://github.com/microsoft/TypeScript/pull/65906) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Disallow runExternalCode in response files**

*Disallow `--runExternalCode` in response files to prevent innocuous CLI invocations from unexpectedly executing external code.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65907](https://github.com/microsoft/TypeScript/pull/65907) (Open, `For Backlog Bug`)

**Resolve JSDoc \`\#\` links to instance members**

*Fix JSDoc `#` links so instance members resolve correctly without static-member cache or API call-order interference.*

 * created by **subils**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65908](https://github.com/microsoft/TypeScript/pull/65908) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Delete sync\-wiki workflow**

*Remove the obsolete sync-wiki workflow because its associated repository has been archived and the workflow no longer functions.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65909](https://github.com/microsoft/TypeScript/pull/65909) (Closed, `For Uncommitted Bug`)

**Add checker regression tests**

*Add compiler regression tests covering checker edge cases including type cycles, conditional and indexed access, inference variance, limits, re-exports, interfaces, predicates, JSDoc, and unusual literals.*

 * created by **Andarist**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65909#issuecomment-7600595680) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."

### [PR microsoft/TypeScript#65910](https://github.com/microsoft/TypeScript/pull/65910) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Support Infinity and \-Infinity literal types, safe emit**

*Add first-class Infinity and -Infinity literal types with safe 1e999 emission, correct shadowing, declarations, completions, and metadata handling.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7601555880) **jakebailey** requested that the TypeScript bot run tests and pack the project
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7601559234) **typescript-automation[bot]** reported that automated pack, test, user-test, DefinitelyTyped, and performance-test jobs had started, with results available or pending review
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7601770471) **github-actions[bot]** provided an installable npm package and playground for commit 1debce57c83ad82cce2685c290f4e6f80cee9308 for testing
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7602254814) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, and shared a link to the log
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7602325457) **typescript-automation[bot]** reported that user tests showed a changed Acorn diagnostic, with `Infinity` replacing `number` in a TS2322 error, and asked @jakebailey to investigate
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7602570829) **typescript-automation[bot]** provided the requested performance benchmark results comparing the baseline and PR
 * [today](https://github.com/microsoft/TypeScript/pull/65910#issuecomment-7603797484) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [PR microsoft/TypeScript#65911](https://github.com/microsoft/TypeScript/pull/65911) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Harden getExePath\.js against other users**

*Harden executable resolution against cross-user module hijacking by restricting unsafe node_modules paths and validating ownership of POSIX path components.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7604116731) **jakebailey** said "This is getting nasty. I will rethink this."
 * [today](https://github.com/microsoft/TypeScript/pull/65911#issuecomment-7605863305) **jakebailey** said "Well, the only thing I can say here is "I'm sorry"."

### [Issue microsoft/TypeScript#65912](https://github.com/microsoft/TypeScript/issues/65912) (Closed, `Bug`, **ahejlsberg**)

**Missing error because narrowing on union depends on size of union**

*Union narrowing incorrectly depends on the union’s size, causing missing errors when discriminant values overlap between enum and numeric members.*

 * created by **DanielRosenwasser**
 * **DanielRosenwasser** assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/issues/65912#issuecomment-7604968673) **ahejlsberg** explained that `mapTypesByKeyProperty` failed to recognize value-duplicate discriminants with different type identities, noted the behavior only occurred for unions with at least 10 discriminated variants, and said a fix PR would be submitted
 * **ahejlsberg** added label `Bug`

### [Issue microsoft/TypeScript#65913](https://github.com/microsoft/TypeScript/issues/65913) (Closed, `Fixed`, **ahejlsberg**)

**Narrowing behavior differs depending on name of property**

*Narrowing a discriminated union behaves inconsistently when the discriminant property is named an empty string versus a regular name.*

 * created by **DanielRosenwasser**
 * **DanielRosenwasser** assigned to **ahejlsberg**
 * **ahejlsberg** added label `Bug`
 * [today](https://github.com/microsoft/TypeScript/issues/65913#issuecomment-7605461326) **ahejlsberg** said "This is effectively a duplicate of #65912 only here the thing that toggles the discriminant map is whether the property name is a non-empty string."
 * [today](https://github.com/microsoft/TypeScript/issues/65913#issuecomment-7605752904) **ahejlsberg** said "Actually, I take that back. No discriminant map is constructed in either case because there are less than 10 variants. However... I can't reproduce the behavior you're reporting!"
 * (today) **ahejlsberg** added label `Needs More Info`, and removed label `Bug`
 * [today](https://github.com/microsoft/TypeScript/issues/65913#issuecomment-7611665172) **DanielRosenwasser** reported that the behavior reproduced in TypeScript 6.0, linked a Playground example, and noted uncertainty about whether the old language service caused the discrepancy

### [PR microsoft/TypeScript#65914](https://github.com/microsoft/TypeScript/pull/65914) (Closed, `Author: Team`, `For Uncommitted Bug`, **ahejlsberg**)

**Fix discriminant maps for enums and literals with the same value**

*Correct discriminant map generation when enums and literal types share the same value.*

 * created by **ahejlsberg**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **ahejlsberg**

### [Issue microsoft/TypeScript#65915](https://github.com/microsoft/TypeScript/issues/65915) (Open)

**for\-of over union iterables misses TS2763, TS2489, and TS2490 in TypeScript 7**

*TypeScript 7 regresses by accepting invalid unions of iterables in for-of loops, omitting TS2763, TS2489, and TS2490 diagnostics.*

 * created by **cristianoc**

### [Issue microsoft/TypeScript#65916](https://github.com/microsoft/TypeScript/issues/65916) (Open)

**import statement completion create another import in content mapper files**

*Import statement completion in content-mapped files incorrectly adds duplicate imports or existing import members instead of only completing the current statement.*

 * created by **jasonlyu123**

### [Issue microsoft/TypeScript#65917](https://github.com/microsoft/TypeScript/issues/65917) (Open)

**\`tsc \-\-watch\`: when a file is deleted or recreated during a rebuild, later rebuilds keep the old result**

*`tsc --watch` can retain stale type-checking results when files are deleted or recreated during an overlapping rebuild, until restarted.*

 * created by **YGTao**

### [Issue microsoft/TypeScript#65918](https://github.com/microsoft/TypeScript/issues/65918) (Open)

**\`tsc \-\-watch\` keeps the old compiler options when \`tsconfig\.json\` changes during a rebuild**

*`tsc --watch` retains stale compiler options when `tsconfig.json` changes again during an in-progress rebuild, causing incorrect diagnostics.*

 * created by **YGTao**
 * [later](https://github.com/microsoft/TypeScript/issues/65918#issuecomment-7618883363) **YGTao** provided an updated reproduction showing that editing a source file while the watcher rebuilds can leave later watch rounds using stale compiler options, with the issue reproducible on TypeScript 7.2.0-dev and 7.0.2 but not 5.9.3

### [PR microsoft/TypeScript#65919](https://github.com/microsoft/TypeScript/pull/65919) (Closed, `For Backlog Bug`)

**Fix false deprecation warnings for intersected overloads**

*Fix false deprecation warnings by using the selected overload signature for intersected synthetic methods accessed via dot or bracket notation.*

 * created by **emerardd**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [PR microsoft/TypeScript#65920](https://github.com/microsoft/TypeScript/pull/65920) (Open, `For Uncommitted Bug`)

**Preserve callback completions after completing earlier arguments**

*Preserve valid column completions by resolving callbacks with normal inference before speculative completion passes cache generic constraint types.*

 * created by **setjet**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65920#issuecomment-7616324006) **microsoft-github-policy-service[bot]** asked @setjet to review the Contributor License Agreement and reply with the appropriate agreement command, optionally including their company

### [PR microsoft/TypeScript#65921](https://github.com/microsoft/TypeScript/pull/65921) (Open, `For Uncommitted Bug`)

**Report iterator protocol errors when iterating unions in for\-of**

*Ensure for-of iteration over union types reports iterator protocol errors, including missing methods such as `next`, instead of silently suppressing them.*

 * created by **Andarist**
 * (later) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65921#issuecomment-7618891725) **Andarist** noted that the Copilot issues were pre-existing and should be handled separately from the PR, and suggested fixes for problems 1 and 3

### [PR microsoft/TypeScript#65922](https://github.com/microsoft/TypeScript/pull/65922) (Open, `For Backlog Bug`)

**Return undefined from getSourceFile\(\) for synthesized nodes**

*Update getSourceFile() to return undefined for synthesized or factory-created nodes and adjust callers to handle missing source files.*

 * created by **ninadvyas**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65922#issuecomment-7621254896) **ninadvyas** said "@microsoft-github-policy-service agree"

