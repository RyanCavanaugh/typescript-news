# Report for 2026-12-09 (Wednesday, December 9th, 2026)

20 different users commented on 57 different issues.

## Recommended Actions

 * Response Recommended
    * @Yash-Tamboli requested maintainer review and guidance on the preferred implementation direction for PR #65846 in [microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7562111414)
    * @Yash-Tamboli asked maintainers to approve the pending CI workflows and review the proposed fix in [microsoft/TypeScript#65846](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7562089271)
    * @YGTao provided the requested context about the issue’s fuzzing origin and explained its potential impact on cached CI builds in [microsoft/TypeScript#65855](https://github.com/microsoft/TypeScript/issues/65855#issuecomment-7560466550)
    * @sedlakr provided corrected reproduction steps and additional technical observations for the reported declaration emit bug in [microsoft/TypeScript#65874](https://github.com/microsoft/TypeScript/issues/65874#issuecomment-7582514816)
    * @himanchalkaushale asked to be assigned the issue in [microsoft/TypeScript#65888](https://github.com/microsoft/TypeScript/issues/65888#issuecomment-7588524258)

## Activity Summary

### [Issue microsoft/TypeScript#64119](https://github.com/microsoft/TypeScript/issues/64119) (Open, `Needs Investigation`, `Domain: Content Mappers`, **andrewbranch**)

**Auto\-imports don’t work in content\-mappers without existing import**

*Content mappers fail to generate automatic imports when no existing import statement is present, though they work when one already exists.*

 * (14 weeks ago) **andrewbranch** added label `Domain: Content Mappers`, and set milestone to `TypeScript 7.1.1 RC`
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/64119#issuecomment-7270661146) **jasonlyu123** reported a Svelte import-edit issue at the boundary of adjacent virtual spans, explained how disconnected mappings and differing indentation caused edits to be dropped, and provided a concrete example with generated output and edit ranges
 * (today) **andrewbranch** set milestone to `TypeScript 7.2.0 Beta`, and removed from milestone `TypeScript 7.1.1 RC`

### [Issue microsoft/TypeScript#64705](https://github.com/microsoft/TypeScript/issues/64705) (Closed, `Bug`)

**False negative issues in function type parameters of ts2824**

*TypeScript fails to report TS2824 when a renamed type parameter binding is unused as a value in a function type.*

 * created by **bvanjoi**
 * (8 weeks ago) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64900](https://github.com/microsoft/TypeScript/pull/64900) (Closed, `For Backlog Bug`)

**Fix unused renaming detection in function types**

*Correct unused-renaming detection so type-only references in generic function types do not suppress diagnostics for unused destructured value bindings.*

 * [3 weeks ago](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-6959215523) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [3 weeks ago](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-6960122889) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [5 days ago](https://github.com/microsoft/TypeScript/pull/64900#issuecomment-7427802175) **wickstudio** asked whether anything else was needed from their side
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65392](https://github.com/microsoft/TypeScript/pull/65392) (Open, `For Milestone Bug`, **johnfav03**)

**Fix object literal method with bigint property name omitted in declaration emit \(\#61769\)**

*Fix declaration emit and type checking for object literal methods using bigint literal property names.*

 * (1 month ago) **typescript-automation[bot]** added label `For Milestone Bug`, and assigned to **johnfav03**
 * [today](https://github.com/microsoft/TypeScript/pull/65392#issuecomment-7554782311) **rudy-07** said "friendly ping on this!"
 * [today](https://github.com/microsoft/TypeScript/pull/65392#issuecomment-7559392747) **RyanCavanaugh** noted that the area was complex and asked what motivated the PR and how bigint-named properties were being used
 * [today](https://github.com/microsoft/TypeScript/pull/65392#issuecomment-7560157779) **rudy-07** said "@RyanCavanaugh i understand the need for deeper thinking in this area, no use for me specifically, was just browsing through issues to contribute to."

### [PR microsoft/TypeScript#65603](https://github.com/microsoft/TypeScript/pull/65603) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Allow expando assignments to merge with same\-named type\-only namespace members**

*Allow expando assignments to merge with same-named type-only namespace members while preserving safe declaration emission and alias behavior.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7045821495) **Copilot** restacked the changes through the binder fix, declaration emit fix, and baseline updates, noting that the final tree matched the pre-restack head
 * [5 days ago](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7424256687) **jakebailey** said "The "mcfly" here is pretty wacky, it would be nice if this were rebased into a proper 2-commit form since I can't tell at all whether the new tests are doing anything?"
 * [5 days ago](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7424774704) **jakebailey** said "I can't put my finger on it, but I could have sworn there was a good reason to not do this. Maybe @weswigham or @ahejlsberg remember?"
 * [later](https://github.com/microsoft/TypeScript/pull/65603#issuecomment-7591284309) **ahejlsberg** explained that the change was likely an oversight, endorsed the fix, and clarified that expando assignment declarations should be suppressed when value or alias declarations exist

### [Issue microsoft/TypeScript#65638](https://github.com/microsoft/TypeScript/issues/65638) (Closed, `Bug`, `Domain: LS: TSServer`)

**Opening or closing an unsaved dependency leaves stale diagnostics after a large file\-watch batch**

*Large file-watch batches cause stale diagnostics when an imported dependency is opened with unsaved changes or closed without saving.*

 * (2 weeks ago) **RyanCavanaugh** added labels `Bug`, `Domain: LS: TSServer`, and set milestone to `Backlog`
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65653](https://github.com/microsoft/TypeScript/issues/65653) (Closed, `Needs Investigation`, **andrewbranch**, **RyanCavanaugh**, **Copilot**)

**API build orchestrator cannot start a content mapper**

*The API build orchestrator cannot launch configured content mappers with external code enabled, preventing incremental checking for custom file extensions.*

 * (2 weeks ago) **RyanCavanaugh** assigned to **andrewbranch**, **Copilot**, **RyanCavanaugh**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65670](https://github.com/microsoft/TypeScript/pull/65670) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Let the API build orchestrator run content mappers in trusted sessions**

*Enable API build orchestrators to run content mappers in trusted sessions while honoring external-code permissions and preserving incremental builds.*

 * **RyanCavanaugh** assigned to **RyanCavanaugh**
 * (2 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65718](https://github.com/microsoft/TypeScript/pull/65718) (Closed, `For Backlog Bug`)

**Preserve dependency invalidation after large watch batches**

*Preserve dependency invalidation during large watch-event batches to prevent stale diagnostics when files switch between disk and unsaved contents.*

 * created by **benjibunbun**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65718#issuecomment-7241804056) **benjibunbun** said "@microsoft-github-policy-service agree"
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65742](https://github.com/microsoft/TypeScript/issues/65742) (Closed, `Bug`, `Domain: check: Contextual Types`)

**\`\(\) =\> NoInfer\<T\>\` rejects \`async \(\) =\> Promise\.reject\(\.\.\.\)\`, which \`\(\) =\> T\` accepts**

*TypeScript rejects an async callback returning Promise.reject with NoInfer<T>, despite accepting equivalent non-NoInfer or explicitly typed callbacks.*

 * (1 week ago) **RyanCavanaugh** added labels `Bug`, `Domain: check: Contextual Types`, and set milestone to `Backlog`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65818](https://github.com/microsoft/TypeScript/pull/65818) (Open, `Domain: Performance`, `For Uncommitted Bug`, **ahejlsberg**)

**Avoid cross\-product expansion of \`U & \(U \| null \| undefined\)\` intersections**

*Prevent intersection expansion from causing exponential type growth by reducing redundant nullable unions and avoiding TS2589/TS2590 errors.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7530321105) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no issues between the baseline and PR
 * **typescript-automation[bot]** assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7555695109) **maschwenk** described dropping the conditional-type check and reducing union expansion from N^4 to N^2, resolving several repros and lowering MikroORM test memory from 37.39M to 17.23M while preserving non-nullable narrowing behavior
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7559074512) **ahejlsberg** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7559078814) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [today](https://github.com/microsoft/TypeScript/pull/65818#issuecomment-7560278286) **typescript-automation[bot]** provided the requested performance comparison results for the pull request

### [Issue microsoft/TypeScript#65819](https://github.com/microsoft/TypeScript/issues/65819) (Closed, `Bug`)

**JSDoc auto\-import use import type syntax in content\-mapper file**

*JSDoc auto-imports in content-mapped files incorrectly generate TypeScript-only imports instead of JavaScript-compatible `import()` type references.*

 * created by **jasonlyu123**
 * (yesterday) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65823](https://github.com/microsoft/TypeScript/pull/65823) (Open, `For Backlog Bug`)

**Exclude \`export type \*\` members from module namespace properties**

*Exclude `export type *` symbols from module namespace properties while preserving their availability in type-only positions.*

 * (4 days ago) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65823#issuecomment-7587872204) **maschwenk** dropped the `getPropertyAt` workaround and fixed the root cause by excluding `typeOnlyExportStarMap` symbols from properties while preserving members for type positions; copied the map during module cloning and confirmed spread, `keyof`, and assignability now matched `export type { x }` without other baseline changes

### [Issue microsoft/TypeScript#65824](https://github.com/microsoft/TypeScript/issues/65824) (Closed, `Domain: Performance`, `Possible Improvement`)

**\`transpileModule\` through \`typescript/sync\` is ~20% slower per call in 7\.1\.1\-rc than in 7\.1\.0\-beta**

*`transpileModule` calls through `typescript/sync` are approximately 20% slower in TypeScript 7.1.1-rc than 7.1.0-beta, impacting ts-loader cold-build performance.*

 * (2 days ago) **RyanCavanaugh** added labels `Domain: Performance`, `Possible Improvement`, and set milestone to `Backlog`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65836](https://github.com/microsoft/TypeScript/pull/65836) (Closed, `For Backlog Bug`)

**Unwrap NoInfer when computing awaited types**

*Fix awaited type computation to unwrap NoInfer types.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7526173770) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed without issues
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7526468653) **typescript-automation[bot]** reported that the DT tests completed with unchanged results and linked the build log
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65836#issuecomment-7526502510) **typescript-automation[bot]** reported the requested performance-run results, including baseline-versus-PR compiler metrics
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65838](https://github.com/microsoft/TypeScript/issues/65838) (Closed, `Design Limitation`)

**Regarding the behavior of \`\(\) =\> never\`**

*Explicitly typed arrow functions returning `never` do not narrow control flow, unlike contextually typed arrows and function declarations.*

 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7483909859) **abc-abc-ab** said "Why is it necessary to explicitly specify the types? If there is no such necessity, then the specifications for functions f and g should be made consistent."
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7487967942) **nmain** explained that explicit types were necessary for performance because control-flow graphs were built before type inference, preventing inferred never-returning calls from being modeled as unreachable without adding all calls and incurring excessive slowdown
 * **RyanCavanaugh** added label `Design Limitation`
 * [today](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7571461476) **github-actions[bot]** said "This issue has been marked as "Design Limitation" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [Issue microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839) (Closed, `Not a Defect`, **ahejlsberg**)

**7\.1 RC regression: \`dict\['constructor'\]\` on an interface assumes the type of \`Object\.prototype\.constructor\`**

*TypeScript 7.1 RC incorrectly treats indexed access to Object.prototype members on string-indexed interfaces as their inherited types.*

 * **ahejlsberg** assigned to **ahejlsberg**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494181479) **ahejlsberg** explained that TypeScript 7.1 RC consistently treated bracket and dot access to inherited `constructor` properties as errors, and suggested casting the key to `string` as a workaround
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7494452072) **Yash-Tamboli** asked whether preserving backward compatibility in PR #65846 should be considered or whether the new behavior was intended going forward
 * [today](https://github.com/microsoft/TypeScript/issues/65839#issuecomment-7562111414) **Yash-Tamboli** followed up on the backward compatibility versus consistency discussion in index signature resolution and requested review of PR #65846, which included regression tests and compiler baseline validation

### [Issue microsoft/TypeScript#65844](https://github.com/microsoft/TypeScript/issues/65844) (Closed)

**GitHub Releases doesn't contain what's new**

*The TypeScript v7.1 release notes on GitHub lack a description of what’s new and only link to npm.*

 * **DanielRosenwasser** removed label `Duplicate`
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7529296655) **Frulfump** suggested linking to the release notes at minimum, while preferring full notes in GitHub releases, and explained that releases are often their first source of information about new versions
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65844#issuecomment-7535256079) **RyanCavanaugh** said "Yeah, I think we just forgot to fill this into the form on this particular one as the release process recently changed. I've updated it with the link to the blog."
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65846](https://github.com/microsoft/TypeScript/pull/65846) (Open, `For Uncommitted Bug`)

**Fix index signature resolution for Object\.prototype members**

*Restore string index signature resolution for bracket access to Object.prototype names while preserving explicit members and circularity safeguards.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7492871065) **Yash-Tamboli** requested maintainer feedback and review for the regression fix, noting its test coverage and willingness to address changes
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7492888356) **Yash-Tamboli** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65846#issuecomment-7562089271) **Yash-Tamboli** requested maintainer approval of the pending CI workflows and review of the proposed fix, noting that Copilot found no issues and the CLA check passed

### [PR microsoft/TypeScript#65851](https://github.com/microsoft/TypeScript/pull/65851) (Open, `For Backlog Bug`)

**Deduplicate equivalent auto\-import completions**

*Deduplicate auto-import completions when equivalent suggestions share the same import, insertion text, kind, and deprecation status.*

 * created by **emerardd**
 * (2 days ago) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65851#issuecomment-7581630443) **emerardd** reported moving the fix earlier in the auto-import pipeline, adding coverage for duplicate suggestions and ambient module shadowing, and passing the relevant test suites in `305f5bd0a`

### [Issue microsoft/TypeScript#65854](https://github.com/microsoft/TypeScript/issues/65854) (Open, `Bug`)

**\`\-\-incremental\` keeps an error about a deleted file after a nested \`node\_modules\` folder is removed**

*Incremental TypeScript builds retain errors referencing a deleted nested node_modules package until the .tsbuildinfo file is removed.*

 * created by **adrienvalcke-ux**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65855](https://github.com/microsoft/TypeScript/issues/65855) (Open, `Bug`)

**\`tsc \-b\` exits 0 after a referenced project is changed to \`"composite": false\`; a clean build reports TS6306**

*`tsc -b` incorrectly exits successfully after a referenced project changes to `composite: false`, while a clean build reports TS6306.*

 * created by **YGTao**
 * [today](https://github.com/microsoft/TypeScript/issues/65855#issuecomment-7560042398) **RyanCavanaugh** said "This doesn't seem like a thing a person would do. Are you doing exploratory testing looking for issues?"
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Dormant`
 * [today](https://github.com/microsoft/TypeScript/issues/65855#issuecomment-7560466550) **YGTao** clarified that the issue came from fuzzing and explained that it could affect cached CI builds when a referenced project loses `composite`, causing `tsc -b` to exit successfully while a clean build fails with TS6306; committed to noting fuzzing origins in future reports
 * [today](https://github.com/microsoft/TypeScript/issues/65855#issuecomment-7562413970) **RyanCavanaugh** clarified that build mode has fuzzy invariants and is not a suitable fuzzing target, noting that sufficiently unusual edits may require `--build --force`
 * [today](https://github.com/microsoft/TypeScript/issues/65855#issuecomment-7570488897) **YGTao** acknowledged the build-mode fuzzing guidance and said they would focus on watch mode and the language server instead

### [Issue microsoft/TypeScript#65857](https://github.com/microsoft/TypeScript/issues/65857) (Open, `Bug`)

**\`tsc \-\-incremental\` keeps "Cannot find module" after the package is installed without type declarations; a clean build passes**

*Incremental TypeScript builds retain a stale “Cannot find module” error after an untyped package is installed, while clean builds succeed.*

 * created by **YGTao**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Dormant`

### [PR microsoft/TypeScript#65858](https://github.com/microsoft/TypeScript/pull/65858) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**🤖 Pick PR \#65848 \(Fix content mapper bugs with projec\.\.\.\) into release\-7\.1**

*Cherry-pick PR #65848 into release-7.1 after resolving merge conflicts and reviewing the resulting diff for unexpected changes.*

 * (yesterday) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65862](https://github.com/microsoft/TypeScript/issues/65862) (Closed)

**format\.GetContainingList returns nil for FunctionType parameters, causing change\.Tracker\.Delete to panic**

*format.GetContainingList returns nil for FunctionType type or value parameters, causing change.Tracker.Delete to panic instead of removing nodes cleanly.*

 * created by **trevorade**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65863](https://github.com/microsoft/TypeScript/pull/65863) (Open, `For Backlog Bug`)

**Keep references to imported files that are not modules in incremental builds**

*Preserve references to imported files that cease being modules so incremental builds correctly invalidate dependent diagnostics without panics.*

 * created by **subils**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65863#issuecomment-7563541621) **jakebailey** said "This is two commits, but the baseline only gets accepted in the second. Can you rewrite this so that the first commit accepts the initial baseline, such that the second then shows the diff?"
 * [today](https://github.com/microsoft/TypeScript/pull/65863#issuecomment-7566131441) **subils** explained that the first commit added a regression test and baseline exposing the stale TS2554 error, while the second commit fixed it and updated the baseline; noted that `--pretty false` was required because pretty output panicked when printing the stale diagnostic

### [PR microsoft/TypeScript#65864](https://github.com/microsoft/TypeScript/pull/65864) (Closed, `For Uncommitted Bug`)

**fix\(65862\): handle function types in signature list**

*Handle function types correctly when processing signature lists.*

 * created by **a-tarasyuk**
 * (yesterday) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65866](https://github.com/microsoft/TypeScript/pull/65866) (Closed, `For Backlog Bug`)

**Use JSDoc type imports in files mapped to JavaScript**

*Update JSDoc auto-import completions to use inline type imports when content-mapped files are exposed as JavaScript.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65866#issuecomment-7537220987) **kokbee** said "@microsoft-github-policy-service agree"
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65866#issuecomment-7542865536) **jakebailey** asked why keeping memory usage low during local testing was requested
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65866#issuecomment-7543011835) **kokbee** explained that the request was intended to reduce local memory usage during tests and that the note was removed from the PR description
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65872](https://github.com/microsoft/TypeScript/issues/65872) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**tsc \-\-lsp on Windows sometimes hangs on shutdown after project file changes**

*On Windows, `tsc --lsp` intermittently hangs during shutdown when project files are modified shortly beforehand, particularly in CI.*

 * created by **colinhacks**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [Issue microsoft/TypeScript#65874](https://github.com/microsoft/TypeScript/issues/65874) (Open)

**TS 7: declaration emit writes pkg/src/\.\.\. instead of pkg/lib/\.\.\. when a sibling file of the referenced project imports the declaring file relatively**

*TypeScript 7 incorrectly emits declaration imports pointing to a referenced package’s `src` files instead of its configured `lib` output.*

 * created by **sedlakr**
 * [later](https://github.com/microsoft/TypeScript/issues/65874#issuecomment-7582514816) **sedlakr** clarified that the import cycle was unnecessary, provided a smaller reproduction showing that including a sibling file with a relative import caused inferred types to emit `pkg-a/src/...` instead of `pkg-a/lib/...`, and reported related observations about `import type` and cycle removal

### [PR microsoft/TypeScript#65877](https://github.com/microsoft/TypeScript/pull/65877) (Closed, `For Uncommitted Bug`)

**Required checks**

*Defines the required checklist items contributors must verify before submitting a pull request.*

 * created by **Arrikk**
 * (today) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65877#issuecomment-7557504452) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * [today](https://github.com/microsoft/TypeScript/pull/65877#issuecomment-7558515081) **RyanCavanaugh** said "Not sure what this is trying to do. You should definitely discuss with us any proposed changes to the repo workflow yaml updates; this isn't the kind of thing we would merge out of the blue."
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65878](https://github.com/microsoft/TypeScript/pull/65878) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**fswatch: issue Windows ReadDirectoryChangesW from a locked OS thread to fix the CancelIoEx shutdown hang**

*Fix Windows fswatch shutdown hangs by issuing ReadDirectoryChangesW from a dedicated locked OS thread, ensuring CancelIoEx can complete.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#65879](https://github.com/microsoft/TypeScript/pull/65879) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Ensure content mapper packages are really in the workspace root in the editor**

*Ensure content mapper package workspace-root checks correctly account for filesystem case sensitivity across Windows and macOS.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65879#issuecomment-7564003547) **andrewbranch** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65879#issuecomment-7564006006) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65879#issuecomment-7564098810) **typescript-automation[bot]** said "Hey, @andrewbranch! I've created #65885 for you."

### [PR microsoft/TypeScript#65880](https://github.com/microsoft/TypeScript/pull/65880) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Omit non\-identifier names from completions without a property access**

*Exclude non-identifier member names from completions when no property-access rewrite is available to prevent invalid syntax and JSDoc comment termination.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65880#issuecomment-7563902890) **jakebailey** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65880#issuecomment-7563905407) **typescript-automation[bot]** started a cherry-pick build for release-7.1 and linked its results
 * [today](https://github.com/microsoft/TypeScript/pull/65880#issuecomment-7564000878) **typescript-automation[bot]** said "Hey, @jakebailey! I've created #65884 for you."

### [PR microsoft/TypeScript#65881](https://github.com/microsoft/TypeScript/pull/65881) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Fix referenced projects with content mappers in the editor**

*Update the editor’s project system to execute content mappers for referenced projects when loading source files such as `.vue` files.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65881#issuecomment-7568354308) **andrewbranch** said "@typescript-bot cherry-pick to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65881#issuecomment-7568356524) **typescript-automation[bot]** reported that the cherry-pick job for release-7.1 started and completed with results available
 * [today](https://github.com/microsoft/TypeScript/pull/65881#issuecomment-7568434293) **typescript-automation[bot]** said "Hey, @andrewbranch! I've created #65889 for you."

### [Issue microsoft/TypeScript#65882](https://github.com/microsoft/TypeScript/issues/65882) (Open)

**Parser accepts \`as\` and \`satisfies\` where erasure changes binary operator grouping**

*Parser should reject `as` or `satisfies` expressions when type erasure changes binary operator grouping and runtime behavior.*

 * created by **magic-akari**

### [PR microsoft/TypeScript#65883](https://github.com/microsoft/TypeScript/pull/65883) (Open, `For Uncommitted Bug`)

**Reject unerasable \`as\` and \`satisfies\` in binary expressions**

*Report unexpected operators when unerasable `as` or `satisfies` assertions in binary expressions alter operator binding.*

 * created by **magic-akari**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`

### [PR microsoft/TypeScript#65884](https://github.com/microsoft/TypeScript/pull/65884) (Open, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65880 \(Omit non\-identifier names from comp\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65880, which omits non-identifier names from completions, into the release-7.1 branch.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**

### [PR microsoft/TypeScript#65885](https://github.com/microsoft/TypeScript/pull/65885) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65879 \(Ensure content mapper packages are \.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65879, which ensures content mapper packages are included, into the release-7.1 branch.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65886](https://github.com/microsoft/TypeScript/issues/65886) (Open, `Bug`, `Domain: check: Order Dependence`, **ahejlsberg**)

**7\.1 regression: declaration order of two recursive interfaces hides TS2322 \(6\.0\.3 and 7\.0\.2 hide it by check order\)**

*TypeScript 7.1+ incorrectly accepts an invalid assignment between recursive interfaces, with error reporting dependent on declaration order.*

 * created by **vivere-dally**

### [PR microsoft/TypeScript#65887](https://github.com/microsoft/TypeScript/pull/65887) (Closed, `Author: Team`, `For Backlog Bug`, **jakebailey**)

**Run transpileModule and transpileDeclaration single\-threaded**

*Run single-file transpilation and declaration generation inline to eliminate goroutine overhead and improve TypeScript synchronization performance.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Backlog Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue
 * [today](https://github.com/microsoft/TypeScript/pull/65887#issuecomment-7568537826) **jakebailey** said "@typescript-bot cherry-pick this to release-7.1"
 * [today](https://github.com/microsoft/TypeScript/pull/65887#issuecomment-7568539720) **typescript-automation[bot]** reported that the release-7.1 cherry-pick job started and provided links to its build status and results
 * [today](https://github.com/microsoft/TypeScript/pull/65887#issuecomment-7568614121) **typescript-automation[bot]** said "Hey, @jakebailey! I've created #65890 for you."

### [Issue microsoft/TypeScript#65888](https://github.com/microsoft/TypeScript/issues/65888) (Open)

**Organize Imports drops comments on non\-first imports/exports and leaves unclosed multiline block comments**

*TypeScript 7 organize imports/exports drops comments on non-first declarations and truncates shared-line multiline comments, leaving them unclosed.*

 * created by **trevorade**
 * [later](https://github.com/microsoft/TypeScript/issues/65888#issuecomment-7588524258) **himanchalkaushale** said "@trevorade Hi, I'd like to work on this and will start by verifying the reproduction steps. Could you please assign it to me if possible? Thanks!"

### [PR microsoft/TypeScript#65889](https://github.com/microsoft/TypeScript/pull/65889) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65881 \(Fix referenced projects with conten\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65881, which fixes referenced projects with content, into the release-7.1 branch.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65890](https://github.com/microsoft/TypeScript/pull/65890) (Closed, `Author: Team`, `For Uncommitted Bug`, **DanielRosenwasser**)

**🤖 Pick PR \#65887 \(Run transpileModule and transpileDe\.\.\.\) into release\-7\.1**

*Requests cherry-picking PR #65887, which updates transpileModule and transpileDeclaration behavior, into the release-7.1 branch.*

 * created by **typescript-automation[bot]**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **DanielRosenwasser**
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65891](https://github.com/microsoft/TypeScript/pull/65891) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Run single\-task WorkGroups and final\-file group prints inline**

*Optimize single-task compiler work by running it inline and avoiding unnecessary goroutines, writer pools, and final-file print goroutines.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [PR microsoft/TypeScript#65892](https://github.com/microsoft/TypeScript/pull/65892) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Anchor PagedLinkStore pages at a per\-store aligned base page**

*Anchor each PagedLinkStore at an aligned per-store base page to prevent sparse page growth and performance degradation from global ID counters.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [PR microsoft/TypeScript#65893](https://github.com/microsoft/TypeScript/pull/65893) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Reuse idle worker goroutines in AsyncConn and LSP server**

*Add a shared worker pool to reuse idle goroutines in AsyncConn and the LSP server, reducing request handling overhead and improving performance.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [PR microsoft/TypeScript#65894](https://github.com/microsoft/TypeScript/pull/65894) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**)

**Additional test coverage**

*Add test coverage for numerous uncovered checker, type-system, JSX, declaration-emission, syntax-hint, and multibyte-name handling paths.*

 * created by **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`, and assigned to **RyanCavanaugh**

### [PR microsoft/TypeScript#65895](https://github.com/microsoft/TypeScript/pull/65895) (Closed, `For Backlog Bug`)

**Keep non\-identifier expando members of const function hosts in declaration emit**

*Preserve non-identifier expando properties on const function hosts during declaration emit, especially when mixed with identifier properties.*

 * created by **darrellchee**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [Issue microsoft/TypeScript#65896](https://github.com/microsoft/TypeScript/issues/65896) (Open)

**Content mappers: with \`dynamicConfig\`, an \`initialize\` timeout is reported as TS18069 on every mapped file**

*With dynamicConfig enabled, content mapper initialization timeouts incorrectly produce TS18069 errors for every mapped file instead of one TS18099 initialization error.*

 * created by **maschwenk**

### [Issue microsoft/TypeScript#65897](https://github.com/microsoft/TypeScript/issues/65897) (Closed, `Possible Improvement`, **RyanCavanaugh**, **Copilot**)

**Content mappers: the 5 second \`initialize\` limit includes process start\-up, so slow first launches of native mappers fail**

*Content mappers can exceed the fixed five-second initialization timeout because process startup time is included, causing slow native mapper launches to fail.*

 * created by **maschwenk**

### [PR microsoft/TypeScript#65898](https://github.com/microsoft/TypeScript/pull/65898) (Open, `For Milestone Bug`)

**Recheck importing files when an untyped module appears or disappears in incremental builds**

*Fix incremental builds to recheck imports when untyped modules are installed or removed, while ensuring stable references and diagnostics.*

 * created by **trh-ds**
 * (later) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Milestone Bug`

