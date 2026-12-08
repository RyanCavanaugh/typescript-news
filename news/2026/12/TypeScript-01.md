# Report for 2026-12-01 (Tuesday, December 1st, 2026)

17 different users commented on 31 different issues.

## Recommended Actions

 * Moderation
    * @DIEGOHORVATTI posted content requiring moderation (Decision-1 score 0.593) in [microsoft/TypeScript#32063](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-7347680200)
    * @erlichmen posted content requiring moderation (Decision-1 score 0.651) in [microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7351146673)
 * Response Recommended
    * @DIEGOHORVATTI asked whether the issue had been resolved yet in [microsoft/TypeScript#32063](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-7347680200)

## Activity Summary

### [Issue microsoft/TypeScript#32063](https://github.com/microsoft/TypeScript/issues/32063) (Open, `Suggestion`, `Awaiting More Feedback`)

**import ConstJson from '\./config\.json' as const;**

*Request support for importing JSON with const assertions so literal values, such as locale arrays, infer precise union types instead of broad strings.*

 * [5 weeks ago](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-6312789386) **jaydenfyi** described a TypeScript content mapper workaround for `as const` JSON behavior, noted its compound-extension and build-output limitations, and reported that a later commit broke regular JSON support via `const.json`
 * [5 weeks ago](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-6328209063) **frolic** said "Looks like @colinhacks released a similar library: https://github.com/colinhacks/motherload"
 * [3 weeks ago](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-6715589767) **DetachHead** suggested allowing users to override the built-in JSON content mapper or use an extension such as `.const.json` to narrow JSON types
 * [later](https://github.com/microsoft/TypeScript/issues/32063#issuecomment-7347680200) **DIEGOHORVATTI** said "Haven't they resolved this yet? o god"

### [Issue microsoft/TypeScript#32210](https://github.com/microsoft/TypeScript/issues/32210) (Closed, `Bug`, `Domain: lib.d.ts`)

**MediaQueryList\.prototype\.addListener & removeListener are marked as deprecated**

*MediaQueryList addListener and removeListener are incorrectly marked deprecated in TypeScript despite remaining valid CSSOM signatures.*

 * **RyanCavanaugh** added label `Needs Human Review`
 * (12 weeks ago) **RyanCavanaugh** closed the issue
 * **RyanCavanaugh** removed label `Needs Human Review`
 * [later](https://github.com/microsoft/TypeScript/issues/32210#issuecomment-7339269494) **Maxim-Mazurok** acknowledged that current browsers widely support the standard change event API, agreed with retaining deprecated legacy methods while requiring the standard methods in typings, and accepted the resolution

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [5 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7195217877) **314systems** said "I think we've accidentally launched a DDoS (Distributed Denial of Shipping) attack on the TypeScript team."
 * [5 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7197592991) **jakebailey** said "We pushed the RC until Thanksgiving, please chill"
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7257946476) **li-jia-nan** asked for the current target date or release window for the TypeScript 7.1 stable release and an update on remaining work or blockers
 * [later](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7351146673) **erlichmen** said "We got GTA6 before typescript 7.1 #sorry-not-sorry"

### [Issue microsoft/TypeScript#64390](https://github.com/microsoft/TypeScript/issues/64390) (Closed)

**TypeScript 7 \(native\) silently accepts mismatched types past the relater depth fuse**

*TypeScript 7’s native compiler silently accepts deeply nested mismatched types after the relation-depth fuse changed TS2321 failures to indeterminate results.*

 * [2 days ago](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7256027838) **benglewis** asked whether TypeScript 7 was expected to silently accept incompatible assignments when comparison reached its depth limit, noting that TypeScript 5.9.3 reported TS2321 while the 7.1 beta exited without a diagnostic
 * [yesterday](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7285417490) **RyanCavanaugh** said "It depends on what the outer context is when the depth limit is hit. A code example would be necessary to clarify."
 * [today](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7316356527) **benglewis** provided a shell-based reproduction showing that TypeScript 5.9.3 reported TS2321 for a 101-level generic nesting while 7.1.0-beta exited without a diagnostic
 * [today](https://github.com/microsoft/TypeScript/issues/64390#issuecomment-7327989065) **RyanCavanaugh** said "We're not making any guarantees about what manual instantiation like that does. Dynamic instantiation should "do the right thing" depending on what the outer context is."

### [Issue microsoft/TypeScript#65508](https://github.com/microsoft/TypeScript/issues/65508) (Closed, `Bug`, `Domain: check: Order Dependence`)

**Go checker: finite indexed\-access constraint loses its explicit bound depending on prior file checking**

*Go checker reports a spurious TS2339 for indexed-access constraints when prior file-checking order causes the explicit bound to be lost.*

 * (2 weeks ago) **RyanCavanaugh** added labels `Bug`, `Domain: check: Error Instability`, and set milestone to `Backlog`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65555](https://github.com/microsoft/TypeScript/pull/65555) (Closed, `Author: Team`, `For Backlog Bug`, **jakebailey**)

**Also track increasing type IDs for base constraint walks**

*Track type IDs alongside recursion identities during base-constraint walks to avoid prematurely stopping finite indexed-access chains and false TS2339 errors.*

 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65555#issuecomment-6962054137) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65555#issuecomment-6962206593) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and pull request
 * [2 weeks ago](https://github.com/microsoft/TypeScript/pull/65555#issuecomment-6963273388) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [today](https://github.com/microsoft/TypeScript/pull/65555#issuecomment-7321993832) **jakebailey** said "In my stack, it just gets replaced with the "generation" concept; this was actually pulled out of that into something that worked on main."
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65619](https://github.com/microsoft/TypeScript/pull/65619) (Closed, `Domain: Performance`, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Build set instead of binary searching for denormalized origins**

*Optimize denormalized union origin construction by using a type set for membership checks instead of repeated binary searches.*

 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65619#issuecomment-7057735682) **typescript-automation[bot]** reported that the performance test job started and linked to its build results
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65619#issuecomment-7058201437) **typescript-automation[bot]** reported the requested performance-run results, including compiler benchmark comparisons between the baseline and pull request
 * **jakebailey** added label `Domain: Performance`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65650](https://github.com/microsoft/TypeScript/pull/65650) (Closed, `Domain: Performance`, `For Backlog Bug`)

**Coalesce concurrent async source file requests**

*Coalesce concurrent async source-file requests by canonical path, while clearing failed in-flight entries to allow retries.*

 * created by **emerardd**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [1 week ago](https://github.com/microsoft/TypeScript/pull/65650#issuecomment-7120886375) **emerardd** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65650#issuecomment-7317482590) **andrewbranch** said "Lint is failing"

### [PR microsoft/TypeScript#65665](https://github.com/microsoft/TypeScript/pull/65665) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fix more LS escaping related bugs**

*Fix additional escaping-related bugs in LS across several areas, with isolated commits separating tests from implementation changes.*

 * (1 week ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7295503807) **jakebailey** said "Opened #65744"
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7326718821) **DanielRosenwasser** said ""Escaping" == "qualifying"/"rewriting"?"
 * [today](https://github.com/microsoft/TypeScript/pull/65665#issuecomment-7326886642) **jakebailey** said "Sort of, it's more about "some text makes it into the user code via a completion or code action""

### [PR microsoft/TypeScript#65669](https://github.com/microsoft/TypeScript/pull/65669) (Closed, `Author: Team`, `For Uncommitted Bug`, **weswigham**)

**Parse readonly\.Something and keyof\.Other**

*Ensure contextual keywords such as `readonly`, `keyof`, and `not` can be parsed as type names when they are not valid type operators.*

 * [6 days ago](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7172389811) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [6 days ago](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7172710116) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and pull request
 * [6 days ago](https://github.com/microsoft/TypeScript/pull/65669#issuecomment-7173405416) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR and that everything looked good
 * (today) **weswigham** closed the issue

### [PR microsoft/TypeScript#65672](https://github.com/microsoft/TypeScript/pull/65672) (Open, `For Backlog Bug`)

**fix\(parser\): reject \`await using\` declarations split across lines**

*Ensure the parser rejects `await using` declarations and `for` heads when `await` and `using` are separated by a line break.*

 * created by **camc314**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [6 days ago](https://github.com/microsoft/TypeScript/pull/65672#issuecomment-7173496056) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * (today) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`

### [Issue microsoft/TypeScript#65673](https://github.com/microsoft/TypeScript/issues/65673) (Open, `Bug`)

**Parser incorrectly accepts a line break between await and using in await using declarations**

*TypeScript incorrectly accepts a line break between `await` and `using`, rather than reporting a syntax error as required.*

 * created by **camc314**
 * (today) **RyanCavanaugh** added label `Bug`, and set milestone to `Backlog`

### [PR microsoft/TypeScript#65677](https://github.com/microsoft/TypeScript/pull/65677) (Open, `For Uncommitted Bug`)

**Fix panic on invalid thenable yields in async generators**

*Prevent async generator type inference from panicking when invalid thenable yields lack awaited types, while preserving diagnostics and valid yield inference.*

 * created by **camc314**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [6 days ago](https://github.com/microsoft/TypeScript/pull/65677#issuecomment-7176415997) **typescript-automation[bot]** said "This PR doesn't have any linked issues. Please open an issue that references this PR. From there we can discuss and prioritise."
 * [later](https://github.com/microsoft/TypeScript/pull/65677#issuecomment-7343415334) **camc314** said "@codex review"
 * [later](https://github.com/microsoft/TypeScript/pull/65677#issuecomment-7343813580) **camc314** asked @jakebailey to have Copilot review the change, noting that Codex was not working and their monthly Copilot limits were exhausted

### [PR microsoft/TypeScript#65743](https://github.com/microsoft/TypeScript/pull/65743) (Open, `Author: Team`, `For Uncommitted Bug`, **RyanCavanaugh**, **Copilot**)

**Allow private identifiers in optional chains and lower them correctly**

*Enable optional chaining with private identifiers and correctly preserve short-circuiting, receiver binding, deletion, and mixed-chain behavior during lowering.*

 * (yesterday) **typescript-automation[bot]** added labels `For Milestone Bug`, `For Uncommitted Bug`, and removed label `For Milestone Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7328040387) **RyanCavanaugh** said "@copilot you're duplicating code here with the es2020 transform, try to refactor this so it's not so duplicative"
 * [today](https://github.com/microsoft/TypeScript/pull/65743#issuecomment-7328767670) **Copilot** reported refactoring the ES2020 lowering logic into a shared `optionalChainLowering` engine, removing duplication while preserving existing behavior, and noted an uncovered emit change for optional call chains

### [PR microsoft/TypeScript#65748](https://github.com/microsoft/TypeScript/pull/65748) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Update HTML Sanitizer and WebTransport DOM types**

*Refine the previous DOM update by updating HTML Sanitizer and WebTransport DOM type definitions.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7303313511) **typescript-automation[bot]** reported that user tests comparing the baseline and PR with tsc passed successfully
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7303537191) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-versus-PR compiler metrics
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7304546796) **typescript-automation[bot]** reported that testing the top 400 repositories with tsc showed no differences between the baseline and PR, with everything looking good
 * [today](https://github.com/microsoft/TypeScript/pull/65748#issuecomment-7320452551) **jakebailey** said "Even this is enough to perturb negatively..."

### [PR microsoft/TypeScript#65749](https://github.com/microsoft/TypeScript/pull/65749) (Open, `For Backlog Bug`)

**Fix super index reads in downleveled async arrows**

*Fix downleveled async arrows so early nested `super[key]` reads and calls correctly use the writable helper after a later `super` write.*

 * created by **emerardd**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65749#issuecomment-7320899701) **jakebailey** suggested splitting the changes into separate commits for the failing test and baseline, followed by the fix and updated baseline
 * [today](https://github.com/microsoft/TypeScript/pull/65749#issuecomment-7337075080) **emerardd** said "Thanks! I split this into two commits so the baseline diff shows the behavior before and after the fix."

### [PR microsoft/TypeScript#65750](https://github.com/microsoft/TypeScript/pull/65750) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Append decoded AST children into reserved list storage**

*Fix AST decoding to append children into reserved list storage rather than assigning by index to an empty slice.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65751](https://github.com/microsoft/TypeScript/issues/65751) (Closed, `External`)

**TS7 LSP: closing one URI of a file drops the open text of another URI naming the same file \(file:///D:/… and file:///d:/…\)**

*TS7 mishandles case-variant Windows file URIs, so closing one URI removes another’s open overlay and causes crashes or stale text.*

 * created by **YevheniiKotyrlo**

### [Issue microsoft/TypeScript#65752](https://github.com/microsoft/TypeScript/issues/65752) (Closed, `Bug`, **ahejlsberg**)

**Assignability of generic references depends on an earlier check of different type parameters \(unsound\)**

*TypeScript unsoundly caches generic assignability and overload resolution results, allowing earlier checks on different type parameters to affect later type checking.*

 * created by **ben-laird**
 * (today) **ahejlsberg** added label `Bug`, and assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/issues/65752#issuecomment-7330117334) **ahejlsberg** explained that a nine-year-old issue stemmed from #17984 incorrectly reusing relation results when canonicalized type parameter references also appeared in non-canonicalized nested type arguments
 * **ahejlsberg** added to milestone `TypeScript 7.1.1 RC`

### [PR microsoft/TypeScript#65753](https://github.com/microsoft/TypeScript/pull/65753) (Closed, `Author: Team`, `For Uncommitted Bug`, **andrewbranch**)

**Fix NodeBuilder porting bug**

*Fix a NodeBuilder porting bug identified during review of nearby code.*

 * created by **andrewbranch**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **andrewbranch**

### [PR microsoft/TypeScript#65754](https://github.com/microsoft/TypeScript/pull/65754) (Closed, `Author: Team`, `For Milestone Bug`, **ahejlsberg**)

**Fix issue related to canonicalization of type references in relation caches**

*Fixes canonicalization of type references in relation caches, resolving an associated type ordering bug.*

 * created by **ahejlsberg**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Milestone Bug`, `For Milestone Bug`, and assigned to **ahejlsberg**
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7330398206) **ahejlsberg** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7330399900) **typescript-automation[bot]** reported automated build statuses, with `run dt` failing and `perf test this faster` still under review
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7330937210) **typescript-automation[bot]** reported that the DT test run had failed and linked to the build log for details
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7331019152) **typescript-automation[bot]** reported that the user tests comparing the baseline and PR with tsc passed and everything looked good
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7331193529) **typescript-automation[bot]** provided the requested performance-run results, including baseline-versus-PR compiler metrics
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7332177814) **typescript-automation[bot]** reported that testing the top 400 repositories with `tsc` showed no differences between the baseline and PR and that everything looked good
 * [today](https://github.com/microsoft/TypeScript/pull/65754#issuecomment-7333350310) **jakebailey** described another type-collision case involving constrained generics and reported that keying on actual types appeared performance-neutral on xstate/vscode

### [PR microsoft/TypeScript#65755](https://github.com/microsoft/TypeScript/pull/65755) (Open, `For Backlog Bug`)

**fix\(compiler\): invalidate diagnostics for changed module augmentations**

*Fix incremental builds retaining stale TS2451 diagnostics when module augmentations are removed or changed by persisting fingerprints and invalidating affected caches.*

 * created by **Mllkmoha**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65755#issuecomment-7335010956) **Mllkmoha** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65756](https://github.com/microsoft/TypeScript/pull/65756) (Open, `Author: Team`, `For Uncommitted Bug`, `dependencies`, `javascript`)

**Bump tar from 7\.5\.23 to 8\.0\.2**

*Upgrade the tar dependency from 7.5.23 to 8.0.2, including API changes, Node.js 22 support requirements, and extraction fixes.*

 * created by **dependabot[bot]**
 * (today) **dependabot[bot]** added labels `dependencies`, `javascript`
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65757](https://github.com/microsoft/TypeScript/pull/65757) (Closed, `For Uncommitted Bug`)

**Fix 64769**

*Fixes Move to new file import handling for CSS modules, ambient declarations, CommonJS imports, and cross-directory module resolution.*

 * created by **divyanshutata09**
 * (later) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`
 * [later](https://github.com/microsoft/TypeScript/pull/65757#issuecomment-7341377841) **divyanshutata09** said "@microsoft-github-policy-service agree"

