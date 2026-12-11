# Report for 2026-12-05 (Saturday, December 5th, 2026)

6 different users commented on 13 different issues.

## Recommended Actions

 * Response Recommended
    * @vishruthasgowda asked whether an outside PR was still welcome and where the fix was expected to be implemented in [microsoft/TypeScript#60331](https://github.com/microsoft/TypeScript/issues/60331#issuecomment-7456040895)
    * @vishruthasgowda provided updated reproduction details and asked for guidance on where to implement a fix in [microsoft/TypeScript#60331](https://github.com/microsoft/TypeScript/issues/60331#issuecomment-7456571168)
    * @vishruthasgowda reported that the issue was fixed on current main, identified a remaining TS2883 diagnostic, and offered to test a candidate fix in [microsoft/TypeScript#60331](https://github.com/microsoft/TypeScript/issues/60331#issuecomment-7457261933)
    * @demike provided implemented parser optimizations, benchmark results, and a branch for maintainer review in [microsoft/TypeScript#65830](https://github.com/microsoft/TypeScript/issues/65830#issuecomment-7456623578)

## Activity Summary

### [Issue microsoft/TypeScript#60331](https://github.com/microsoft/TypeScript/issues/60331) (Open, `Bug`, `Domain: Declaration Emit`)

**Invalid import path rewrite in declaration file**

*TypeScript 5.6.3 incorrectly rewrites import paths in generated declaration files, causing downstream compilation failures in pnpm monorepos.*

 * (2 years ago) **RyanCavanaugh** added label `Domain: Declaration Emit`, removed label `Help Wanted`, and set milestone to `Backlog`
 * [later](https://github.com/microsoft/TypeScript/issues/60331#issuecomment-7456040895) **vishruthasgowda** said ""Hi, I'm interested in working on this. I noticed the Help Wanted label was removed. Is an outside PR still welcome, and is the fix expected in this repo or in typescript-go?""
 * [later](https://github.com/microsoft/TypeScript/issues/60331#issuecomment-7456571168) **vishruthasgowda** reported that the issue still reproduced on Windows with TypeScript 7.0.2, provided updated reproduction details and noted the repro needed a tsconfig change because downlevelIteration was removed, and offered to work on a fix
 * [later](https://github.com/microsoft/TypeScript/issues/60331#issuecomment-7457261933) **vishruthasgowda** reported that current main fixed the original TS2307 issue by emitting an import from mod2, while noting a new TS2883 diagnostic and offering to test a candidate fix

### [Issue microsoft/TypeScript#65824](https://github.com/microsoft/TypeScript/issues/65824) (Closed, `Domain: Performance`, `Possible Improvement`)

**\`transpileModule\` through \`typescript/sync\` is ~20% slower per call in 7\.1\.1\-rc than in 7\.1\.0\-beta**

*`transpileModule` calls through `typescript/sync` are approximately 20% slower in TypeScript 7.1.1-rc than 7.1.0-beta, impacting ts-loader cold-build performance.*

 * created by **johnnyreilly**
 * [today](https://github.com/microsoft/TypeScript/issues/65824#issuecomment-7441850375) **jakebailey** said "Hm, maybe adding some sort of API usage to PGO would help, but I'm not entirely certain how to integrate it."

### [PR microsoft/TypeScript#65825](https://github.com/microsoft/TypeScript/pull/65825) (Closed, `For Backlog Bug`)

**Rewrite relative dynamic imports in scripts**

*Rewrite relative dynamic imports in scripts while preserving script output and CommonJS require calls.*

 * created by **MuhammadFaizan-prog**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65825#issuecomment-7444356488) **MuhammadFaizan-prog** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65826](https://github.com/microsoft/TypeScript/pull/65826) (Closed, `For Backlog Bug`)

**Deduplicate equivalent auto\-import completions**

*Deduplicate equivalent auto-import completions while preserving distinct module specifiers, import kinds, metadata, and valid named/default import alternatives.*

 * created by **MuhammadFaizan-prog**
 * **typescript-automation[bot]** added label `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65826#issuecomment-7444357670) **MuhammadFaizan-prog** said "@microsoft-github-policy-service agree"

### [PR microsoft/TypeScript#65827](https://github.com/microsoft/TypeScript/pull/65827) (Closed, `For Backlog Bug`)

**Fix declaration emit for imported computed unique\-symbol statics**

*Fix declaration emit panics by serializing imported classes’ computed unique-symbol static keys in the destination scope.*

 * created by **MuhammadFaizan-prog**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`

### [PR microsoft/TypeScript#65828](https://github.com/microsoft/TypeScript/pull/65828) (Open, `For Backlog Bug`)

**Fix declaration emit crash with computed unique symbol static**

*Fix declaration emit crashes for computed unique-symbol static accesses by correctly resolving and serializing cross-file key references.*

 * created by **Ya-hari**
 * (today) **typescript-automation[bot]** added labels `For Backlog Bug`, `For Backlog Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/65828#issuecomment-7445981394) **Ya-hari** said "@microsoft-github-policy-service agree"
 * [today](https://github.com/microsoft/TypeScript/pull/65828#issuecomment-7446146052) **Ya-hari** said "Closing this as a duplicate of #65827, which was opened just before this one. Sorry for the noise!"
 * (today) **Ya-hari** closed the issue

### [Issue microsoft/TypeScript#65829](https://github.com/microsoft/TypeScript/issues/65829) (Open, `Possible Improvement`)

**Native API: parsed default\-lib documents are evicted on last snapshot disposal, making every create/dispose cycle re\-parse the libs**

*Retain parsed default-library documents in the native API’s session cache after disposal to avoid costly re-parsing across create/dispose cycles.*

 * created by **demike**

### [Issue microsoft/TypeScript#65830](https://github.com/microsoft/TypeScript/issues/65830) (Open, `Domain: Performance`, `Possible Improvement`)

**Parse/bind efficiency: ~1/3 of native parser CPU is GC; symbol\-table and node\-list allocation hotspots \(with profiles\)**

*Profiled native parse/bind performance reveals GC, symbol-table allocations, and node-list growth as major costs, with optimization opportunities identified.*

 * created by **demike**
 * [later](https://github.com/microsoft/TypeScript/issues/65830#issuecomment-7456623578) **demike** provided two benchmarked parser hot-path fixes on a branch, describing no-op mark/rewind avoidance and childless-node dispatch skipping that improved declaration-heavy and expression-heavy workloads

### [PR microsoft/TypeScript#65831](https://github.com/microsoft/TypeScript/pull/65831) (Closed, `For Backlog Bug`)

**Fix \`tsc \-\-showConfig\` failing with TS18068 when tsconfig has contentMappers**

*Fix `tsc --showConfig` to ignore the content-mapper security diagnostic while preserving validation for all other errors and normal compilation.*

 * created by **mia03ther**
 * (later) **typescript-automation[bot]** added labels `For Uncommitted Bug`, `For Uncommitted Bug`

### [PR microsoft/TypeScript#65832](https://github.com/microsoft/TypeScript/pull/65832) (Open, `Domain: Performance`, `For Uncommitted Bug`)

**parser: remove no\-op work in modifier probes and parent fixup**

*Remove redundant parser state save/restore operations in modifier probes and parent fixup to improve parsing performance.*

 * created by **demike**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * **jakebailey** added label `Domain: Performance`
 * [later](https://github.com/microsoft/TypeScript/pull/65832#issuecomment-7458538512) **demike** agreed to the Contributor License Agreement

