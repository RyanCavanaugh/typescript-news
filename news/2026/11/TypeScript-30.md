# Report for 2026-11-30 (Monday, November 30th, 2026)

18 different users commented on 82 different issues.

## Recommended Actions

 * Moderation
    * @Noxillio posted content requiring moderation (Decision-1 score 0.438) in [microsoft/TypeScript#16057](https://github.com/microsoft/TypeScript/issues/16057#issuecomment-7288057924)
 * Response Recommended
    * @benglewis provided reproduction steps and compiler-version comparison for the differing diagnostics in [microsoft/TypeScript#64390](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7316356527)
    * @michaelfig asked @ExE-Boss to clarify the intended Symbol.for argument type in [microsoft/TypeScript#64451](https://github.com/microsoft/TypeScript/pull/64451#issuecomment-7291692747)
    * @benjibunbun asked whether to preserve file-reading behavior and fix position mapping while adding tests for raw surrogate preservation in [microsoft/TypeScript#65721](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7301893419)
    * @jordanburke provided corrected reproduction details and explained the mixed value-and-promise inference failure in [microsoft/TypeScript#65742](https://github.com/microsoft/TypeScript/issues/65742#issuecomment-7293568449)

## Activity Summary

### [Issue microsoft/TypeScript#16057](https://github.com/microsoft/TypeScript/issues/16057) (Open, `Bug`, `Domain: Something Else`, **sheetalkamat**)

**Typescript Watch \- Cleaning Target Files on Source Deletion**

*Request an option for TypeScript watch mode to delete compiled target files when their source files are removed.*

 * [1.7 years ago](https://github.com/microsoft/TypeScript/issues/16057#issuecomment-2684410076) **sputnik-adam** said "It is now 2025 😬 "
 * [1.7 years ago](https://github.com/microsoft/TypeScript/issues/16057#issuecomment-2709206360) **joshjung** suggested adding a feature that would make watch-mode compilation more convenient despite implementation complexity
 * **RyanCavanaugh** added label `Domain: Something Else`
 * [today](https://github.com/microsoft/TypeScript/issues/16057#issuecomment-7288057924) **Noxillio** said "How does this take 9.5 years to do? I'm certain we've had the technology to do this for quite a while"
 * [today](https://github.com/microsoft/TypeScript/issues/16057#issuecomment-7288389053) **nfarina** said "The real solution is not to use watch mode or IDEs at all because your AI agent is writing/managing all your code and type-checking in a single pass."
 * [today](https://github.com/microsoft/TypeScript/issues/16057#issuecomment-7288684126) **Noxillio** said "Sure, AI is useful, but that's no substitute for this because some people still prefer to actually write their own code instead of being spoon-fed it by Copilot."

### [Issue microsoft/TypeScript#41986](https://github.com/microsoft/TypeScript/issues/41986) (Closed, `Suggestion`, `Awaiting More Feedback`)

**Allow transformers to run without type\-checking**

*Enable custom transformers to run during transpilation while skipping type checking, similar to transpileModule.*

 * [5.6 years ago](https://github.com/microsoft/TypeScript/issues/41986#issuecomment-817892850) **hardfist** requested generating declaration files without type-checking to reduce build times in a large monorepo and noted that server-side transpilation did not require type-checking
 * [5.6 years ago](https://github.com/microsoft/TypeScript/issues/41986#issuecomment-818417461) **Kingwl** explained that the transformation was not yet possible because it depended on the type checker, citing `EmitResolver.createTypeOfDeclaration` and the need to infer `number` when transforming `let a = 1` into a declaration
 * [4.8 years ago](https://github.com/microsoft/TypeScript/issues/41986#issuecomment-1036975114) **pauldraper** argued that transpileModule was the only viable option for speeding up tsc builds in large monorepos and noted that CLI support was missing
 * [today](https://github.com/microsoft/TypeScript/issues/41986#issuecomment-7287422131) **weswigham** said "--noCheck solves this on the CLI. It pulls in minimal type info as needed for emit."
 * (today) **weswigham** closed the issue

### [Issue microsoft/TypeScript#42734](https://github.com/microsoft/TypeScript/issues/42734) (Open, `Bug`, `Rescheduled`, `Domain: classes`, **RyanCavanaugh**, **Copilot**)

**TS18030: An optional chain cannot contain private identifiers**

*TypeScript 4.1.3 incorrectly reports TS18030 when optional chaining accesses a private class field.*

 * **RyanCavanaugh** added label `Domain: classes`
 * **jakebailey** removed label `Fix Available`
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/42734#issuecomment-7181132822) **chharvey** said "Will this be developed in a future version after v7.1?"
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**, and unassigned **armanio123**

### [Issue microsoft/TypeScript#63126](https://github.com/microsoft/TypeScript/issues/63126) (Closed, `Not a Defect`, **ahejlsberg**)

**Instantiation expressions should filter overloads by type parameter constraints**

*Instantiation expressions should filter out overloads whose type parameter constraints reject the supplied type arguments instead of producing an error.*

 * [41 weeks ago](https://github.com/microsoft/TypeScript/issues/63126#issuecomment-3898730751) **RyanCavanaugh** said "I think the docs mean compatible by arity only. I'm not sure why it works this way, though"
 * (41 weeks ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **ahejlsberg**
 * [later](https://github.com/microsoft/TypeScript/issues/63126#issuecomment-7315877814) **ahejlsberg** supported the existing behavior of selecting matching-arity overloads for both call and construct usages, and opposed adding overloading based on explicitly specified type arguments
 * (later) **ahejlsberg** added label `Not a Defect`, and removed label `Needs Investigation`
 * (later) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#64390](https://github.com/microsoft/TypeScript/issues/64390) (Closed)

**TypeScript 7 \(native\) silently accepts mismatched types past the relater depth fuse**

*TypeScript 7’s native compiler silently accepts deeply nested mismatched types after the relation-depth fuse changed TS2321 failures to indeterminate results.*

 * [9 weeks ago](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-5780334610) **RyanCavanaugh** said "Appreciate the disclosure. We have enough organically-encountered issues to not require agents to go looking for additional ones 😉"
 * (9 weeks ago) **ChloeVPin** closed the issue
 * [yesterday](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7256027838) **benglewis** asked whether TypeScript 7 was expected to silently accept incompatible assignments when comparison reached its depth limit, noting that TypeScript 5.9.3 reported TS2321 while the 7.1 beta exited without a diagnostic
 * [today](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7285417490) **RyanCavanaugh** said "It depends on what the outer context is when the depth limit is hit. A code example would be necessary to clarify."
 * [later](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7316356527) **benglewis** provided a shell-based reproduction showing that TypeScript 5.9.3 reported TS2321 for a 101-level generic nesting while 7.1.0-beta exited without a diagnostic

### [PR microsoft/TypeScript#64451](https://github.com/microsoft/TypeScript/pull/64451) (Open, `For Uncommitted Bug`)

**ES\-conformant symbol typing**

*Align TypeScript symbol typing with ECMAScript by preserving registered-symbol identities, unique symbol aliases, and computed symbol-keyed properties.*

 * [9 weeks ago](https://github.com/microsoft/TypeScript/pull/64451#issuecomment-5839205369) **typescript-automation[bot]** said "The TypeScript team hasn't accepted the linked issue #27524. If you can get it accepted, this PR will have a better chance of being reviewed."
 * [9 weeks ago](https://github.com/microsoft/TypeScript/pull/64451#issuecomment-5875128111) **michaelfig** said "@microsoft-github-policy-service agree"
 * [3 weeks ago](https://github.com/microsoft/TypeScript/pull/64451#issuecomment-6702437531) **michaelfig** acknowledged the preference for retaining `string` type restrictions and offered to restore the stricter behavior
 * [today](https://github.com/microsoft/TypeScript/pull/64451#issuecomment-7291692747) **michaelfig** asked @ExE-Boss to clarify whether Symbol.for should accept a StringConvertible argument per the ES standard or revert to accepting only strings

### [Issue microsoft/TypeScript#64533](https://github.com/microsoft/TypeScript/issues/64533) (Closed, `API Request`, **andrewbranch**)

**\[API\] Expose some type checker features  that were available in TS6**

*Expose four TypeScript checker APIs for union origins, symbol formatting, unique symbol names, and conditional-type infer parameters.*

 * **RyanCavanaugh** added label `API Request`
 * [4 days ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7189518775) **LukasTy** described how the docs extractor uses `UnionType.getOrigin()` to preserve union alias names, reported that removing it changes 13 of 61 API reference pages and can produce incorrect output, and noted that the proposed `getOrigin()` shape supports their use case
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/64533#issuecomment-7248642229) **eshaanjain26** provided additional evidence that four read-only checker APIs would benefit documentation tooling, recommended prioritizing `UnionType.getOrigin()`, and offered to prepare an API review note
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#64535](https://github.com/microsoft/TypeScript/pull/64535) (Closed, `For Milestone Bug`, **andrewbranch**)

**Expose some type checker features that were available in TS6**

*Expose four TypeScript checker APIs for union origins, symbol formatting, unique symbol metadata, and conditional-type infer parameters.*

 * (8 weeks ago) **typescript-automation[bot]** added label `For Milestone Bug`, removed label `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#64539](https://github.com/microsoft/TypeScript/pull/64539) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fuse local syntax lowerings into one traversal**

*Combine local syntax lowerings into a single traversal to improve transformation performance and reduce memory usage.*

 * [8 weeks ago](https://github.com/microsoft/TypeScript/pull/64539#issuecomment-5897621618) **jakebailey** said "No change???"
 * [8 weeks ago](https://github.com/microsoft/TypeScript/pull/64539#issuecomment-5937115274) **weswigham** explained that the long-term intent was to update `transformers.Chain` to track the full transform stack during traversal and perform walk fusion there
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64567](https://github.com/microsoft/TypeScript/pull/64567) (Closed, `For Uncommitted Bug`)

**Fix TypeScript 7 workspace package detection**

*Update VS Code workspace detection to recognize TypeScript 7 in standard and legacy packages while preserving compatibility and resolution behavior.*

 * (8 weeks ago) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [8 weeks ago](https://github.com/microsoft/TypeScript/pull/64567#issuecomment-5925914328) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * [today](https://github.com/microsoft/TypeScript/pull/64567#issuecomment-7288827034) **RyanCavanaugh** said "Other than that, how was the play, Mrs. Lincoln?"
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#64663](https://github.com/microsoft/TypeScript/pull/64663) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**, **jakebailey**)

**\[api\] Preserve synchronous IPC exchange order, off\-goroutine**

*Rework synchronous IPC to preserve nested exchange order by handling requests in goroutines and routing callbacks through the connection’s message loop.*

 * (7 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#64666](https://github.com/microsoft/TypeScript/issues/64666) (Closed, `Bug`)

**panic: Diagnostic emitted without context**

*Nightly TypeScript crashes with “Diagnostic emitted without context” when generating declarations for an interface extending a locally declared interface.*

 * created by **YuanchengJiang**
 * (7 weeks ago) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#64740](https://github.com/microsoft/TypeScript/issues/64740) (Closed, `Needs Investigation`, **andrewbranch**)

**\[API\] \`ConditionalType\` has no counterpart to \`root\` of TypeScript 6 \(the node it was declared with\)**

*Expose a TypeScript 7 API counterpart to ConditionalType.root.node so consumers can inspect conditional types’ declared branches.*

 * (5 weeks ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**
 * **andrewbranch** added to milestone `TypeScript 7.1.1 RC`
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#64758](https://github.com/microsoft/TypeScript/issues/64758) (Closed, `Bug`)

**TS7 LSP: documentHighlight returns nothing when the file path contains '@'**

*TS7 LSP documentHighlight returns no results when file paths contain unencoded `@` due to mismatched URI encoding.*

 * [1 week ago](https://github.com/microsoft/TypeScript/issues/64758#issuecomment-7094041981) **mhmdazkanfl** reproduced the Windows `textDocument/documentHighlight` issue with TypeScript 7.0.2, provided detailed environment and reproduction steps, and reported that Zed returned no highlights while VS Code returned three due to differences in Windows file URI encoding
 * [1 week ago](https://github.com/microsoft/TypeScript/issues/64758#issuecomment-7094508196) **mhmdazkanfl** said "I want to open a pull request to fix this issue. The issue has no milestone. If the team wants a community pull request for this issue, can a maintainer assign the Backlog milestone?"
 * **RyanCavanaugh** added to milestone `Backlog`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64775](https://github.com/microsoft/TypeScript/pull/64775) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Compress paged link\-store references**

*Compress dense checker link-store page entries from pointers to four-byte arena indexes, reducing storage while preserving map-backed stores unchanged.*

 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64775#issuecomment-6174935260) **typescript-automation[bot]** provided the requested performance run results and comparison metrics
 * [6 weeks ago](https://github.com/microsoft/TypeScript/pull/64775#issuecomment-6175006477) **jakebailey** said "This one's a bit pitiful. Basically the strategy is to make stores hold indexes into a dense array instead of always placing in sparse. But it's more complicated."
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64906](https://github.com/microsoft/TypeScript/pull/64906) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Add tests for check order dependence**

*Add test coverage for check-order-dependent behavior and ordering-related edge cases identified during debugging.*

 * (5 weeks ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/64906#issuecomment-6481649710) **jakebailey** said "Drafting for now, as I need to update this with the plethora of new cases I've found"
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64946](https://github.com/microsoft/TypeScript/pull/64946) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Remove checker pointer from Type**

*Reduce the Type structure from 40 to 32 bytes by moving its checker pointer into LazyState.*

 * [5 weeks ago](https://github.com/microsoft/TypeScript/pull/64946#issuecomment-6376663737) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR, including compiler metrics and memory usage
 * [5 weeks ago](https://github.com/microsoft/TypeScript/pull/64946#issuecomment-6376728957) **jakebailey** said "Pretty disappointing, but I also didn't check the size class, and then also I don't think we allocate these in arenas"
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64952](https://github.com/microsoft/TypeScript/pull/64952) (Closed, `For Backlog Bug`)

**Fix declaration emit crash on inaccessible heritage types**

*Fix declaration emit crashes by reporting inaccessible heritage types with correct diagnostics, including class expressions and unnamed default-exported classes.*

 * created by **chengchuu**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#64996](https://github.com/microsoft/TypeScript/pull/64996) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Inline storage for small symbol tables**

*Inline storage for four entries in small symbol tables is proposed to improve binding performance and reduce allocations.*

 * [1 month ago](https://github.com/microsoft/TypeScript/pull/64996#issuecomment-6482423627) **jakebailey** said "Yeah, I just tried, and it doesn't seem to help (or makes things worse), because the compiler just isn't smart enough."
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/64996#issuecomment-6490412806) **DanielRosenwasser** clarified that he meant using the stack for temporary storage before allocating the precise size, similar to the parser
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/64996#issuecomment-6525157790) **ahejlsberg** said "@RyanCavanaugh Not really sure why we'd take this. It generally increases memory by 0.5% and has no positive effect on performance."
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65017](https://github.com/microsoft/TypeScript/pull/65017) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Skip non\-scope ancestors quickly in NameResolver\.Resolve**

*Optimize NameResolver.Resolve by skipping non-scope ancestors and simplifying local lookups for straightforward block-like scopes without changing resolution results.*

 * **jakebailey** added label `Domain: Performance`
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65017#issuecomment-6507971544) **typescript-automation[bot]** reported the requested performance run results, including baseline-versus-PR compiler metrics
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65017#issuecomment-6531358576) **jakebailey** said "This also seems like virtually no difference..."
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65019](https://github.com/microsoft/TypeScript/pull/65019) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Split link store lookups into inlineable fast paths**

*Refactor LinkStore lookups to isolate entry creation, enabling inlineable fast paths for the common existing-entry case.*

 * **jakebailey** added label `Domain: Performance`
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65019#issuecomment-6508179552) **typescript-automation[bot]** reported the requested performance run results, including baseline-versus-PR compiler comparison data
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65019#issuecomment-6531349374) **jakebailey** said "Hm, seems like virtually no difference."
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65025](https://github.com/microsoft/TypeScript/pull/65025) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Pre\-size member, export, and locals symbol tables**

*Pre-size symbol tables for members, exports, and locals using declaration-based capacity hints to reduce repeated allocations while preserving insertion order.*

 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65025#issuecomment-6508738862) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65025#issuecomment-6508803056) **Copilot** reported that a custom repository setup step failed during the Copilot code review run and directed maintainers to inspect the workflow logs and configuration
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65025#issuecomment-6531121550) **jakebailey** said "This does not feel super worth it based on the benchmarks and the amount of code"
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65038](https://github.com/microsoft/TypeScript/pull/65038) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Inline the common fast\-fail of isSimpleTypeRelatedTo**

*Optimize isSimpleTypeRelatedTo by inlining common fast-fail checks and short-circuiting deterministic type relationships without changing results.*

 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65038#issuecomment-6508727049) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * **jakebailey** added label `Domain: Performance`
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65038#issuecomment-6510081003) **typescript-automation[bot]** provided the requested TypeScript compiler performance results comparing the baseline and PR
 * [today](https://github.com/microsoft/TypeScript/pull/65038#issuecomment-7295241562) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65038#issuecomment-7295243660) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65038#issuecomment-7296212760) **typescript-automation[bot]** provided the requested performance-run results comparing the baseline and pull request
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65040](https://github.com/microsoft/TypeScript/pull/65040) (Open, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Avoid allocations and redundant work when checking calls and object literals**

*Optimize call and object literal checks to avoid unnecessary allocations and redundant computation.*

 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65040#issuecomment-6509791640) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * **jakebailey** added label `Domain: Performance`
 * [1 month ago](https://github.com/microsoft/TypeScript/pull/65040#issuecomment-6510782162) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR
 * (today) **jakebailey** closed the issue
 * (today) **jakebailey** reopened the issue

### [PR microsoft/TypeScript#65437](https://github.com/microsoft/TypeScript/pull/65437) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Test WebAssembly memory buffer types**

*Add tests validating WebAssembly memory buffer type definitions in the generated TypeScript DOM libraries.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65437#issuecomment-6783281802) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65437#issuecomment-6783391608) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65437#issuecomment-6785103088) **typescript-automation[bot]** reported that comparing `baseline` and `pr` across the top 1,000 repositories revealed a new `ArrayBufferLike` versus `ArrayBuffer` type error in crynta/terax-ai and requested investigation
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65487](https://github.com/microsoft/TypeScript/pull/65487) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update DOM types**

*Update DOM library types with the latest web platform APIs, interfaces, options, and compatibility changes across browser features.*

 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-6993926110) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-6994198430) **typescript-automation[bot]** provided the requested performance-run results comparing the baseline and PR, including tsc metrics
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-6995260591) **typescript-automation[bot]** reported results from comparing baseline and PR builds across the top 400 repositories, highlighting changed TypeScript errors in VS Code involving an undefined MutationObserverInit value
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7293945791) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7293947684) **typescript-automation[bot]** reported that automated test jobs had started and linked to their build and result statuses
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7294474100) **typescript-automation[bot]** reported that the DefinitelyTyped tests completed and identified branch-only errors in the Node.js v24 and v22 type definitions, including PerformanceEntry mismatches in v24
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7294637902) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7294975303) **typescript-automation[bot]** reported that the requested performance run results were available and included a baseline-versus-PR comparison
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7295644459) **typescript-automation[bot]** reported top-400 repository comparison results showing a notable change, including repeated VS Code build failures involving a `MutationObserverInit | undefined` type error
 * [today](https://github.com/microsoft/TypeScript/pull/65487#issuecomment-7295686545) **jakebailey** reported that the failures were acceptable and attributed the performance regression to checker affinity, which they were investigating
 * (today) **jakebailey** closed the issue
 * (today) **jakebailey** reopened the issue

### [Issue microsoft/TypeScript#65568](https://github.com/microsoft/TypeScript/issues/65568) (Closed, `Bug`, `Domain: Performance`)

**7\.0 regression: \-\-generateTrace runs out of memory on type\-fest's merge\-deep\.d\.ts \(6 GB\+, 5\.9 needs 442 MB\)**

*TypeScript 7.0’s --generateTrace causes extreme memory usage and crashes when tracing type-fest’s merge-deep.d.ts, unlike 5.9.*

 * (5 days ago) **RyanCavanaugh** added labels `Bug`, `Domain: Performance`, and set milestone to `Backlog`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65625](https://github.com/microsoft/TypeScript/issues/65625) (Closed, `Needs Investigation`, **andrewbranch**)

**\[7\.1\] export ScriptTarget enum from typescript/sync and  typescript/async**

*Export the `ScriptTarget` enum from `typescript/sync` and `typescript/async` for consistent compiler options construction.*

 * [1 week ago](https://github.com/microsoft/TypeScript/issues/65625#issuecomment-7063494316) **AviVahl** said "FYI @andrewbranch, as you seem to be the one working on the API. 🙏 "
 * (5 days ago) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [Issue microsoft/TypeScript#65628](https://github.com/microsoft/TypeScript/issues/65628) (Closed, `Bug`, `Domain: Declaration Emit`)

**Declaration emit drops nested destructured \`require\` bindings in JS \(\`const { b: { c } } = require\("\./m"\)\`\)**

*Declaration emit in TypeScript 7.x drops nested destructured CommonJS require bindings, producing invalid or incomplete `.d.ts` files.*

 * (5 days ago) **RyanCavanaugh** added labels `Bug`, `Domain: Declaration Emit`, and set milestone to `Backlog`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65645](https://github.com/microsoft/TypeScript/pull/65645) (Open, `For Backlog Bug`)

**Report element access after an instantiation expression**

*Report TS1477 for non-optional element access after an unparenthesized instantiation expression across a line break.*

 * (1 week ago) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65645#issuecomment-7289952413) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65645#issuecomment-7289955073) **typescript-automation[bot]** reported that the requested test and performance jobs started and provided links to their build results
 * [today](https://github.com/microsoft/TypeScript/pull/65645#issuecomment-7290669143) **typescript-automation[bot]** reported that the DefinitelyTyped test results were ready and unchanged, linking to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65645#issuecomment-7290748326) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65645#issuecomment-7291185548) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR
 * [today](https://github.com/microsoft/TypeScript/pull/65645#issuecomment-7292138479) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [PR microsoft/TypeScript#65665](https://github.com/microsoft/TypeScript/pull/65665) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fix more LS escaping related bugs**

*Fix additional escaping-related bugs in LS across several areas, with isolated commits separating tests from implementation changes.*

 * (6 days ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7295503807) **jakebailey** said "Opened #65744"

### [PR microsoft/TypeScript#65676](https://github.com/microsoft/TypeScript/pull/65676) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Check public API for export completeness, fix missing exports**

*Ensure all publicly reachable types are exported from public entry points, particularly types referenced by CompilerOptions in `typescript/async`.*

 * (5 days ago) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65676#issuecomment-7285466690) **andrewbranch** mentioned that declaration bundlers such as API Extractor and TypeDoc may provide similar built-in functionality, rather than a standalone lint rule
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65681](https://github.com/microsoft/TypeScript/pull/65681) (Closed, `For Backlog Bug`)

**Match document highlights by file path**

*Match document highlights by normalized file paths instead of URI strings to handle encoding and Windows drive-letter differences.*

 * (5 days ago) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [5 days ago](https://github.com/microsoft/TypeScript/pull/65681#issuecomment-7181802632) **mhmdazkanfl** said "@microsoft-github-policy-service agree"
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65685](https://github.com/microsoft/TypeScript/pull/65685) (Closed, `For Backlog Bug`)

**Limit \-\-generateTrace display text to anonymous and literal types**

*Limit --generateTrace display text generation to anonymous object and literal types to prevent excessive memory use from resolving complex types.*

 * created by **MartinFerret**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65697](https://github.com/microsoft/TypeScript/issues/65697) (Closed, `Bug`, `Domain: Content Mappers`, **andrewbranch**)

**Content mapper: Relative import does not fall back to type definition file when original file not in \`include\` array**

*Relative imports of mapped files outside the content mapper’s include paths fail to resolve adjacent type definitions in node_modules.*

 * created by **dummdidumm**
 * (today) **andrewbranch** added labels `Bug`, `Domain: Content Mappers`, set milestone to `TypeScript 7.1.1 RC`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65699](https://github.com/microsoft/TypeScript/pull/65699) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fix language service crash on super type arguments before a template literal**

*Fix a language service crash when querying references or highlights for type parameters in `super<T>` followed by a template literal.*

 * (4 days ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65700](https://github.com/microsoft/TypeScript/issues/65700) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**\`tsc \-\-showConfig\` exits 0 and prints a config when tsconfig\.json has option errors \(6\.0 reported them\)**

*TypeScript 7.0.2 incorrectly lets `tsc --showConfig` succeed and emit partial configuration when tsconfig.json contains invalid options or extends paths.*

 * created by **CarlAllenn**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65703](https://github.com/microsoft/TypeScript/issues/65703) (Closed, `Bug`, **ahejlsberg**, **Copilot**)

**TS 7 folds \`\(2 \*\* 63\) \*\* 3\` in an enum to a negative value**

*TypeScript 7 incorrectly folds enum expressions involving odd powers of 2^63 to negative values instead of JavaScript’s positive results.*

 * (2 days ago) **ahejlsberg** reopened the issue
 * **ahejlsberg** added label `Bug`
 * **RyanCavanaugh** added to milestone `Backlog`
 * (today) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#65705](https://github.com/microsoft/TypeScript/issues/65705) (Open, `Bug`)

**Regression from 6\.0: at ES2015/ES2016, \`super\[k\]\` in a nested async arrow returns the accessor object when the async method writes to \`super\` later**

*TypeScript 7 regresses ES2015/ES2016 transpilation of nested async-arrow `super` property access, returning accessor objects or throwing instead of invoking inherited members.*

 * created by **ktfth**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [Issue microsoft/TypeScript#65706](https://github.com/microsoft/TypeScript/issues/65706) (Open, `Needs Investigation`, **andrewbranch**)

**Content mappers: the editor reports TS6307 for a supplemental output of a file in a referenced project**

*Content mappers incorrectly trigger TS6307 for supplemental outputs from files in referenced projects, causing type-aware linting results to disappear.*

 * created by **magurotuna**
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**

### [Issue microsoft/TypeScript#65707](https://github.com/microsoft/TypeScript/issues/65707) (Open, `Needs Investigation`, **andrewbranch**)

**Content mappers: \`tsc \-p\` reports TS6307 for a mapped file of a referenced project, but \`tsc \-b\` does not**

*`tsc -p` incorrectly reports TS6307 for content-mapped files in referenced composite projects, while `tsc -b` succeeds.*

 * created by **magurotuna**
 * (today) **RyanCavanaugh** added label `Needs Investigation`, and assigned to **andrewbranch**

### [Issue microsoft/TypeScript#65708](https://github.com/microsoft/TypeScript/issues/65708) (Closed, `Not a Defect`)

**Duplicated \`undefined\` in hover**

*TypeScript hover output duplicates `undefined` in optional properties processed through mapped types when `exactOptionalPropertyTypes` is enabled.*

 * created by **cieplypolar**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65708#issuecomment-7240999402) **ahejlsberg** said "This has been fixed and no longer reproduces in TS 7.0."
 * **ahejlsberg** added label `Not a Defect`
 * (today) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#65710](https://github.com/microsoft/TypeScript/issues/65710) (Closed, `Not a Defect`)

**TS2563 drops errors in a later file depending on file order and \`\-\-checkers\`**

*TS2563 in an oversized first file suppresses the expected TS2322 diagnostic in a later file depending on file order and checker count.*

 * created by **maschwenk**
 * **RyanCavanaugh** added label `Not a Defect`
 * [today](https://github.com/microsoft/TypeScript/issues/65710#issuecomment-7284922075) **RyanCavanaugh** said "Hitting boundary condition edges differently depending on checker count is why the checker count flag isn't dynamic in the first place - it's an expected non-invariant."

### [Issue microsoft/TypeScript#65713](https://github.com/microsoft/TypeScript/issues/65713) (Closed)

**Error undefined**

*Reports an undefined error involving a trigonometric expression with π, cosine, sine, and square-root notation.*

 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233457792) **ag7120040-del** said "Study un the university sena"
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233467013) **ag7120040-del** said "More expensive and study un the Canada "
 * [3 days ago](https://github.com/microsoft/TypeScript/issues/65713#issuecomment-7233475070) **ag7120040-del** said "Thanks My people i'm latín american"
 * (today) **RyanCavanaugh** closed the issue

### [Issue microsoft/TypeScript#65714](https://github.com/microsoft/TypeScript/issues/65714) (Closed)

**My latín american great**

*The issue contains an unclear, non-reproducible report with insufficient information to identify the requested change or problem.*

 * created by **ag7120040-del**
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65716](https://github.com/microsoft/TypeScript/pull/65716) (Closed, `Author: Team`, `For Uncommitted Bug`, **ahejlsberg**, **Copilot**)

**Fix enum exponentiation folding at the int64 boundary**

*Fix enum exponentiation folding at the int64 boundary to prevent overflow while preserving valid negative endpoint values and adding coverage.*

 * **ahejlsberg** assigned to **ahejlsberg**
 * (2 days ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65720](https://github.com/microsoft/TypeScript/pull/65720) (Closed, `For Backlog Bug`)

**Preserve nested CommonJS bindings in declaration emit**

*Preserve nested CommonJS destructuring bindings in declaration emit by generating typed declarations while retaining direct named imports.*

 * created by **ecryptoguru**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65720#issuecomment-7243813558) **ecryptoguru** said "@microsoft-github-policy-service agree"
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65721](https://github.com/microsoft/TypeScript/pull/65721) (Open, `For Backlog Bug`)

**Decode malformed UTF\-8 before parsing source files**

*Decode malformed UTF-8 before parsing source files to keep parser positions and JavaScript text output consistent.*

 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7244110246) **jakebailey** asked what an agent-assisted search would search for
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7248884045) **benjibunbun** clarified that they selected the issue for its concrete correctness problem and testability, and updated the PR description accordingly
 * [today](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7288357928) **jakebailey** said "I'm a little wary of this just because it replaces bad stuff with \uFFFD which is the thing we really do not want to do, hence all the wacky WTF-8 esque stuff we do elsewhere"
 * [today](https://github.com/microsoft/TypeScript/pull/65721#issuecomment-7301893419) **benjibunbun** explained that decoding during file reads replaced WTF-8 surrogate bytes before parsing, described gaps in existing tests, and proposed preserving file-reading behavior while aligning position mapping with the API decoder and adding raw-surrogate coverage

### [Issue microsoft/TypeScript#65724](https://github.com/microsoft/TypeScript/issues/65724) (Open, `Bug`)

**Parser splits JSX from a following computed property access, call, or template literal**

*JSX expressions followed by computed properties, calls, or tagged templates are incorrectly split into separate statements instead of being parsed as one expression.*

 * created by **magic-akari**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65725](https://github.com/microsoft/TypeScript/pull/65725) (Open, `For Backlog Bug`)

**Parse JSX elements and fragments as primary expressions**

*Update JSX parsing to treat elements and fragments as primary expressions, enabling chaining while preserving errors for adjacent JSX roots.*

 * created by **magic-akari**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7287153524) **DanielRosenwasser** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7287156355) **typescript-automation[bot]** reported that the requested test and performance jobs had started, with results available or pending
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7287607207) **magic-akari** said "I have a local fix for both issues Copilot flagged in the JSX parser. It adds about 30 lines of Go. Do you think it’s worth including in this PR?"
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7287909068) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7287985389) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7288388906) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR, with no meaningful changes shown in the reported compiler metrics
 * [today](https://github.com/microsoft/TypeScript/pull/65725#issuecomment-7289464152) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no issues between the baseline and PR

### [Issue microsoft/TypeScript#65726](https://github.com/microsoft/TypeScript/issues/65726) (Closed, `Working as Intended`)

**7\.1 regression: mapped type over keyof \({} \| true\) resolves to {} \(bisected to \#65529\)**

*A TypeScript 7.1 nightly regression incorrectly resolves mapped types over `keyof ({} | true)` to `{}`, allowing invalid assignments.*

 * (today) **ahejlsberg** added labels `Not a Defect`, `Working as Intended`, and removed label `Not a Defect`
 * (today) **ahejlsberg** closed the issue

### [Issue microsoft/TypeScript#65731](https://github.com/microsoft/TypeScript/issues/65731) (Open, `Bug`, **RyanCavanaugh**, **Copilot**)

**Declaration emit produces a syntax error \(\`export default namespace\`\) for expando members of a JS \`export default class\`**

*TypeScript declaration emit incorrectly generates invalid `export default namespace` syntax for static members on JavaScript default-exported classes.*

 * created by **abrahamguo**
 * (today) **RyanCavanaugh** added label `Bug`, set milestone to `Backlog`, and assigned to **Copilot**, **RyanCavanaugh**

### [PR microsoft/TypeScript#65732](https://github.com/microsoft/TypeScript/pull/65732) (Closed, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Report tsconfig errors and exit non\-zero for \`tsc \-\-showConfig\`**

*Make `tsc --showConfig` report tsconfig option errors, suppress configuration output, and exit with a non-zero status.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `For Milestone Bug`, `For Milestone Bug`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * (today) **RyanCavanaugh** closed the issue

### [PR microsoft/TypeScript#65733](https://github.com/microsoft/TypeScript/pull/65733) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Fix invalid \`export default namespace\` in declaration emit for expandos on JS \`export default class\`**

*Fix declaration emit for expandos on default-exported JavaScript classes to avoid generating invalid `export default namespace` syntax.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [PR microsoft/TypeScript#65734](https://github.com/microsoft/TypeScript/pull/65734) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fast\-reject string/template literals against template literal targets**

*Short-circuit definitely unrelated string and concrete template literals against template targets to reduce unnecessary inference, cache growth, allocations, and checking time.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7285595065) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7285597833) **typescript-automation[bot]** reported that the requested test jobs started and provided links to their build and result statuses
 * [today](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7286443441) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7286531509) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7286735568) **typescript-automation[bot]** reported the requested performance run results, including baseline-to-PR compiler comparisons
 * [today](https://github.com/microsoft/TypeScript/pull/65734#issuecomment-7287916039) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65735](https://github.com/microsoft/TypeScript/issues/65735) (Closed, `Bug`, **ahejlsberg**)

**\`instanceof\` narrows \`T \| I\` to \`T & C\` instead of \`C\` when \`T\` is unconstrained \(regression from 6\.0\)**

*`instanceof` incorrectly narrows an unconstrained `T | I` to `T & C` rather than `C`, allowing an invalid return and regressing from TypeScript 6.0.*

 * created by **blickly**
 * (today) **ahejlsberg** added label `Bug`, and assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/issues/65735#issuecomment-7295602141) **ahejlsberg** said "This is indeed a bug caused by a slight difference in behavior in getNarrowedTypeWorker between 6.0 and 7.0."
 * **ahejlsberg** added to milestone `TypeScript 7.1.1 RC`
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65736](https://github.com/microsoft/TypeScript/pull/65736) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update PGO file**

*Update the PGO file using the latest output from the TypeScript benchmarking workflow.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65736#issuecomment-7288114705) **jakebailey** said "@typescript-bot perf test this faster"
 * [today](https://github.com/microsoft/TypeScript/pull/65736#issuecomment-7288116858) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65736#issuecomment-7289178430) **typescript-automation[bot]** provided the requested performance run results, showing no significant changes in the reported compiler metrics
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65737](https://github.com/microsoft/TypeScript/pull/65737) (Closed, `Author: Team`, `For Milestone Bug`, **andrewbranch**)

**Fix module resolution fallback to declaration files of content mapper extensions outside their \`include\` patterns so \`allowArbitraryExtensions\` can still work**

*Ensure module resolution falls back to declaration files when content-mapped source files fall outside configured include patterns and arbitrary extensions are allowed.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65738](https://github.com/microsoft/TypeScript/pull/65738) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Test WebTransport stream chunk types**

*Tests WebTransport stream chunk types as part of partially trying out a TypeScript DOM library generator update.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65738#issuecomment-7288645754) **jakebailey** requested TypeScript bot commands to run dt, test top500, and perform a user test
 * [today](https://github.com/microsoft/TypeScript/pull/65738#issuecomment-7288648344) **typescript-automation[bot]** reported that automated build, top-500, and user tests started and provided links to their results
 * [today](https://github.com/microsoft/TypeScript/pull/65738#issuecomment-7289321803) **typescript-automation[bot]** reported that the DT test results were ready and unchanged
 * [today](https://github.com/microsoft/TypeScript/pull/65738#issuecomment-7291376318) **typescript-automation[bot]** reported that running tsc on the top 500 repositories showed no differences between the baseline and PR and that everything looked good
 * [today](https://github.com/microsoft/TypeScript/pull/65738#issuecomment-7292033819) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65739](https://github.com/microsoft/TypeScript/pull/65739) (Closed, `Author: Team`, `For Milestone Bug`, **andrewbranch**)

**Add ConditionalTypeRoot to API**

*Expose ConditionalTypeRoot in the TypeScript API.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Milestone Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65740](https://github.com/microsoft/TypeScript/pull/65740) (Closed, `Author: Team`, `For Milestone Bug`, **andrewbranch**)

**\[API\] Union origin and unique symbols**

*Expose union origin information and unique symbol support through the TypeScript API.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, and assigned to **andrewbranch**
 * (today) **andrewbranch** closed the issue

### [PR microsoft/TypeScript#65741](https://github.com/microsoft/TypeScript/pull/65741) (Closed, `For Backlog Bug`)

**Reject U\+0085 and U\+200B as source whitespace**

*Reject U+0085 and U+200B as invalid JavaScript and TypeScript source whitespace, reporting TS1127 with updated scanner tests and fixtures.*

 * created by **arminazimi**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65741#issuecomment-7290950884) **arminazimi** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65741#issuecomment-7292927956) **RyanCavanaugh** said "Why not remove those cases from IsWhiteSpaceSingleLine instead?"

### [Issue microsoft/TypeScript#65742](https://github.com/microsoft/TypeScript/issues/65742) (Open, `Bug`, `Domain: check: Contextual Types`)

**\`\(\) =\> NoInfer\<T\>\` rejects \`async \(\) =\> Promise\.reject\(\.\.\.\)\`, which \`\(\) =\> T\` accepts**

*TypeScript rejects an async callback returning Promise.reject with NoInfer<T>, despite accepting equivalent non-NoInfer or explicitly typed callbacks.*

 * created by **jordanburke**
 * [today](https://github.com/microsoft/TypeScript/issues/65742#issuecomment-7292745534) **RyanCavanaugh** said "Why are you writing U | NoInfer in the first place?"
 * [today](https://github.com/microsoft/TypeScript/issues/65742#issuecomment-7293568449) **jordanburke** clarified the repro with a two-type-parameter `fold`, explained that `NoInfer<T>` rejects async callbacks for mixed value-and-promise types, and noted the issue had been updated with a simpler reproduction

### [PR microsoft/TypeScript#65743](https://github.com/microsoft/TypeScript/pull/65743) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Allow private identifiers in optional chains and lower them correctly**

*Enable optional chaining with private identifiers and correctly preserve short-circuiting, receiver binding, deletion, and mixed-chain behavior during lowering.*

 * created by **RyanCavanaugh**
 * (today) **RyanCavanaugh** assigned to **Copilot**, **RyanCavanaugh**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `Author: Team`, `Author: Team`, `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`

### [Issue microsoft/TypeScript#65744](https://github.com/microsoft/TypeScript/issues/65744) (Open, `Crash`)

**Declaration emit crashes on an imported class indexed by a computed unique\-symbol static**

*Declaration emit crashes when serializing an imported class indexed by a computed unique-symbol static, producing an unresolved or invalid declaration.*

 * created by **jakebailey**
 * **jakebailey** added label `Crash`

### [PR microsoft/TypeScript#65745](https://github.com/microsoft/TypeScript/pull/65745) (Closed, `Author: Team`, `For Milestone Bug`, **ahejlsberg**)

**Fix issue in \`getNarrowedTypeWorker\`**

*Fix a behavioral discrepancy in getNarrowedTypeWorker between TypeScript versions 6.0 and 7.0.*

 * created by **ahejlsberg**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Milestone Bug`, removed label `For Uncommitted Bug`, and assigned to **ahejlsberg**
 * (today) **ahejlsberg** closed the issue

### [PR microsoft/TypeScript#65746](https://github.com/microsoft/TypeScript/pull/65746) (Open, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Ignore skipped default library weight in checker partitioning**

*Assign zero partitioning weight to unchecked default library files to reduce checker performance costs from skipped-file handling.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7296521973) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7296523647) **typescript-automation[bot]** reported that the requested test and performance jobs started, with results available or pending
 * [today](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7296980582) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, with a link to the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7297215991) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7297307733) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR comparison data
 * [today](https://github.com/microsoft/TypeScript/pull/65746#issuecomment-7298242158) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [Issue microsoft/TypeScript#65747](https://github.com/microsoft/TypeScript/issues/65747) (Open, `Bug`, `Domain: Declaration Emit`, **RyanCavanaugh**, **Copilot**)

**tsgo: panic "Unhandled top\-level node in declaration emit: KindBindingElement" when a destructured binding shadowing a function gets a property assignment**

*TypeScript 7’s declaration emitter panics on a destructured binding shadowing a function when the binding receives a property assignment.*

 * created by **mistyhey**

### [PR microsoft/TypeScript#65748](https://github.com/microsoft/TypeScript/pull/65748) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update HTML Sanitizer and WebTransport DOM types**

*Refine the previous DOM update by updating HTML Sanitizer and WebTransport DOM type definitions.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7302713060) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7302714542) **typescript-automation[bot]** reported that the requested test and performance jobs started, with results available or pending.
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7303181689) **typescript-automation[bot]** reported that the DT test results were ready and unchanged, linking the build log
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7303313511) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7303537191) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR compiler metrics
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7304546796) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good

### [PR microsoft/TypeScript#65749](https://github.com/microsoft/TypeScript/pull/65749) (Open, `For Backlog Bug`)

**Fix super index reads in downleveled async arrows**

*Fix downleveled async arrows so early nested `super[key]` reads and calls correctly use the writable helper after a later `super` write.*

 * created by **emerardd**
 * **typescript-automation[bot]** added label `For Backlog Bug`

