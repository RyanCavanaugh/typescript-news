# Report for 2026-12-06 (Sunday, December 6th, 2026)

10 different users commented on 16 different issues.

## Recommended Actions

 * Response Recommended
    * @Mllkmoha provided detailed benchmark and profiling results supporting the PGO code-generation hypothesis and identifying a direction for the next investigation in [microsoft/TypeScript#65824](https://github.com/microsoft/TypeScript/issues/65824#issuecomment-7460928554)
    * @abc-abc-ab reported inconsistent behavior between lines and requested that functions `f` and `g` behave the same way in [microsoft/TypeScript#65838](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7482472356)
    * @abc-abc-ab asked whether explicitly specifying types was necessary and requested clarification on consistent specifications for functions `f` and `g` in [microsoft/TypeScript#65838](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7483909859)

## Activity Summary

### [PR microsoft/TypeScript#65727](https://github.com/microsoft/TypeScript/pull/65727) (Closed, `Author: Team`, `For Uncommitted Bug`, `dependencies`, `github_actions`)

**Bump the github\-actions group across 1 directory with 4 updates**

*Updates four GitHub Actions dependencies, including CodeQL and Scorecard, to newer versions in the repository’s root workflow configuration.*

 * (1 week ago) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65727#issuecomment-7468351746) **dependabot[bot]** said "Looks like these dependencies are updatable in another way, so this is no longer needed."
 * (today) **dependabot[bot]** closed the issue

### [Issue microsoft/TypeScript#65824](https://github.com/microsoft/TypeScript/issues/65824) (Closed, `Domain: Performance`, `Possible Improvement`)

**\`transpileModule\` through \`typescript/sync\` is ~20% slower per call in 7\.1\.1\-rc than in 7\.1\.0\-beta**

*`transpileModule` calls through `typescript/sync` are approximately 20% slower in TypeScript 7.1.1-rc than 7.1.0-beta, impacting ts-loader cold-build performance.*

 * created by **johnnyreilly**
 * [yesterday](https://github.com/microsoft/TypeScript/issues/65824#issuecomment-7441850375) **jakebailey** said "Hm, maybe adding some sort of API usage to PGO would help, but I'm not entirely certain how to integrate it."
 * [today](https://github.com/microsoft/TypeScript/issues/65824#issuecomment-7460928554) **Mllkmoha** reported controlled benchmarks and profiling results showing that PGO slowed the repeated TypeScript API workload, increased stack-growth costs, and produced larger stack frames, while noting that disabling AST inlining was not a demonstrated fix

### [PR microsoft/TypeScript#65832](https://github.com/microsoft/TypeScript/pull/65832) (Open, `Domain: Performance`, `For Uncommitted Bug`)

**parser: remove no\-op work in modifier probes and parent fixup**

*Remove redundant parser state save/restore operations in modifier probes and parent fixup to improve parsing performance.*

 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **jakebailey** added label `Domain: Performance`
 * [today](https://github.com/microsoft/TypeScript/pull/65832#issuecomment-7458538512) **demike** agreed to the Contributor License Agreement
 * [today](https://github.com/microsoft/TypeScript/pull/65832#issuecomment-7461721539) **jakebailey** said "@typescript-bot perf test this"
 * [today](https://github.com/microsoft/TypeScript/pull/65832#issuecomment-7461723122) **typescript-automation[bot]** reported that the performance test job started and linked to its results
 * [today](https://github.com/microsoft/TypeScript/pull/65832#issuecomment-7462356777) **typescript-automation[bot]** reported that the requested performance run results were available and included compiler comparison metrics

### [PR microsoft/TypeScript#65833](https://github.com/microsoft/TypeScript/pull/65833) (Open, `Author: Team`, `For Uncommitted Bug`, `dependencies`, `github_actions`)

**Bump the github\-actions group across 1 directory with 5 updates**

*Updates five GitHub Actions dependencies, including setup-node, CodeQL, and Scorecard, to newer versions.*

 * created by **dependabot[bot]**
 * (today) **dependabot[bot]** added labels `dependencies`, `github_actions`, `dependencies`, `github_actions`
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65834](https://github.com/microsoft/TypeScript/pull/65834) (Closed, `For Backlog Bug`)

**Allow reading an inherited property redeclared with declare in a field initializer**

*Allow TypeScript to read inherited properties redeclared with `declare` in field initializers without incorrectly reporting use-before-initialization errors.*

 * created by **par333k**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65834#issuecomment-7474504385) **par333k** said "@microsoft-github-policy-service agree"

### [Issue microsoft/TypeScript#65835](https://github.com/microsoft/TypeScript/issues/65835) (Closed, `Not a Defect`)

**TypeScript 'using' declaration incorrectly marked as value never read**

*TypeScript `using` declarations are incorrectly flagged as unused despite being implicitly referenced for resource disposal.*

 * created by **AshleyScirra**
 * **sbatten** assigned to **dbaeumer**
 * **dbaeumer** unassigned **dbaeumer**

### [PR microsoft/TypeScript#65836](https://github.com/microsoft/TypeScript/pull/65836) (Closed, `For Backlog Bug`)

**Unwrap NoInfer when computing awaited types**

*Fix awaited type computation to unwrap NoInfer types.*

 * created by **Andarist**
 * **typescript-automation[bot]** added label `For Backlog Bug`

### [Issue microsoft/TypeScript#65837](https://github.com/microsoft/TypeScript/issues/65837) (Open, `Suggestion`)

**Add shorthand for \`runExternalCode\`**

*Add a `-x` shorthand CLI flag for `--runExternalCode` to simplify enabling content mappers.*

 * created by **remcohaszing**

### [Issue microsoft/TypeScript#65838](https://github.com/microsoft/TypeScript/issues/65838) (Closed, `Design Limitation`)

**Regarding the behavior of \`\(\) =\> never\`**

*Explicitly typed arrow functions returning `never` do not narrow control flow, unlike contextually typed arrows and function declarations.*

 * created by **abc-abc-ab**
 * [later](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7481664750) **MartinJohns** explained that the behavior was working as intended and cited issue #32695’s criteria for recognizing assertion or never-returning function calls
 * [later](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7482472356) **abc-abc-ab** said "Take a look: outside of line 14 (i.e., on lines 20 and 26), it becomes x: number, and no error occurs. As I mentioned earlier, functions f and g should behave in the same way."
 * [later](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7482696111) **MartinJohns** explained that calls to functions without explicit types are not treated as `never`-returning for narrowing, and that this limitation is intentional for performance reasons
 * [later](https://github.com/microsoft/TypeScript/issues/65838#issuecomment-7483909859) **abc-abc-ab** said "Why is it necessary to explicitly specify the types? If there is no such necessity, then the specifications for functions f and g should be made consistent."

### [Issue microsoft/TypeScript#65839](https://github.com/microsoft/TypeScript/issues/65839) (Open, `Not a Defect`, **ahejlsberg**)

**7\.1 RC regression: \`dict\['constructor'\]\` on an interface assumes the type of \`Object\.prototype\.constructor\`**

*TypeScript 7.1 RC incorrectly treats indexed access to Object.prototype members on string-indexed interfaces as their inherited types.*

 * created by **blickly**

