# Report for 2026-12-13 (Sunday, December 13th, 2026)

6 different users commented on 6 different issues.

## Activity Summary

### [PR microsoft/TypeScript#64821](https://github.com/microsoft/TypeScript/pull/64821) (Open, `For Backlog Bug`)

**Clear auto\-import specifier cache when module specifier preferences change**

*Clear the auto-import specifier cache whenever any module specifier preference changes, ensuring open files use updated import paths.*

 * [7 weeks ago](https://github.com/microsoft/TypeScript/pull/64821#issuecomment-6314482381) **lsh4711** mentioned having a follow-up fix ready to make the language server honor language-scoped settings and invalidate the per-file specifier cache, then asked whether to wait for this change or open a stacked PR
 * (7 weeks ago) **typescript-automation[bot]** added label `For Backlog Bug`, and removed label `For Uncommitted Bug`
 * [today](https://github.com/microsoft/TypeScript/pull/64821#issuecomment-7676528287) **lsh4711** mentioned @andrewbranch regarding the auto-import changes, indicated that earlier feedback had been addressed and the work was ready for review, and previewed a follow-up for language-specific settings in TS7
 * [today](https://github.com/microsoft/TypeScript/pull/64821#issuecomment-7678700969) **jakebailey** said "Why is that a followup to this?"
 * [today](https://github.com/microsoft/TypeScript/pull/64821#issuecomment-7684368889) **lsh4711** extended the PR's cache invalidation to per-file preferences by reusing `Equal` to clear cached module specifiers when TypeScript or JavaScript block preferences changed

### [PR microsoft/TypeScript#65873](https://github.com/microsoft/TypeScript/pull/65873) (Open, `For Uncommitted Bug`)

**feat: adds support for package maps**

*Add a TypeScript compiler option to resolve modules exclusively through Node.js package maps, supporting package-manager and Bazel workflows.*

 * [4 days ago](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7551680572) **typescript-automation[bot]** said "The TypeScript team hasn't accepted the linked issue #64827. If you can get it accepted, this PR will have a better chance of being reviewed."
 * [3 days ago](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7612884419) **iamricard** said "@microsoft-github-policy-service agree company="EngFlow Inc.""
 * [2 days ago](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7629669057) **jakebailey** said "This is already very little code (yay) but I'm actually a bit surprised it's all addition and not piggy backing off of the static resolution object we already have?"
 * [later](https://github.com/microsoft/TypeScript/pull/65873#issuecomment-7697390394) **iamricard** acknowledged the feedback about reusing the existing static resolution object and planned to investigate and rework the patch accordingly

### [Issue microsoft/TypeScript#65945](https://github.com/microsoft/TypeScript/issues/65945) (Open, **ahejlsberg**)

**Literal widened to \`string\` in generic inference when the contextual type comes from an inferred return type**

*TypeScript 7.1 regresses by widening string literals during generic inference when contextual types derive from inferred return types.*

 * created by **olance-mercateam**
 * [today](https://github.com/microsoft/TypeScript/issues/65945#issuecomment-7669910236) **Arjun2066** offered to investigate and contribute a fix, reproduced the TS2322 regression, confirmed that explicitly specifying the generic type avoided it, and proposed adding a regression test based on changes in #65617
 * **ahejlsberg** assigned to **ahejlsberg**

### [PR microsoft/TypeScript#65950](https://github.com/microsoft/TypeScript/pull/65950) (Open, `Author: Team`, `For Uncommitted Bug`, **ahejlsberg**)

**Fix reference order dependence in variance computation**

*Remove reference-order dependence in variance computation for types containing multiple circularities.*

 * [yesterday](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662928333) **typescript-automation[bot]** reported additional changes from the top 400 repositories suite, including build failures and TypeScript errors in paperclipai/paperclip
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662928988) **typescript-automation[bot]** reported top-400-repository suite results showing widespread build failures and specific TypeScript errors in vercel-labs/json-render
 * [yesterday](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7662929651) **typescript-automation[bot]** reported additional TypeScript changes and build failures found while running the top 400 repositories suite, including errors in vercel/ai
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7676272544) **ahejlsberg** said "@typescript-bot test it"
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7676273886) **typescript-automation[bot]** reported that automated test jobs had started and linked to their build results
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7676694211) **typescript-automation[bot]** reported that the DT tests found a branch-only TypeScript compile error in d3-selection at d3-selection-tests.ts:1510
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7676757291) **typescript-automation[bot]** reported that the user tests comparing the baseline and PR with tsc passed and everything looked good
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7676943817) **typescript-automation[bot]** reported that the requested performance run results were available and included baseline-to-PR comparison data
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7677712986) **typescript-automation[bot]** reported a changed `tsc` result in the top-400 repository comparison, highlighting a new `TS2322` error in compiler-explorer’s frontend tests
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7685421127) **ahejlsberg** confirmed that the new errors in the definitely typed `d3-selection` project and `compiler-explorer` looked correct, noting that `compiler-explorer` only reproduced the error with four checkers and that the PR made it consistent
 * [today](https://github.com/microsoft/TypeScript/pull/65950#issuecomment-7685610279) **jakebailey** said "Same errors my branch produces, I believe!"

### [Issue microsoft/TypeScript#65956](https://github.com/microsoft/TypeScript/issues/65956) (Open)

**TS 7: TS4057 reported nondeterministically for an unqualified type reference inside a module augmentation, unless \-\-singleThreaded**

*TypeScript 7 nondeterministically reports TS4057 for an unqualified type reference in module augmentations during parallel compilation, but not with --singleThreaded.*

 * created by **michaelhazan**

