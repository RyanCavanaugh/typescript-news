# Report for 2026-11-26 (Thursday, November 26th, 2026)

12 different users commented on 25 different issues.

## Activity Summary

### [Issue microsoft/TypeScript#63703](https://github.com/microsoft/TypeScript/issues/63703) (Open, `Planning`)

**TypeScript 7\.1 Iteration Plan**

*Outlines the TypeScript 7.1 release schedule and planned compiler, language, editor, library, and performance improvements.*

 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194195923) **vitaly-t** asked whether the project was ready yet
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7194824241) **bathan** expressed excitement about the upcoming release
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7195217877) **314systems** said "I think we've accidentally launched a DDoS (Distributed Denial of Shipping) attack on the TypeScript team."
 * [today](https://github.com/microsoft/TypeScript/issues/63703#issuecomment-7197592991) **jakebailey** said "We pushed the RC until Thanksgiving, please chill"

### [Issue microsoft/TypeScript#65662](https://github.com/microsoft/TypeScript/issues/65662) (Closed, `Not a Defect`)

**Regression in 7\.1 nightly: recursive types cause TS5115 error \(infinitely circular types\)**

*A TypeScript 7.1 nightly regression incorrectly reports TS5115 for valid recursive types that compiled without errors in 7.0.2.*

 * created by **fabon-f**
 * [2 days ago](https://github.com/microsoft/TypeScript/issues/65662#issuecomment-7144729806) **ahejlsberg** said "This is a known difference and an intended error. See my comment here which includes a proposed fix for that library. "
 * **ahejlsberg** added label `Not a Defect`
 * [today](https://github.com/microsoft/TypeScript/issues/65662#issuecomment-7207056307) **github-actions[bot]** said "This issue has been marked as "Not a Defect" and has seen no recent activity. It has been automatically closed for house-keeping purposes."
 * (today) **github-actions[bot]** closed the issue

### [Issue microsoft/TypeScript#65682](https://github.com/microsoft/TypeScript/issues/65682) (Closed)

**Regression from 6\.0: CommonJS emit throws \`ReferenceError\` for \`x\+\+\` / \`x\-\-\` on an \`export let\` that also has an alias export**

*CommonJS output regressed in TypeScript 7.0 by emitting undefined local references for postfix updates on aliased exports, causing runtime ReferenceErrors.*

 * created by **ktfth**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65695](https://github.com/microsoft/TypeScript/issues/65695) (Closed)

**Regression from 6\.0: CommonJS emit leaves imported and exported names unrewritten in the binding of a top\-level \`catch\` clause \(\`ReferenceError\`\)**

*CommonJS emit regressed in TypeScript 7.x by failing to rewrite imported or exported names in top-level catch-clause bindings, causing runtime ReferenceErrors.*

 * created by **ktfth**
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65697](https://github.com/microsoft/TypeScript/issues/65697) (Closed, `Bug`, `Domain: Content Mappers`, **andrewbranch**)

**Content mapper: Relative import does not fall back to type definition file when original file not in \`include\` array**

*Relative imports of mapped files outside the content mapper’s include paths fail to resolve adjacent type definitions in node_modules.*

 * created by **dummdidumm**

### [Issue microsoft/TypeScript#65698](https://github.com/microsoft/TypeScript/issues/65698) (Closed, `Won't Fix`)

**createSourceFile never returns on the unterminated JSDoc comment \`/\*\*x\-cr\` \(JSDocParsingMode\.ParseAll\)**

*Fix createSourceFile hanging indefinitely when ParseAll processes specific unterminated JSDoc comments ending in `/**x-cr`.*

 * created by **evdama**

### [PR microsoft/TypeScript#65699](https://github.com/microsoft/TypeScript/pull/65699) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**Fix language service crash on super type arguments before a template literal**

*Fix a language service crash when querying references or highlights for type parameters in `super<T>` followed by a template literal.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**

### [Issue microsoft/TypeScript#65700](https://github.com/microsoft/TypeScript/issues/65700) (Closed, `Bug`, **RyanCavanaugh**, **Copilot**)

**\`tsc \-\-showConfig\` exits 0 and prints a config when tsconfig\.json has option errors \(6\.0 reported them\)**

*TypeScript 7.0.2 incorrectly lets `tsc --showConfig` succeed and emit partial configuration when tsconfig.json contains invalid options or extends paths.*

 * created by **CarlAllenn**

### [PR microsoft/TypeScript#65701](https://github.com/microsoft/TypeScript/pull/65701) (Closed, `For Uncommitted Bug`)

**fix\(65682\): preserve export bindings in commonjs postfix updates**

*Preserve export bindings when applying postfix updates in CommonJS modules.*

 * created by **a-tarasyuk**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **jakebailey** closed the issue

### [PR microsoft/TypeScript#65702](https://github.com/microsoft/TypeScript/pull/65702) (Closed, `For Uncommitted Bug`)

**fix\(65695\): rewrite references in commonjs catch bindings**

*Fix rewriting of references within CommonJS catch bindings.*

 * created by **a-tarasyuk**
 * **typescript-automation[bot]** added label `For Uncommitted Bug`
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65703](https://github.com/microsoft/TypeScript/issues/65703) (Closed, `Bug`, **ahejlsberg**, **Copilot**)

**TS 7 folds \`\(2 \*\* 63\) \*\* 3\` in an enum to a negative value**

*TypeScript 7 incorrectly folds enum expressions involving odd powers of 2^63 to negative values instead of JavaScript’s positive results.*

 * created by **pedroteixeira**

### [PR microsoft/TypeScript#65704](https://github.com/microsoft/TypeScript/pull/65704) (Closed, `Author: Team`, `For Uncommitted Bug`, **jakebailey**)

**\[experiment\] edge\-local relation depth cutoffs**

*Experiment to test depth cutoffs for edge-local relations.*

 * created by **jakebailey**
 * (today) **typescript-automation[bot]** added labels `Author: Team`, `For Uncommitted Bug`, and assigned to **jakebailey**
 * [today](https://github.com/microsoft/TypeScript/pull/65704#issuecomment-7204360491) **jakebailey** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65704#issuecomment-7204362374) **typescript-automation[bot]** reported that the requested TypeScript test jobs had started and provided links to their build results
 * [today](https://github.com/microsoft/TypeScript/pull/65704#issuecomment-7205003014) **typescript-automation[bot]** provided the requested performance run results comparing the baseline and PR, including compiler metrics and memory usage changes
 * [today](https://github.com/microsoft/TypeScript/pull/65704#issuecomment-7205910317) **typescript-automation[bot]** reported that the DT tests produced a branch-only TypeScript compile error in d3-selection at the specified test line
 * (today) **jakebailey** closed the issue

### [Issue microsoft/TypeScript#65705](https://github.com/microsoft/TypeScript/issues/65705) (Open, `Bug`)

**Regression from 6\.0: at ES2015/ES2016, \`super\[k\]\` in a nested async arrow returns the accessor object when the async method writes to \`super\` later**

*TypeScript 7 regresses ES2015/ES2016 transpilation of nested async-arrow `super` property access, returning accessor objects or throwing instead of invoking inherited members.*

 * created by **ktfth**

### [Issue microsoft/TypeScript#65706](https://github.com/microsoft/TypeScript/issues/65706) (Open, `Needs Investigation`, **andrewbranch**)

**Content mappers: the editor reports TS6307 for a supplemental output of a file in a referenced project**

*Content mappers incorrectly trigger TS6307 for supplemental outputs from files in referenced projects, causing type-aware linting results to disappear.*

 * created by **magurotuna**

### [Issue microsoft/TypeScript#65707](https://github.com/microsoft/TypeScript/issues/65707) (Open, `Needs Investigation`, **andrewbranch**)

**Content mappers: \`tsc \-p\` reports TS6307 for a mapped file of a referenced project, but \`tsc \-b\` does not**

*`tsc -p` incorrectly reports TS6307 for content-mapped files in referenced composite projects, while `tsc -b` succeeds.*

 * created by **magurotuna**

### [Issue microsoft/TypeScript#65708](https://github.com/microsoft/TypeScript/issues/65708) (Closed, `Not a Defect`)

**Duplicated \`undefined\` in hover**

*TypeScript hover output duplicates `undefined` in optional properties processed through mapped types when `exactOptionalPropertyTypes` is enabled.*

 * created by **cieplypolar**

### [Issue microsoft/TypeScript#65709](https://github.com/microsoft/TypeScript/issues/65709) (Closed, `Working as Intended`)

**Regression in TypeScript 7: generic inference for a Ref/tuple intersection**

*TypeScript 7 regresses generic inference for Ref/tuple intersections, inferring from tuple elements instead of the Ref type and rejecting valid calls.*

 * created by **piyota6**

