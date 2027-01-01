# Awesome AI Testing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Lint](https://github.com/tugkanboz/awesome-ai-testing/actions/workflows/lint.yml/badge.svg)](https://github.com/tugkanboz/awesome-ai-testing/actions/workflows/lint.yml)

> A curated list of AI-powered testing tools, frameworks, and resources for QA engineers.

AI is reshaping software testing. This list collects tools, platforms, and resources that use AI or LLMs to generate tests, heal broken locators, triage failures, write assertions in natural language, and more. Both open source and commercial offerings are included, marked with badges so you can filter by what fits your stack.

## Contents

- [Legend](#legend)
- [Test Generation](#test-generation)
- [MCP-Based Testing](#mcp-based-testing)
- [Self-Healing Test Frameworks](#self-healing-test-frameworks)
- [AI-Powered E2E Platforms](#ai-powered-e2e-platforms)
- [Mobile AI Testing](#mobile-ai-testing)
- [Visual AI Testing](#visual-ai-testing)
- [Natural Language Test Authoring](#natural-language-test-authoring)
- [LLM-as-Judge Evaluation](#llm-as-judge-evaluation)
- [Test Analytics and Triage](#test-analytics-and-triage)
- [Code Coverage with AI](#code-coverage-with-ai)
- [AI Test Data Generation](#ai-test-data-generation)
- [Mock and Service Virtualization](#mock-and-service-virtualization)
- [Performance Testing with AI](#performance-testing-with-ai)
- [AI for Accessibility Testing](#ai-for-accessibility-testing)
- [API Testing with AI](#api-testing-with-ai)
- [LLM and AI System Testing](#llm-and-ai-system-testing)
- [Browser Automation for AI Agents](#browser-automation-for-ai-agents)
- [Articles and Talks](#articles-and-talks)
- [Courses and Tutorials](#courses-and-tutorials)
- [Newsletters and Communities](#newsletters-and-communities)
- [Benchmarks and Datasets](#benchmarks-and-datasets)
- [Related Awesome Lists](#related-awesome-lists)

## Legend

- 🆓 Open source
- 💰 Commercial
- 🆓💰 Open core (free tier or open source with paid features)

## Test Generation

Tools that generate test cases from code, requirements, or user behavior using AI.

- [Qodo-Cover](https://github.com/qodo-ai/qodo-cover) 🆓 - AI-powered tool for automated test generation and code coverage enhancement.
- [EvoMaster](https://github.com/WebFuzzing/EvoMaster) 🆓 - First open source AI tool that automatically generates test cases via evolutionary algorithms for REST, GraphQL, and RPC APIs.
- [EvoSuite](https://github.com/EvoSuite/evosuite) 🆓 - Generates JUnit tests using evolutionary and genetic search-based algorithms for Java.
- [Pynguin](https://github.com/se2p/pynguin) 🆓 - Automated unit test generation for Python via evolutionary algorithms, from Saarland University.
- [wardenIQ](https://github.com/adlerqa/wardeniq) 🆓 - Generates tests from requirements and design documents and maps each case to supporting code. Self-hosted, MIT, works with local or hosted models.
- [Symflower](https://symflower.com/) 💰 - Commercial tool that combines symbolic execution, static analysis, and LLMs to generate unit tests for Java, Go, and Kotlin. Free CLI available with limitations.
- [CodiumAI / Qodo](https://www.qodo.ai/) 💰 - AI assistant generating meaningful tests from code context.
- [Diffblue Cover](https://www.diffblue.com/) 💰 - Autonomous Java unit test writer using reinforcement learning.
- [GitHub Copilot](https://github.com/features/copilot) 💰 - AI pair programmer that generates test code in Playwright, Cypress, Selenium across editors.
- [Cursor](https://cursor.com/) 💰 - AI-first code editor with strong test generation capabilities for major frameworks.
- [Claude Code](https://claude.com/product/claude-code) 💰 - Anthropic's terminal-based agentic coding assistant, useful for test suite generation and refactoring.
- [Apex verify](https://github.com/apex-engine-dev/apex-verify) 🆓 - Generates tests from the task description without seeing the patch, keeps only tests that fail on the old code, and reports whether an AI agent's change is ready, not ready or unknown, with evidence.

## MCP-Based Testing

Tools and servers that use the Model Context Protocol to give AI agents browser control and testing capabilities.

- [Playwright MCP](https://github.com/microsoft/playwright-mcp) 🆓 - Official Playwright MCP server giving AI agents full browser control through structured accessibility snapshots.
- [Playwright CLI](https://github.com/microsoft/playwright-cli) 🆓 - Token-efficient CLI for coding agents like Claude Code and GitHub Copilot, with installable skills.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) 🆓 - Official MCP server from the Chrome DevTools team, with 26 tools for browser automation, debugging, and performance analysis.
- [ExecuteAutomation Playwright MCP](https://github.com/executeautomation/mcp-playwright) 🆓 - Community Playwright MCP server with API testing support and 143 device emulation profiles.
- [BrowserTools MCP](https://github.com/AgentDeskAI/browser-tools-mcp) 🆓 - Browser monitoring and console log access for AI agents via Chrome extension.
- [Browser MCP](https://github.com/browsermcp/mcp) 🆓 - Popular MCP server that automates the user's own local browser, preserving logged-in sessions and avoiding bot detection. Note: limited maintenance activity since mid-2025 but widely used (6.5k+ stars).
- [Podium MCP](https://github.com/hoainho/podium-mcp) 🆓 - MCP server purpose-built for mobile app testing on Android/iOS simulators using Maestro, with deep Redux state inspection and CI pipeline integration.
- [prufa-mcp](https://github.com/prufa-dev/prufa-mcp) 🆓💰 - Open-source (Apache-2.0) MCP server connected to Prufa's hosted audit backend; an AI agent runs a QA audit of a web app (analytics, broken flows, security headers, accessibility) and gets back machine-verified findings. First audit is free; further audits and features require a paid plan.
- [qmax-mcp](https://github.com/Quality-Max/qmax-mcp) 🆓 - MCP server and CLI that gives coding agents independent QA evidence before declaring a web change done: scans a URL for console errors, broken links, accessibility, Core Web Vitals, SEO, and security headers, then generates and runs a deterministic Playwright repro behind a human-approval gate.
- [TestChimp](https://testchimp.io/) 💰 - QA platform with an MCP server and CLI (@testchimp/cli) that lets coding agents read and update test scenarios, coverage and API operation data, with plans and Playwright tests kept in your Git repo.
- [Kerno](https://kerno.io) 🆓💰 - Continuous verification for AI-written code. Verifies every AI change inside the coding agent session, using your team's tests, security scans and policies, and records signed proof of what each change passed.
- [TestingBot MCP Server](https://github.com/testingbot/mcp-server) 🆓💰 - Official MCP server for TestingBot's cloud of real browsers and real iOS/Android devices; agents drive a remote browser or device step by step, run Selenium, Playwright, Appium and Maestro tests, test localhost through a tunnel, and diagnose failed tests and builds.
- [DVERA](https://github.com/SuresoftTechnologies/dvera-plugin) 🆓💰 - MIT-licensed MCP server for generating and running C/C++ unit and integration tests with a licensed Suresoft CT installation.
- [Mobilebox](https://github.com/mobilebox-dev/mobilebox) 🆓💰 - Coding agents connect to a hosted MCP server to start a cloud Android phone or an iPhone or iPad simulator and install the app under test.
- [TestMu Embody](https://www.testmuai.com/embody/) 🆓💰 - Hosted MCP server that leases real iPhones, real Android phones, Android emulators, iOS simulators, Macs and Linux desktops to AI agents by the minute, so an agent can install a build, drive the app from screenshots and the UI tree, and read device logs.
- [ChronoVM MCP](https://chronovm.com/docs/mcp) 🆓💰 - Hosted Streamable HTTP MCP server (`https://chronovm.com/mcp`) giving AI coding and QA agents hardware-isolated bare-metal Linux 6.12 KVM microVM sandboxes (~12.5 ms TTI, live CoW forks, 3-way Merkle merges, elastic 1–32 vCPU scaling) to run parallel test suites, Playwright browser checks, and integration verifications safely.

## Self-Healing Test Frameworks

Tools that automatically repair broken test locators and adapt to UI changes.

- [Healenium](https://github.com/healenium/healenium) 🆓 - Self-healing library for Selenium, Appium, and Playwright. Replaces broken selectors at runtime.
- [CodeceptJS](https://github.com/codeceptjs/CodeceptJS) 🆓 - End-to-end testing framework with built-in AI heal plugin that uses OpenAI, Anthropic, or local models to repair failing steps and propose locator fixes.
- [optics-framework](https://github.com/mozarkai/optics-framework) 🆓 - Open-source test automation for mobile, web and Smart TV with a locator fallback ladder across XPath, text, OCR and image strategies, plus optional LLM-driven self-healing that recovers failed steps through the same keyword API.
- [mendwright](https://github.com/saadbuilt/mendwright) 🆓 - Self-healing selectors for Playwright and Selenium in Python, and Playwright Test in TypeScript, that try a saved element fingerprint first, then an LLM (your provider or its own 1 GB local model through Ollama), and check every repair on the live page before saving it.
- [Testim](https://www.testim.io/) 💰 - Pioneer of self-healing tests with AI-driven smart locators.
- [Functionize](https://www.functionize.com/) 💰 - AI-powered tests that adapt without selectors.
- [TestSigma](https://testsigma.com/) 💰 - AI-driven low-code platform with self-healing across web, mobile, and API.
- [Tricentis Tosca](https://www.tricentis.com/products/automate-continuous-testing-tosca) 💰 - Enterprise platform with Vision AI for resilient automation.
- [Perfecto](https://www.perforce.com/products/perfecto) 💰 - Cloud testing platform with self-healing locators.

## AI-Powered E2E Platforms

End-to-end testing platforms with AI at the core.

- [TestZeus Hercules](https://github.com/test-zeus-ai/testzeus-hercules) 🆓 - World's first open-source testing agent for UI, API, security, accessibility, and visual validations, no code required.
- [agent-qa](https://github.com/vostride/agent-qa) 🆓 - Self-improving QA agent for natural-language web and mobile tests with run memory, UI-change adaptation, and regression detection.
- [Agentic Test Explorer](https://github.com/srbarrios/agentic-test-explorer) 🆓 - LangGraph multi-agent framework for exploratory testing of any web app, where persona agents drive Playwright through a deterministic engine that records every action and turns each bug into a reproducible Playwright spec.
- [Endtest](https://endtest.io) 💰 - Agentic AI test automation platform for web and mobile apps, featuring autonomous test generation, natural language authoring, self-healing, and cloud execution.
- [Mabl](https://www.mabl.com/) 💰 - Low-code platform with auto-healing and ML-based test maintenance.
- [Meticulous](https://www.meticulous.ai/) 💰 - Records real user sessions and generates regression tests automatically.
- [QA.tech](https://qa.tech/) 💰 - AI testing agent that verifies every pull request with exploratory and end-to-end tests across web, mobile, and APIs, before or after merge.
- [Momentic](https://momentic.ai/) 💰 - AI-native end-to-end testing platform that writes, runs, and maintains web and mobile tests automatically using natural language.
- [Agentiqa](https://agentiqa.com/) 💰 - Runs browser tasks from plain-language instructions and compares results with the previous release.
- [Autify](https://autify.com/) 💰 - No-code end-to-end testing platform with AI-driven maintenance.
- [Reflect](https://smartbear.com/product/reflect/) 💰 - No-code regression testing with AI-assisted authoring.
- [QA Wolf](https://www.qawolf.com/) 💰 - AI-powered QA-as-a-service generating Playwright tests at scale.
- [QualityMax](https://qualitymax.io/) 💰 - Independent AI QA platform that generates, executes, and gates tests across web, mobile, API, performance, and security, with self-healing automation.
- [Bug0](https://bug0.com/) 💰 - Agentic testing platform built on the Planner, Generator, Healer pattern with MCP integration.
- [Checksum](https://checksum.ai/) 💰 - Generates Playwright and Cypress tests from real user sessions.
- [Rainforest QA](https://www.rainforestqa.com/) 💰 - No-code testing platform with AI-driven test generation.
- [BrowserStack Low Code Automation](https://www.browserstack.com/low-code-automation) 💰 - AI-powered low-code platform with self-healing agents, NL test authoring, and real device cloud execution.
- [KaneAI](https://www.testmuai.com/kane-ai/) 💰 - GenAI-native test agent for authoring, executing, and maintaining tests using natural language.
- [Virtuoso QA](https://www.virtuosoqa.com/) 💰 - NLP-based codeless E2E platform with self-healing and visual testing.
- [Katalon Studio](https://katalon.com/) 🆓💰 - Test automation platform with AI features including TrueTest and Visual Testing.
- [Testorim](https://testorim.com/) 💰 - Describe a web test in plain English and an AI agent plans the steps, runs them in a real Chromium browser, and reports what happened with video, a Playwright trace, and an accessibility scan.
- [Kane CLI](https://github.com/LambdaTest/kane-cli) 🆓💰 - Testing agent and assurance layer for coding agents that turns a PRD, ticket or spec into acceptance criteria and tests, runs them on the real web or mobile app, and reports which requirements a run has proven, with step-by-step evidence.
- [e2e](https://github.com/tester-army/e2e) 🆓 - End-to-end testing framework for web and mobile apps that combines natural-language agent steps with locator assertions and replays verified actions without model calls.
- [Thunders](https://www.thunders.ai/) 💰 - AI test agents that build, run, and maintain end-to-end tests from plain-language descriptions across web, mobile, API, and desktop, with self-healing at runtime and SaaS, hybrid, or self-hosted deployment.
- [TestSprite](https://www.testsprite.com/) 🆓💰 - AI testing agent that runs end-to-end and API tests against your live app in the cloud and reports failures back to coding agents through its open-source CLI.
- [Dr. Canary](https://www.drcanary.com/capabilities/ai-qa-testing/) 💰 - QA agent that uses your live product in a browser as someone new, with no script, and reports each finding with a screenshot of what it saw.
- [defectly.ai](https://defectly.ai) 🆓💰 - AI testing service for staging and pull request preview deployments: commit checks and reproducible bug reports (steps, screenshot) filed as GitHub issues.

## Mobile AI Testing

AI-powered tools specifically for mobile app testing.

- [Smart-AI-Bot](https://github.com/rejigtian/Smart-AI-Bot) 🆓 - AI-agent platform that runs plain-language UI test cases on real Android devices with visual step-replay reports and self-learning guardrails.
- [Maestro](https://github.com/mobile-dev-inc/maestro) 🆓💰 - YAML-based mobile UI automation that reads accessibility tree, no XPath needed.
- [Appium](https://appium.io/) 🆓 - Industry standard mobile automation, with AI plugins for self-healing.
- [appium-manina-plugin](https://github.com/Manina-AI/appium-manina-plugin) 🆓💰 - Appium plugin that finds iOS and Android elements from a plain-language description using a vision model, for screens without stable IDs or an element tree.
- [Sofy](https://sofy.ai/) 💰 - No-code AI mobile testing platform.
- [Kobiton](https://kobiton.com/) 💰 - Mobile device cloud with AI-driven scriptless automation.
- [HeadSpin](https://www.headspin.io/) 💰 - Mobile testing platform with AI-driven performance insights.
- [testRigor](https://testrigor.com/) 💰 - Plain English test authoring across web, mobile, and API with AI-driven element identification.
- [Revyl](https://revyl.com) 🆓💰 - AI end-to-end tests in natural language on cloud iOS simulators and Android emulators, with a CLI and a hosted MCP server that coding agents use to run and verify apps.
- [Emuly](https://github.com/codewarnab/emuly) 🆓 - Open-source Android emulators that run against your GitHub Codespaces quota, which AI coding agents drive over an HTTP API, CLI and agent skill to install APKs, tap, read the screen and stream video while they test apps.
- [VibeView](https://vibeview.io) 🆓💰 - Plain-English tests and AI exploration on cloud iOS simulators, Android emulators, Apple TV and Android TV, and real Roku, Samsung and LG TVs. Coding agents use it through an MCP server and CLI.

## Visual AI Testing

Visual regression and UI verification powered by AI.

- [Loki](https://github.com/oblador/loki) 🆓 - Visual regression testing for Storybook.
- [Argos](https://github.com/argos-ci/argos) 🆓💰 - Open source visual testing for engineering teams.
- [BackstopJS](https://github.com/garris/BackstopJS) 🆓 - Visual regression testing for responsive web UIs.
- [Pixelmatch](https://github.com/mapbox/pixelmatch) 🆓 - Pixel-level image comparison library.
- [Reg-Suit](https://github.com/reg-viz/reg-suit) 🆓 - Visual regression testing workflow with publish/notify integrations for CI.
- [Applitools Eyes](https://applitools.com/) 💰 - Visual AI platform with cross-browser and cross-device verification.
- [Percy](https://percy.io/) 💰 - Visual review and regression testing, part of BrowserStack.
- [Chromatic](https://www.chromatic.com/) 💰 - Visual and interaction tests for Storybook.
- [Happo](https://happo.io/) 💰 - Cross-browser screenshot testing with Playwright, Cypress, and Storybook integrations.

## Natural Language Test Authoring

Write tests using plain English (or other natural languages).

- [Shortest](https://github.com/antiwork/shortest) 🆓 - QA via natural language AI tests, built on Playwright.
- [Magnitude](https://github.com/magnitudedev/magnitude) 🆓 - AI-native, vision-first testing framework that lets you write E2E tests in plain language.
- [Auto Playwright](https://github.com/lucgagan/auto-playwright) 🆓 - Run Playwright tests with AI through plain text prompts.
- [Passmark](https://github.com/bug0inc/passmark) 🆓 - Open-source AI regression testing framework on Playwright with intelligent caching, auto-healing, and multi-model verification.
- [Midscene.js](https://github.com/web-infra-dev/midscene) 🆓 - AI-driven UI automation with natural language commands.
- [Tusk](https://www.usetusk.ai/) 💰 - AI agent that auto-generates and runs tests for pull requests.

## LLM-as-Judge Evaluation

Use LLMs to evaluate test outputs, assertions, and quality.

- [Promptfoo](https://github.com/promptfoo/promptfoo) 🆓💰 - Test framework with LLM-as-judge for prompts, models, and RAG pipelines.
- [DeepEval](https://github.com/confident-ai/deepeval) 🆓💰 - Pytest-like LLM evaluation framework with built-in judge metrics.
- [Ragas](https://github.com/vibrantlabsai/ragas) 🆓 - Evaluation framework for RAG pipelines using LLM judges.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) 🆓 - LLM evaluation framework from the UK AI Safety Institute.
- [Coder Eval](https://github.com/UiPath/coder_eval) 🆓 - Framework for testing AI coding agents (Claude Code, Codex, Gemini) and their skills by running them in a sandbox against declarative YAML tasks. Grades the resulting files and commands with weighted criteria, LLM- and agent-judged rubrics, and skill-activation precision/recall gates, then fails CI on regressions.
- [TruLens](https://github.com/truera/trulens) 🆓 - Evaluation framework for LLM apps with feedback functions and tracing.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) 🆓 - Open-source LLM observability and evaluation.
- [Weights & Biases Weave](https://github.com/wandb/weave) 🆓💰 - Weights & Biases toolkit for tracing, debugging, and evaluating generative AI applications with built-in LLM-as-judge metrics and dataset management.
- [OpenAI Evals](https://github.com/openai/evals) 🆓 - Framework for evaluating LLMs and an open-source registry of benchmarks from OpenAI. No longer actively maintained for new evals, but still widely used as a reference.
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) 🆓 - EleutherAI's framework for few-shot evaluation of language models, backing the Hugging Face Open LLM Leaderboard.
- [Langfuse](https://github.com/langfuse/langfuse) 🆓💰 - Open source LLM observability, tracing, and evaluation platform.
- [Helicone](https://github.com/Helicone/helicone) 🆓💰 - Open source LLM observability and prompt evaluation platform.
- [Opik](https://github.com/comet-ml/opik) 🆓💰 - Open-source LLM evaluation and observability platform with automated tracing, LLM-as-judge metrics, and pytest integration for CI pipelines.
- [LangWatch](https://github.com/langwatch/langwatch) 🆓💰 - Open-source LLM evaluation and AI agent testing platform combining end-to-end scenario simulation, observability, and prompt management in a single unified loop.
- [Evidently](https://github.com/evidentlyai/evidently) 🆓💰 - Open-source Python library for evaluating, testing, and monitoring ML and LLM systems with 100+ built-in metrics for data quality, drift detection, and LLM output quality.
- [LangSmith](https://www.langchain.com/langsmith) 💰 - LangChain's platform for testing and monitoring LLM apps.
- [Braintrust](https://www.braintrust.dev/) 💰 - LLM eval platform with experiments, datasets, and observability.
- [Agnost AI](https://agnost.ai/) 🆓💰 - Production monitoring for AI agents: an LLM judge checks every live conversation against plain-English rules and alerts on matches in Slack, email or webhooks.
- [Patronus AI](https://www.patronus.ai/) 💰 - Automated evaluation and security testing for LLMs.
- [Respan](https://www.respan.ai/ai-gateway) 🆓💰 - LLM observability, evaluation, and prompt management platform with a multi-provider gateway.
- [EvalShift](https://github.com/evalshift/evalshift-cli) 🆓💰 - Regression testing for LLM model changes that replays the same test cases on two models and scores the outputs with LLM-as-judge, semantic and tool-call evaluators.
- [judgeproof](https://github.com/woqsi/judgeproof) 🆓 - CLI that checks LLM judges against human labels and verifies they received the agent's tool calls, with CI exit codes.
- [traceroot](https://github.com/traceroot-ai/traceroot) 🆓💰 - Open-source observability platform for AI agents that runs LLM-judge detectors on sampled production traces and offline evals with code or LLM scorers.
- [Evalkeeper](https://github.com/seanhudson/evalkeeper) 🆓 - TypeScript eval harness that compares models on a person-confirmed answer key by accuracy, must-pass misses, speed and cost, with a weekly drift check.

## Test Analytics and Triage

AI for failure analysis, flaky test detection, and reporting.

- [agenttrace](https://github.com/luoyuctl/agenttrace) 🆓 - Local-first TUI and CLI for evaluating AI coding agent sessions with cost, token, latency, and failure regression gates.
- [ReportPortal](https://github.com/reportportal/reportportal) 🆓💰 - Open source results management with ML-based failure clustering.
- [Allure TestOps](https://qameta.io/) 💰 - Test management with AI-driven analytics and flaky detection.
- [Sealights](https://www.tricentis.com/products/quality-intelligence-sealights) 💰 - Quality intelligence platform using ML for test gap analysis.
- [Trunk Flaky Tests](https://trunk.io/flaky-tests) 💰 - ML-based flaky test detection and quarantine.
- [Datadog CI Visibility](https://www.datadoghq.com/product/ci-cd-monitoring/) 💰 - Test analytics with flaky test detection across CI pipelines.
- [CloudBees Smart Tests](https://www.cloudbees.com/capabilities/cloudbees-smart-tests) 💰 - Formerly Launchable. ML-driven predictive test selection and flaky test detection.
- [BuildPulse](https://buildpulse.io/) 💰 - Flaky test detection and analytics platform.
- [flaky-test-detector](https://github.com/sametcelikbicak/flaky-test-detector) 🆓 - AI agent skill that detects, analyzes, and eliminates flaky tests across any test runner. Compatible with opencode, Claude Code, Cursor, Windsurf, and GitHub Copilot.

## Code Coverage with AI

Tools that use AI to fill coverage gaps and prioritize testing efforts.

- [Mutahunter](https://github.com/codeintegrity-ai/mutahunter) 🆓 - LLM-based mutation testing for stronger test suites.
- [Stryker Mutator](https://github.com/stryker-mutator/stryker-js) 🆓 - Mutation testing framework that pairs well with AI test generators.
- [coverage-guard](https://github.com/sametcelikbicak/coverage-guard) 🆓 - AI agent skill that enforces 100% test coverage for any JavaScript/TypeScript project. Works with Vitest, Jest, react-scripts, and more. Compatible with opencode, Claude Code, Cursor, Windsurf, and GitHub Copilot.
- [Supercov](https://github.com/supercorp-ai/supercov) 🆓💰 - Asks an AI model, test by test, which executed statements each test would catch if they changed, beside free per-test coverage and mutation testing in eight languages.

## AI Test Data Generation

Tools that use AI to generate realistic test data, fixtures, and edge cases.

- [Faker.js](https://github.com/faker-js/faker) 🆓 - Standard fake data library, often paired with AI for context-aware data.
- [Datafaker](https://github.com/datafaker-net/datafaker) 🆓 - Java/Kotlin port of Faker for realistic fake data generation in JVM-based test suites.
- [Mockaroo](https://www.mockaroo.com/) 🆓💰 - Realistic test data generation with AI-suggested schemas.
- [Synthesized](https://www.synthesized.io/) 💰 - AI-driven synthetic data platform for testing.
- [Tonic.ai](https://www.tonic.ai/) 💰 - Generate realistic safe test data from production using AI.

## Mock and Service Virtualization

Tools for mocking external services, LLM APIs, and dependencies in AI testing pipelines.

- [Mountebank](https://github.com/mountebank-testing/mountebank) 🆓 - Mature open source service virtualization for HTTP, HTTPS, TCP, and SMTP protocols. Supports stubbing, mock verification, and record-playback.
- [WireMock](https://github.com/wiremock/wiremock) 🆓💰 - Industry standard HTTP mocking with 7.1k stars and a native MCP server in the cloud version for AI coding assistants.
- [Mockoon](https://github.com/mockoon/mockoon) 🆓 - GUI-based open source API mocking tool, easy to set up.
- [Pact](https://docs.pact.io/) 🆓 - Contract testing framework for microservices and API consumers.
- [MSW (Mock Service Worker)](https://github.com/mswjs/msw) 🆓 - API mocking library for browser and Node.js, ideal for frontend AI testing.
- [Hoverfly](https://github.com/SpectoLabs/hoverfly) 🆓 - Lightweight service virtualization with proxy-based recording and replay.
- [Twinbay](https://twinbay.ai) 🆓💰 - Stateful copies of third-party APIs (Shopify, Slack, Zendesk and ten more) for testing AI agents. A model compiles outcomes you write in plain language into checks, and Twinbay grades the agent's captured API calls against them.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) 🆓 - Proxy-based record and replay aimed at coding agents: captures the model API traffic together with the shell exit codes, per-turn file changes and MCP calls, then serves the recorded responses back with the network off so a whole agent session reruns deterministically.
- [VidaiMock](https://github.com/vidaiUK/VidaiMock) 🆓 - Mock server for LLM APIs and agents (OpenAI, Anthropic, Gemini, Bedrock and more) with realistic streaming and tool calls, for testing AI apps without live providers.

## Performance Testing with AI

AI-enhanced performance, load, and chaos testing.

- [k6](https://github.com/grafana/k6) 🆓💰 - Open-source load testing tool, increasingly paired with AI for scenario generation.
- [WebPageTest](https://www.webpagetest.org/) 🆓💰 - Performance testing with AI-suggested optimizations.
- [LoadView](https://www.loadview-testing.com/) 💰 - Cloud-based load testing with AI-powered insights.
- [Akamas](https://akamas.io/) 💰 - AI-driven performance optimization and tuning.

## AI for Accessibility Testing

AI-powered accessibility scanners and remediation tools.

- [Pa11y](https://github.com/pa11y/pa11y) 🆓 - Open-source automated accessibility testing tool.
- [Axe DevTools](https://www.deque.com/axe/devtools/) 💰 - AI-powered accessibility scanner from Deque.
- [Evinced](https://www.evinced.com/) 💰 - AI-driven accessibility testing platform.
- [UserWay](https://userway.org/) 🆓💰 - AI-powered WCAG compliance scanner.

## API Testing with AI

AI features for API testing, schema generation, and contract validation.

- [Keploy](https://github.com/keploy/keploy) 🆓 - Generates API tests and mocks from real traffic, with AI assertion generation.
- [Stepci](https://github.com/stepci/stepci) 🆓💰 - API testing framework with AI-suggested assertions.
- [Postman](https://www.postman.com/) 🆓💰 - AI-assisted API test generation and contract validation with Postbot assistant.

## LLM and AI System Testing

Tools to test LLM applications themselves (security, robustness, hallucination).

- [Garak](https://github.com/NVIDIA/garak) 🆓 - LLM vulnerability scanner from NVIDIA.
- [DeepTeam](https://github.com/confident-ai/deepteam) 🆓 - LLM red teaming for prompt injection, jailbreaks, and data leaks.
- [llm-security-scanner](https://github.com/tugkanboz/llm-security-scanner) 🆓 - Red-team toolkit with OWASP LLM Top 10 alignment and Turkish payload library.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) 🆓💰 - Testing framework for LLMs and ML models.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) 🆓💰 - Python framework for validating and structuring LLM outputs using composable validators covering toxicity, PII leakage, and hallucination detection.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) 🆓 - Open-source toolkit from NVIDIA for adding programmable guardrails to LLM-based conversational systems, preventing jailbreaks, topic drift, and unsafe outputs.
- [PyRIT](https://github.com/microsoft/PyRIT) 🆓 - Microsoft's Python Risk Identification Tool for generative AI.
- [drift-ci](https://github.com/Drift-CI/drift-ci) 🆓💰 - CI gate for LLM apps that scores test cases on every pull request against baselines committed to git and blocks the merge when behaviour regresses.
- [Lakera Guard](https://www.lakera.ai/) 💰 - Real-time prompt injection and jailbreak detection.
- [Prompt Security](https://prompt.security/) 💰 - Runtime prompt injection and data leak protection platform.
- [Confident AI](https://www.confident-ai.com/) 💰 - LLM testing platform built around DeepEval.
- [AgentProbe](https://github.com/chhayankjain/agentprobe-toolkit) 🆓 - Python fault-injection testing for tool-using LLM agents that wraps tools with deterministic failures (timeouts, rate limits, API errors) or substituted responses, records call evidence, and fails tests when required scenarios are unexercised or user-defined assertions fail.
- [InferDoctor](https://github.com/anguoyang/inferdoctor) 🆓 - Evidence-driven diagnosis and CI regression gating for LLM applications (RAG, agents, inference): identifies the first broken layer from collected evidence, with PASS / BLOCKED / INCONCLUSIVE gate verdicts.
- [TestMu AI Agent Testing](https://www.testmuai.com/agent-testing/) 💰 - Testing platform for chat, voice, phone, video, and image AI agents that uses simulated users, hallucination checks, and quality scoring.
- [agentest](https://github.com/srpadmanabhuni/agentest) 🆓 - Offline, deterministic tests of recorded OpenTelemetry GenAI agent traces, A2A AgentCards and MCP tool lists, with no LLM judge required.
- [SurfaceLoom](https://github.com/LeonEvo1103/surfaceloom) 🆓 - Experimental framework for testing tool-using AI agents in real browser runs: a denied tool must execute zero times and an approved one exactly once, verified by independent side-effect probes.
- [AgentLeak](https://github.com/yagobski/agentleak) 🆓 - Checks agent tool calls, memory and outputs for leaked personal data or secrets and can fail CI on a leak.
- [Bot Lookout](https://botlookout.com/) 💰 - External QA for customer support AI agents that asks the live chat customer questions and checks each reply against the company's own help pages, with a free first check.

## Browser Automation for AI Agents

Browser automation libraries designed for or commonly used by AI agents.

- [Browser Use](https://github.com/browser-use/browser-use) 🆓 - Make websites accessible to AI agents.
- [Stagehand](https://github.com/browserbase/stagehand) 🆓 - AI browser automation with predictable yet flexible APIs.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) 🆓💰 - Automate browser-based workflows using LLMs and computer vision.
- [Steel Browser](https://github.com/steel-dev/steel-browser) 🆓 - Open-source browser API for AI agents.
- [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) 🆓 - Patched Playwright for stealth automation.
- [Lightpanda](https://github.com/lightpanda-io/browser) 🆓 - Headless browser written in Zig, optimized for AI agents and scraping workloads.
- [AgentQL](https://github.com/tinyfish-io/agentql) 🆓💰 - Natural language query language for AI agents to interact with and extract structured data from web pages, with self-healing selectors that integrate with Playwright.
- [Notte](https://github.com/nottelabs/notte) 🆓 - Web agent framework for building fast, cost-efficient AI agents that automate web interactions using natural language instructions, with browser session management, structured data extraction, and anti-detection support.
- [Browserbase](https://www.browserbase.com/) 💰 - Cloud browser infrastructure with natural language automation.
- [stealthy-auto-browse](https://github.com/psyb0t/docker-stealthy-auto-browse) 🆓 - Stealth browser automation for AI agents: Camoufox (Firefox) in Docker with no CDP exposure and real OS-level input, driven over an HTTP API and MCP; passes Cloudflare, CreepJS and other bot detectors.

## Articles and Talks

Essential reading on AI in software testing.

- [Best AI Test Generation Tools for Playwright in 2026](https://testdino.com/blog/ai-test-generation-tools/) - Practical guide to choosing AI test generators.
- [Playwright Test Agents: AI Testing Explained](https://bug0.com/blog/playwright-test-agents) - Deep dive into the Planner, Generator, Healer pattern.
- [Modern Test Automation with LLM and Playwright MCP](https://kailash-pathak.medium.com/modern-test-automation-with-ai-llm-and-playwright-mcp-model-context-protocol-0c311292c7fb) - Setting up MCP for test automation.
- [20 Open-Source Projects Redefining AI + Playwright Testing](https://bug0.com/blog/20-underdog-open-source-projects-pushing-limits-ai-playwright) - Roundup of emerging AI Playwright projects.
- [Best 12 Generative AI Testing Tools 2026](https://hashnode.com/blog/best-generative-ai-testing-tools-2026) - Ranked review of top GenAI testing platforms.
- [Give your AI eyes: Introducing Chrome DevTools MCP](https://addyosmani.com/blog/devtools-mcp/) - Deep dive on Chrome DevTools MCP by Addy Osmani.
- [LLM Testing: How to Test LLM Apps](https://aitestingguide.com/how-to-test-llm-applications/) - Compares DeepEval, Ragas, Promptfoo, Langfuse, Phoenix and LangSmith, with pytest code for unit and end-to-end checks.

## Courses and Tutorials

Learning resources for AI-powered testing.

- [Generative AI in Software Testing](https://www.udemy.com/course/generative-ai-in-software-testing/) - Comprehensive course on Copilot, Claude Code, MCP, and AI agents for QA.
- [Test Automation University](https://testautomationu.applitools.com/) - Free courses including AI testing modules from Applitools.
- [Chrome DevTools MCP Tutorial](https://www.datacamp.com/tutorial/chrome-devtools-mcp) - DataCamp's hands-on guide to Chrome DevTools MCP with AI assistants.

## Newsletters and Communities

- [Software Testing Weekly](https://softwaretestingweekly.com/) - Weekly testing newsletter with strong AI coverage.
- [Test Guild](https://testguild.com/) - Podcast and community for automation testing.
- [Ministry of Testing](https://www.ministryoftesting.com/) - Global testing community with AI-focused tracks.

## Benchmarks and Datasets

- [StructEval](https://github.com/TIGER-AI-Lab/StructEval) 🆓 - Benchmark for structured-output generation and cross-format conversion across text and renderable formats, with syntax, structural, and visual-fidelity checks.
- [HELM](https://github.com/stanford-crfm/helm) 🆓 - Stanford CRFM's open-source Python framework for holistic, reproducible, and transparent evaluation of LLMs and multimodal models across dozens of scenarios covering accuracy, robustness, efficiency, bias, and safety.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Benchmark for evaluating LLMs on real software engineering tasks, including test fixes.
- [HumanEval](https://github.com/openai/human-eval) - Evaluating large language models trained on code.
- [LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench) 🆓 - Contamination-free holistic benchmark for evaluating LLM coding abilities that continuously collects problems from LeetCode, AtCoder, and CodeForces, covering code generation, execution, and test output prediction.
- [WebArena](https://github.com/web-arena-x/webarena) - Self-hostable web environment for building and evaluating autonomous agents on realistic, multi-site tasks.
- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) 🆓 - Open benchmark for evaluating AI web agents on 283 real-world tasks across live websites, with Docker-isolated runs and request interception before irreversible actions.
- [OSWorld](https://github.com/xlang-ai/OSWorld) 🆓 - NeurIPS 2024 benchmark for evaluating multimodal AI agents on open-ended tasks in real computer environments, supporting VMware, Docker, and AWS virtualization.
- [tau-bench](https://github.com/sierra-research/tau-bench) - Benchmark for evaluating tool-using language agents through dynamic conversations with simulated users and domain-specific APIs.
- [AgentBench](https://github.com/THUDM/AgentBench) 🆓 - ICLR 2024 benchmark for evaluating LLMs as autonomous agents across eight environments including OS, database, web browsing, and game tasks.

## Related Awesome Lists

- [awesome-test-automation](https://github.com/atinfo/awesome-test-automation) - General test automation across languages.
- [awesome-testing-tools](https://github.com/ZoranPandovski/awesome-testing-tools) - General testing tools.
- [awesome-ai-agent-testing](https://github.com/chaosync-org/awesome-ai-agent-testing) - Testing AI agents themselves.
- [awesome-ai-pentest](https://github.com/insidetrust/awesome-ai-pentest) - AI-assisted penetration testing.
- [awesome-llm-security](https://github.com/corca-ai/awesome-llm-security) - LLM security tools and resources.
- [awesome-mutation-testing](https://github.com/theofidry/awesome-mutation-testing) - Mutation testing resources.
- [awesome-ios-device-automation](https://github.com/viktor-svirsky/awesome-ios-device-automation#ai-agents-and-mcp-servers) - MCP servers and agents that drive physical iPhones and iPads, such as Appium MCP running tests on a real iPhone.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) before opening a pull request.
