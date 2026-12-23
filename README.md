# Hi, I'm Justas 👋

I build **test automation, developer tooling, and AI agent skills** — and I like fixing the tools everyone else relies on. You'll find my merged PRs in Playwright, Selenium, Appium, WebdriverIO, Vitest, axe-core, OpenAI's Codex tooling and other major projects, plus my own packages on npm and skills for AI coding agents. Lately I've been building tools that make flaky and slow test suites debuggable — leak bisection, semantic test selection, flaky-test ranking.

[![Support my work on Ko-fi](https://img.shields.io/badge/Support%20my%20work-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/justasmonkev)


---

## 🌍 Open Source Contributions

Merged pull requests in some of the biggest testing & tooling projects:

| Project | Contribution |
|---|---|
| [NVIDIA/AutoFA](https://github.com/NVIDIA/AutoFA) | 🐛 [Fixed a crash when adding up token counts](https://github.com/NVIDIA/AutoFA/pull/63) across two Claude passes. |
| [antithesishq/bombadil](https://github.com/antithesishq/bombadil) | ✨ [Added modifier keys to `PressKey`](https://github.com/antithesishq/bombadil/pull/456) so browser tests can exercise keyboard shortcuts. |
| [microsoft/playwright](https://github.com/microsoft/playwright) | ✨ [`toHaveCSS` pseudo-element support](https://github.com/microsoft/playwright/pull/40092) · 🐛 [Windows ZIP MIME type in trace viewer](https://github.com/microsoft/playwright/pull/38629) · 🎨 [dark-mode dropdown fix in UI mode](https://github.com/microsoft/playwright/pull/34186) |
| [appium/appium](https://github.com/appium/appium) | 🐛 [Clean up sessions when clients disconnect during session creation](https://github.com/appium/appium/pull/22733) |
| [openai/codex-security](https://github.com/openai/codex-security) | 🐛 [Include the personal account in bulk-scan discovery](https://github.com/openai/codex-security/pull/65) |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | ✨ [YAML source location (line:col) in prompt-reference errors](https://github.com/promptfoo/promptfoo/pull/9940) |
| [SeleniumHQ/selenium](https://github.com/SeleniumHQ/selenium) | ✨ [Relative locators from any locator, not just tag name](https://github.com/SeleniumHQ/selenium/pull/9273) |
| [webdriverio/expect-webdriverio](https://github.com/webdriverio/expect-webdriverio) | ✨ [Soft assertions feature (`expect.soft()`)](https://github.com/webdriverio/expect-webdriverio/pull/1836) · ✨ [`arrayContaining()` support in `toHaveText()`](https://github.com/webdriverio/expect-webdriverio/pull/2211) |
| [webdriverio/webdriverio](https://github.com/webdriverio/webdriverio) | 💥 [Remove deprecated config, globals, and reporter APIs for v10](https://github.com/webdriverio/webdriverio/pull/15697) · 🐛 [Restore component mock tests and fix browser-runner mocking for v10](https://github.com/webdriverio/webdriverio/pull/15840) · ✨ [Auto-include SoftAssertionService in the runner](https://github.com/webdriverio/webdriverio/pull/14546) |
| [vitest-dev/vitest](https://github.com/vitest-dev/vitest) | 🐛 [WebDriver Classic fallback in browser mode](https://github.com/vitest-dev/vitest/pull/9373) |
| [dequelabs/axe-core](https://github.com/dequelabs/axe-core) | 🐛 [Handle multiple `aria-errormessage` IDs](https://github.com/dequelabs/axe-core/pull/4973) |
| [dequelabs/axe-core-npm](https://github.com/dequelabs/axe-core-npm) | 🐛 [Fix TypeScript type resolution in package exports](https://github.com/dequelabs/axe-core-npm/pull/1261) |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | ✨ [Geolocation emulation tool](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/634) |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | ✨ [`plugins uninstall` CLI command](https://github.com/openclaw/openclaw/pull/6141) |
| [appium/skills](https://github.com/appium/skills) | ✨ [Appium troubleshooting skill](https://github.com/appium/skills/pull/13) |
| [mobile-next/mobilewright](https://github.com/mobile-next/mobilewright) | 🐛 [Don't swallow driver errors in `isVisible`](https://github.com/mobile-next/mobilewright/pull/138) |
| [ddalcu/mlx-serve](https://github.com/ddalcu/mlx-serve) | ✨ [Prevent Mac sleep during active inference and model loading](https://github.com/ddalcu/mlx-serve/pull/311) |

---

## 🤖 AI Skills & Agent Tooling

Skills and tools I've built for AI coding agents (Claude, MCP-compatible assistants):

| Project | What it does |
|---|---|
| [lazy-clean](https://github.com/JustasMonkev/lazy-clean) | Coding-agent skill package that pairs a minimal-code ruleset with an automatic TypeScript/JavaScript slop checker across supported agents |
| [flaky-test-scorer-ai-skill](https://github.com/JustasMonkev/flaky-test-scorer-ai-skill) | AI agent skill that scores and ranks flaky tests from CI pass/fail history, using version-aware entropy and flip-rate models (inspired by Apple's ICSE-SEIP 2020 flaky-test ranking paper) |
| [worked-example-teaching](https://github.com/JustasMonkev/worked-example-teaching) | Claude skill that teaches one technical concept end-to-end by grounding the explanation in your actual artifact (command, file, error, or config) and walking through a single complete worked example |
| [ai-reachability-snapshot](https://github.com/JustasMonkev/ai-reachability-snapshot) | Augments Playwright accessibility snapshots with reachability metadata so AI/MCP agents know which elements are *actually* interactable (`reachableSnapshot()`) — filters off-screen, covered, and hidden nodes |
| [mcp-accessibility-scanner](https://github.com/JustasMonkev/mcp-accessibility-scanner) | MCP server that lets AI assistants run WCAG accessibility audits on any page with Playwright + axe-core |
| [agent-maintenance-skills](https://github.com/JustasMonkev/agent-maintenance-skills) | Six reusable agent skills for maintenance work: doc auditing, skill grading, upstream monitoring, prior-art search, sharded security review, and verified dependency updates |
| [skills_setup](https://github.com/JustasMonkev/skills_setup) | Versioned export of my installed agent skills, split by tool (Claude & Codex) |

Plus a merged [Appium troubleshooting skill](https://github.com/appium/skills/pull/13) in [appium/skills](https://github.com/appium/skills).

---

## 📦 npm Packages

| Package | Downloads | About |
|---|---|---|
| [Playwright Trace AI](https://github.com/JustasMonkev/playwright-trace-ai) · [npm](https://www.npmjs.com/package/playwright-trace-ai) | ![npm](https://img.shields.io/npm/dm/playwright-trace-ai) | Analyzes a failed trace locally and ranks the clues, from failed assertions to network errors. You or your coding agent can read the report without uploading the trace. |
| [fast-re2](https://github.com/JustasMonkev/fast-re2) · [npm](https://www.npmjs.com/package/fast-re2) | ![npm](https://img.shields.io/npm/dm/fast-re2) | A plain JavaScript alternative to Node’s `re2` package. No native add-ons, build step, or dependencies. |
| [mcp-accessibility-scanner](https://www.npmjs.com/package/mcp-accessibility-scanner) | ![npm](https://img.shields.io/npm/dm/mcp-accessibility-scanner) | MCP server for automated accessibility scans with Playwright + axe-core |
| [appium-session-recorder](https://www.npmjs.com/package/appium-session-recorder) | ![npm](https://img.shields.io/npm/dm/appium-session-recorder) | Interactive Appium session recorder with a modern UI |
| [flaky-test-scorer](https://www.npmjs.com/package/flaky-test-scorer) | ![npm](https://img.shields.io/npm/dm/flaky-test-scorer) | Detects and ranks flaky tests from test-run history, with deterministic evidence and agent-ready JSON |
| [playwright-leak-finder](https://www.npmjs.com/package/playwright-leak-finder) | ![npm](https://img.shields.io/npm/dm/playwright-leak-finder) | Bisects a Playwright suite to find the test that leaks state into a later failure |
| [jm-playwright-args](https://www.npmjs.com/package/jm-playwright-args) | ![npm](https://img.shields.io/npm/dm/jm-playwright-args) | Pass custom CLI arguments into Playwright config and tests |
| [jm-wdio-failed-rerun-runner](https://www.npmjs.com/package/jm-wdio-failed-rerun-runner) | ![npm](https://img.shields.io/npm/dm/jm-wdio-failed-rerun-runner) | WebdriverIO runner that reruns only the tests that failed in the initial run |
| [jm-wdio-mocha-split-runner](https://www.npmjs.com/package/jm-wdio-mocha-split-runner) | ![npm](https://img.shields.io/npm/dm/jm-wdio-mocha-split-runner) | Experimental intra-spec parallel launcher for WebdriverIO |
| [i18n-string-check](https://www.npmjs.com/package/i18n-string-check) | ![npm](https://img.shields.io/npm/dm/i18n-string-check) | Fast CI checker for hardcoded i18n strings (written in Go) |
| [npx-vet](https://www.npmjs.com/package/npx-vet) | ![npm](https://img.shields.io/npm/dm/npx-vet) | Inspect an npm package's trust evidence before `npm exec`/`npx` runs it |
| [@justasmonkev/pkg-rust](https://www.npmjs.com/package/@justasmonkev/pkg-rust) | ![npm](https://img.shields.io/npm/dm/@justasmonkev/pkg-rust) | Rust port of `pkg` — bundle a Node.js project into a single executable |
| [jm-playwright-chrome-ui](https://www.npmjs.com/package/jm-playwright-chrome-ui) | ![npm](https://img.shields.io/npm/dm/jm-playwright-chrome-ui) | Chrome extension UI helpers for Playwright |
---

## 🚀 Featured Projects

- **[jm-playwright-har-test](https://github.com/JustasMonkev/jm-playwright-har-test)** — Record HAR files on failures or retries in Playwright Test and attach them to the report.
- **[mcp-accessibility-scanner](https://github.com/JustasMonkev/mcp-accessibility-scanner)** ⭐ — MCP server that lets AI assistants run WCAG accessibility audits on any webpage using Playwright and axe-core. My most popular package on npm.
- **[playwright-leak-finder](https://github.com/JustasMonkev/playwright-leak-finder)** ([npm](https://www.npmjs.com/package/playwright-leak-finder)) — Your test passes alone but fails in the suite. This bisects the tests that ran before it (*à la* `git bisect`) until only the state-leaking culprit is left.
- **[flaky-test-scorer](https://github.com/JustasMonkev/flaky-test-scorer)** ([npm](https://www.npmjs.com/package/flaky-test-scorer)) — Feed it your test-run history and it ranks which tests are actually flaky, scoring instability with deterministic evidence (no ML) and emitting agent-ready JSON. The CLI companion to my [flaky-test-scorer skill](https://github.com/JustasMonkev/flaky-test-scorer-ai-skill).
- **[semantic-test-matcher](https://github.com/JustasMonkev/semantic-test-matcher)** — `rbt` CLI that selects tests for code changes using TypeSafe's Jev API and structural signals, falls back to local heuristics without an API key, and can run the selected tests.
- **[npx-vet](https://github.com/JustasMonkev/npx-vet)** ([npm](https://www.npmjs.com/package/npx-vet)) — Vets an npm package's trust signals (provenance, signatures, maintainer & version history, download stats) before `npm exec`/`npx` runs it, and blocks high-risk packages unless explicitly overridden.
- **[@justasmonkev/pkg-rust](https://github.com/JustasMonkev/pkg-rust-port)** ([npm](https://www.npmjs.com/package/@justasmonkev/pkg-rust)) — A Rust port of `pkg` that compiles a Node.js project into a single self-contained executable, shipped with prebuilt macOS x64/arm64 native binaries.
- **[appium-session-recorder](https://github.com/JustasMonkev/appium-session-recorder)** — Record and replay Appium mobile testing sessions interactively.
- **[i18n-string-check](https://github.com/JustasMonkev/i18n-string-check)** — Go-powered CI tool that catches hardcoded strings in TypeScript/JavaScript codebases.

---

## 🛠️ Languages & Tools

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![WebdriverIO](https://img.shields.io/badge/WebdriverIO-EA5906?style=for-the-badge&logo=webdriverio&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-662D91?style=for-the-badge&logo=appium&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## 📊 GitHub Stats

[![Open PRs](https://img.shields.io/github/issues-search?query=is%3Apublic%20is%3Apr%20author%3AJustasMonkev%20is%3Aopen&label=Open%20PRs&color=1f883d)](https://github.com/search?q=is%3Apublic%20is%3Apr%20author%3AJustasMonkev%20is%3Aopen&type=pullrequests)
[![Merged PRs](https://img.shields.io/github/issues-search?query=is%3Apublic%20is%3Apr%20author%3AJustasMonkev%20is%3Amerged&label=Merged%20PRs&color=8250df)](https://github.com/search?q=is%3Apublic%20is%3Apr%20author%3AJustasMonkev%20is%3Amerged&type=pullrequests)

The cards below refresh daily. [Last card update](https://github.com/JustasMonkev/JustasMonkev/commits/main/stats/) · [Refresh history](https://github.com/JustasMonkev/JustasMonkev/actions/workflows/cool-readme.yml)

<!-- cool-readme:start -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="stats/summary-dark.svg">
    <img src="stats/summary-light.svg" width="400" alt="Public GitHub stats">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="stats/languages-dark.svg">
    <img src="stats/languages-light.svg" width="400" alt="Most used languages in public repositories">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="stats/contributions-dark.svg">
    <img src="stats/contributions-light.svg" width="400" alt="Notable public contributions">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="stats/weekly-dark.svg">
    <img src="stats/weekly-light.svg" width="400" alt="Publicly visible weekly activity">
  </picture>
</p>
<!-- cool-readme:end -->
