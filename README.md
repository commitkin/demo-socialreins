# SocialReins scheduling tests with jsdom

[Commitkin](https://www.commitkin.com) runs downstream tests against a library pull request. This historical replay for jsdom and SocialReins maintainers uses the original [SocialReins test](https://github.com/socialreins/socialreins/blob/7cc88ef126926f94068e6b83944b540d037816bb/tests/unit/best-times.test.tsx), its imported sources, TypeScript and Vitest configuration, and license. The test mocks analytics and requires no live services.

Run `npm ci` and `npm test -- tests/unit/best-times.test.tsx` with Node 24.24.0 and npm 11.21.3. Commitkin prepares the npm cache and installs the [jsdom demo](https://github.com/commitkin/demo-jsdom-matchmedia) tarball offline in place of the locked jsdom 31.0.1. A separate setup probe prints the installed module, viewport and runtime versions.

The original lock installs ESLint 10.16.0 alongside three plugins that require earlier ESLint versions. To keep npm’s dependency validation working, this test fixture omits only the direct lint configuration dependency `eslint-config-next` and prunes its unused dependency tree. All 370 retained package entries match the original lock. The test file and runtime sources are unchanged. See [SocialReins PR 534](https://github.com/socialreins/socialreins/pull/534) for the historical test fix.
