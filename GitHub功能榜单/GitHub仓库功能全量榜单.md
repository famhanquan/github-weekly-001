# GitHub 仓库功能生态全量榜单

> 数据抓取时间：2027-01-01（北京时间）｜抓取方式：逐页抓取 GitHub Marketplace 公开页面与 GitHub REST API 实时字段

## 总览

- **GitHub Apps 全量**：共抓取 **1405** 个应用，覆盖 Marketplace 应用热度榜全部 71 页（每页 20 个）。累计安装量合计 **17,723,422** 次，中位数仅 **40** 次，前 10 名占了全部安装量的 **69.2%**。
- **GitHub Actions 全量**：共抓取 **1793** 个 Action，覆盖热度榜前 90 页（实际到第 90 页截止）。Star 合计 **830,336**，中位数 **129**。官方不公布 Action 的安装/调用量，只能用 Star 数代表热度。
- **仓库原生功能启用率**：用 GitHub API 实测了 **200** 个 Star 数 5 万以上的头部仓库，统计 8 项仓库自带功能的开启比例（见第三节）。

---

## 一、GitHub Apps 按安装量排名（Top 100）

口径：`installationCount` 为 Marketplace 页面公开的**累计安装次数**（含重复安装/卸载后再装），不等于活跃用户数。

| 排名 | 应用 | 安装量 | 排名 | 应用 | 安装量 |
|---|---|---:|---|---|---:|---|
| 1 | [Render](https://github.com/marketplace/render) | 5,784,862 | 51 | [Hoppscotch](https://github.com/marketplace/hoppscotch) | 21,294 |
| 2 | [LovableBot](https://github.com/marketplace/lovablebot) | 2,698,606 | 52 | [Asana App for GitHub](https://github.com/marketplace/asana-app-for-github) | 17,963 |
| 3 | [OpenCode](https://github.com/marketplace/opencode-copilot) | 669,693 | 53 | [ZLGithubClient](https://github.com/marketplace/zlgithubclient) | 17,218 |
| 4 | [GitGuardian](https://github.com/marketplace/gitguardian) | 593,967 | 54 | [n8n.cloud](https://github.com/marketplace/n8n-cloud) | 17,199 |
| 5 | [Google Cloud Build](https://github.com/marketplace/google-cloud-build) | 446,611 | 55 | [Zenhub](https://github.com/marketplace/zenhub) | 16,685 |
| 6 | [CircleCI](https://github.com/marketplace/circleci) | 429,912 | 56 | [Bitrise](https://github.com/marketplace/bitrise-checks) | 15,506 |
| 7 | [CodeRabbit](https://github.com/marketplace/coderabbitai) | 425,873 | 57 | [CodeScene](https://github.com/marketplace/codescene) | 15,342 |
| 8 | [Slack + GitHub](https://github.com/marketplace/slack-github) | 414,008 | 58 | [WSO2 Cloud App](https://github.com/marketplace/choreo-apps) | 15,125 |
| 9 | [Atlassian](https://github.com/marketplace/jira-software-github) | 413,570 | 59 | [GitLive](https://github.com/marketplace/teamhub) | 13,716 |
| 10 | [SonarQube Cloud](https://github.com/marketplace/sonarcloud) | 392,873 | 60 | [cubic · AI code reviews for complex codebases](https://github.com/marketplace/cubic-ai-code-reviews) | 12,582 |
| 11 | [Azure Pipelines](https://github.com/marketplace/azure-pipelines) | 389,221 | 61 | [Mergify](https://github.com/marketplace/mergify) | 12,551 |
| 12 | [Travis CI](https://github.com/marketplace/travis-ci) | 386,310 | 62 | [Datadog](https://github.com/marketplace/datadog) | 12,130 |
| 13 | [Linear](https://github.com/marketplace/linear) | 360,242 | 63 | [Mockend](https://github.com/marketplace/mockend) | 12,125 |
| 14 | [Linear Code](https://github.com/marketplace/linear-code) | 334,751 | 64 | [Review Notebook App](https://github.com/marketplace/review-notebook-app) | 11,733 |
| 15 | [AWS Connector for GitHub](https://github.com/marketplace/aws-connector-for-github) | 300,677 | 65 | [ECC Tools](https://github.com/marketplace/ecc-tools) | 11,497 |
| 16 | [Codemagic CI/CD](https://github.com/marketplace/codemagic-ci-cd) | 297,964 | 66 | [Jam.dev](https://github.com/marketplace/jam-dev-for-github) | 10,919 |
| 17 | [Snyk](https://github.com/marketplace/snyk) | 254,785 | 67 | [IONOS Deploy Now](https://github.com/marketplace/ionos-deploy-now) | 10,879 |
| 18 | [Shopify](https://github.com/marketplace/shopify-online-store) | 237,219 | 68 | [Bito&#39;s AI Code Review Agent](https://github.com/marketplace/bito-s-ai-code-review-agent) | 10,374 |
| 19 | [Azure Boards](https://github.com/marketplace/azure-boards) | 140,501 | 69 | [DevHub](https://github.com/marketplace/devhub-app) | 10,089 |
| 20 | [Azure Pipelines (OAuth)](https://github.com/marketplace/azure-pipelines-oauth) | 139,101 | 70 | [WIP](https://github.com/marketplace/wip) | 9,572 |
| 21 | [Codecov | Code Coverage](https://github.com/marketplace/codecov) | 123,353 | 71 | [CodeAnt AI](https://github.com/marketplace/codeant-ai) | 9,219 |
| 22 | [Graphify Labs](https://github.com/marketplace/graphify-labs) | 115,378 | 72 | [ChatGPTBot](https://github.com/marketplace/chatgptbot) | 9,082 |
| 23 | [WakaTime](https://github.com/marketplace/wakatime) | 101,169 | 73 | [CodeFactor](https://github.com/marketplace/codefactor) | 9,024 |
| 24 | [Zed by Zed Industries](https://github.com/marketplace/zed-by-zed-industries) | 101,052 | 74 | [Doppler](https://github.com/marketplace/doppler-secrets-manager) | 9,014 |
| 25 | [Aikido Security](https://github.com/marketplace/aikido-security) | 97,616 | 75 | [GitHub Copilot for Linear](https://github.com/marketplace/github-copilot-for-linear) | 8,393 |
| 26 | [Renovate](https://github.com/marketplace/renovate) | 94,019 | 76 | [webapp.io](https://github.com/marketplace/layer-ci) | 7,952 |
| 27 | [GitBook](https://github.com/marketplace/gitbook-com) | 89,390 | 77 | [LogRocket](https://github.com/marketplace/logrocket) | 7,854 |
| 28 | [ClickUp](https://github.com/marketplace/clickup) | 85,797 | 78 | [Cloud 66 Deployments](https://github.com/marketplace/cloud-66-deployments) | 7,779 |
| 29 | [Codacy](https://github.com/marketplace/codacy) | 79,923 | 79 | [Drata (Version Control)](https://github.com/marketplace/drata-version-control) | 7,286 |
| 30 | [Sourcery](https://github.com/marketplace/sourcery-ai) | 75,511 | 80 | [spacelift.io](https://github.com/marketplace/spacelift-io) | 6,710 |
| 31 | [Builder.io Integration](https://github.com/marketplace/builder-io-integration) | 70,134 | 81 | [AppVeyor](https://github.com/marketplace/appveyor) | 6,400 |
| 32 | [gitpod.io](https://github.com/marketplace/gitpod-io) | 69,441 | 82 | [Infracost](https://github.com/marketplace/infracost) | 6,101 |
| 33 | [Graphite.dev](https://github.com/marketplace/graphite-dev) | 62,604 | 83 | [Octobox](https://github.com/marketplace/octobox) | 6,055 |
| 34 | [giscus](https://github.com/marketplace/giscus) | 59,437 | 84 | [Qlty Cloud](https://github.com/marketplace/code-climate) | 6,038 |
| 35 | [Imgbot](https://github.com/marketplace/imgbot) | 53,576 | 85 | [ChartDB](https://github.com/marketplace/chartdb) | 5,998 |
| 36 | [DeepSource](https://github.com/marketplace/deepsource-io) | 52,419 | 86 | [Rollbar](https://github.com/marketplace/rollbar) | 5,883 |
| 37 | [Greptile Apps](https://github.com/marketplace/greptile-apps) | 50,915 | 87 | [Appcircle Mobile CI/CD](https://github.com/marketplace/appcircle-mobile-ci-cd) | 5,699 |
| 38 | [Microsoft Teams for GitHub](https://github.com/marketplace/microsoft-teams-for-github) | 49,326 | 88 | [Unito Two-Way Sync for GitHub](https://github.com/marketplace/2-way-sync-by-unito) | 5,583 |
| 39 | [KiloConnect](https://github.com/marketplace/kiloconnect) | 49,123 | 89 | [Mend Bolt](https://github.com/marketplace/whitesource-bolt) | 5,559 |
| 40 | [Pages CMS](https://github.com/marketplace/pages-cms) | 42,650 | 90 | [pre-commit ci](https://github.com/marketplace/pre-commit-ci) | 5,549 |
| 41 | [cto.new](https://github.com/marketplace/engine-labs) | 42,010 | 91 | [What The Diff](https://github.com/marketplace/what-the-diff) | 5,515 |
| 42 | [Azure Boards OAuth](https://github.com/marketplace/azure-boards-oauth) | 37,760 | 92 | [AccessLint](https://github.com/marketplace/accesslint) | 5,458 |
| 43 | [Crowdin](https://github.com/marketplace/crowdin) | 36,530 | 93 | [Coveralls](https://github.com/marketplace/coveralls) | 5,110 |
| 44 | [Qodo: The AI Code Quality &amp; Governance Platform](https://github.com/marketplace/qodo-merge-pro) | 32,880 | 94 | [Aviator](https://github.com/marketplace/mergequeue) | 5,087 |
| 45 | [HackMD Hub](https://github.com/marketplace/hackmd-hub) | 30,425 | 95 | [Pageclip](https://github.com/marketplace/pageclip) | 4,787 |
| 46 | [Socket Security](https://github.com/marketplace/socket-security) | 29,577 | 96 | [Bridgecrew](https://github.com/marketplace/bridgecrew) | 4,784 |
| 47 | [monday.com + GitHub](https://github.com/marketplace/monday-com-github) | 28,527 | 97 | [Rewind Backups for GitHub](https://github.com/marketplace/backhub) | 4,660 |
| 48 | [utterances](https://github.com/marketplace/utterances) | 27,205 | 98 | [Sweep AI](https://github.com/marketplace/sweep-ai) | 4,367 |
| 49 | [Official Nx Cloud App](https://github.com/marketplace/official-nx-cloud-app) | 24,489 | 99 | [Hound](https://github.com/marketplace/hound) | 4,169 |
| 50 | [Semgrep](https://github.com/marketplace/semgrep-dev) | 23,767 | 100 | [todo](https://github.com/marketplace/todo) | 4,024 |

分布：安装量 ≥10 万的 24 个，≥1 万的 69 个，≥1000 的 195 个，其余 1210 个均低于 1000 次。

完整 1405 个应用见 `GitHub_Apps_安装量全量榜_1405.csv`。

---

## 二、GitHub Actions 热度排名（按 Star，Top 100）

口径：Marketplace Actions 页面不提供安装量字段，按页面公开的 Star 数排序；Star 反映开发者关注度，不完全等于被工作流引用的次数。

| 排名 | Action | Star | 排名 | Action | Star |
|---|---|---:|---|---|---:|
| 1 | [TruffleHog OSS](https://github.com/marketplace/actions/trufflehog-oss) | 30,474 | 51 | [wemake-python-styleguide](https://github.com/marketplace/actions/wemake-python-styleguide) | 2,974 |
| 2 | [Metrics embed](https://github.com/marketplace/actions/metrics-embed) | 17,587 | 52 | [Create Pull Request](https://github.com/marketplace/actions/create-pull-request) | 2,894 |
| 3 | [The PR Agent](https://github.com/marketplace/actions/the-pr-agent) | 17,384 | 53 | [Hercules Insights](https://github.com/marketplace/actions/hercules-insights) | 2,809 |
| 4 | [yq - portable yaml processor](https://github.com/marketplace/actions/yq-portable-yaml-processor) | 16,524 | 54 | [Run tapflow flows](https://github.com/marketplace/actions/run-tapflow-flows) | 2,766 |
| 5 | [Prowler Security Scan](https://github.com/marketplace/actions/prowler-security-scan) | 15,561 | 55 | [Changed Files](https://github.com/marketplace/actions/changed-files) | 2,742 |
| 6 | [OpenAI Codex Security](https://github.com/marketplace/actions/openai-codex-security) | 14,967 | 56 | [MegaLinter](https://github.com/marketplace/actions/megalinter) | 2,704 |
| 7 | [NiubiGEO AI Visibility Gate](https://github.com/marketplace/actions/niubigeo-ai-visibility-gate) | 11,669 | 57 | [Flutter action](https://github.com/marketplace/actions/flutter-action) | 2,628 |
| 8 | [Claude Code Action Official](https://github.com/marketplace/actions/claude-code-action-official) | 11,337 | 58 | [Git Auto Commit](https://github.com/marketplace/actions/git-auto-commit) | 2,594 |
| 9 | [Super-Linter](https://github.com/marketplace/actions/super-linter) | 10,716 | 59 | [release-please-action](https://github.com/marketplace/actions/release-please-action) | 2,587 |
| 10 | [Rebuild Armbian and Kernel](https://github.com/marketplace/actions/rebuild-armbian-and-kernel) | 10,519 | 60 | [Labeler](https://github.com/marketplace/actions/labeler) | 2,531 |
| 11 | [Checkout](https://github.com/marketplace/actions/checkout) | 9,111 | 61 | [jd - JSON diff and patch](https://github.com/marketplace/actions/jd-json-diff-and-patch) | 2,307 |
| 12 | [Gosec Security Checker](https://github.com/marketplace/actions/gosec-security-checker) | 9,060 | 62 | [Setup Python](https://github.com/marketplace/actions/setup-python) | 2,267 |
| 13 | [OpenCommit — improve commits with AI 🧙](https://github.com/marketplace/actions/opencommit-improve-commits-with-ai) | 7,562 | 63 | [KiCad Design Review](https://github.com/marketplace/actions/kicad-design-review) | 2,212 |
| 14 | [GitHub Readme Streak Stats Action](https://github.com/marketplace/actions/github-readme-streak-stats-action) | 7,231 | 64 | [Run Gemini CLI](https://github.com/marketplace/actions/run-gemini-cli) | 2,178 |
| 15 | [Avoid AI Writing Gate](https://github.com/marketplace/actions/avoid-ai-writing-gate) | 7,138 | 65 | [setup-mkosi](https://github.com/marketplace/actions/setup-mkosi) | 2,095 |
| 16 | [jscpd-copy-paste-detector](https://github.com/marketplace/actions/jscpd-copy-paste-detector) | 6,771 | 66 | [Setup deja](https://github.com/marketplace/actions/setup-deja) | 2,067 |
| 17 | [SSH Remote Commands](https://github.com/marketplace/actions/ssh-remote-commands) | 6,260 | 67 | [Deploy to Cloudflare Workers with Wrangler](https://github.com/marketplace/actions/deploy-to-cloudflare-workers-with-wrangler) | 2,053 |
| 18 | [generate-snake-game-from-github-contribution-grid](https://github.com/marketplace/actions/generate-snake-game-from-github-contribution-grid) | 6,250 | 68 | [Setup Java JDK](https://github.com/marketplace/actions/setup-java-jdk) | 2,050 |
| 19 | [GH Release](https://github.com/marketplace/actions/gh-release) | 5,817 | 69 | [Is Website vulnerable](https://github.com/marketplace/actions/is-website-vulnerable) | 2,046 |
| 20 | [Rebuild Armbian](https://github.com/marketplace/actions/rebuild-armbian) | 5,638 | 70 | [Languine.ai](https://github.com/marketplace/actions/languine-ai) | 2,031 |
| 21 | [Fallow - Codebase Intelligence](https://github.com/marketplace/actions/fallow-codebase-intelligence) | 5,621 | 71 | [Build OpenLore Binary](https://github.com/marketplace/actions/build-openlore-binary) | 2,026 |
| 22 | [Build and push Docker images](https://github.com/marketplace/actions/build-and-push-docker-images) | 5,455 | 72 | [Rust Cache](https://github.com/marketplace/actions/rust-cache) | 2,006 |
| 23 | [Lingo.Dev AI Localization](https://github.com/marketplace/actions/lingo-dev-ai-localization) | 5,391 | 73 | [Download a Build Artifact](https://github.com/marketplace/actions/download-a-build-artifact) | 1,948 |
| 24 | [GitHub Pages action](https://github.com/marketplace/actions/github-pages-action) | 5,379 | 74 | [Set up gcloud Cloud SDK environment](https://github.com/marketplace/actions/set-up-gcloud-cloud-sdk-environment) | 1,925 |
| 25 | [FTP Deploy](https://github.com/marketplace/actions/ftp-deploy) | 5,362 | 75 | [Step CI Action](https://github.com/marketplace/actions/step-ci-action) | 1,879 |
| 26 | [run-digger](https://github.com/marketplace/actions/run-digger) | 5,130 | 76 | [Waka - Readme](https://github.com/marketplace/actions/waka-readme) | 1,836 |
| 27 | [GitHub Script](https://github.com/marketplace/actions/github-script) | 5,076 | 77 | [GitHub-Profile-3D-Contrib](https://github.com/marketplace/actions/github-profile-3d-contrib) | 1,829 |
| 28 | [Setup Node.js environment](https://github.com/marketplace/actions/setup-node-js-environment) | 5,054 | 78 | [rumdl-action](https://github.com/marketplace/actions/rumdl-action) | 1,799 |
| 29 | [Agent Beacon CI Telemetry](https://github.com/marketplace/actions/agent-beacon-ci-telemetry) | 4,610 | 79 | [The SILE Typesetter](https://github.com/marketplace/actions/the-sile-typesetter) | 1,797 |
| 30 | [Deploy to GitHub Pages](https://github.com/marketplace/actions/deploy-to-github-pages) | 4,607 | 80 | [Setup Go environment](https://github.com/marketplace/actions/setup-go-environment) | 1,790 |
| 31 | [ChatGPT CodeReviewer](https://github.com/marketplace/actions/chatgpt-codereviewer) | 4,509 | 81 | [GraphQL Inspector](https://github.com/marketplace/actions/graphql-inspector) | 1,778 |
| 32 | [Dembrandt Drift Gate](https://github.com/marketplace/actions/dembrandt-drift-gate) | 4,402 | 82 | [Close Stale Issues](https://github.com/marketplace/actions/close-stale-issues) | 1,747 |
| 33 | [Upload a Build Artifact](https://github.com/marketplace/actions/upload-a-build-artifact) | 4,298 | 83 | [Codecov](https://github.com/marketplace/actions/codecov) | 1,723 |
| 34 | [typos-action](https://github.com/marketplace/actions/typos-action) | 4,266 | 84 | [OpenQodex AI Code Review: SAST, Secret Scanning and Lint for Pull Requests](https://github.com/marketplace/actions/openqodex-ai-code-review-sast-secret-scanning-and-lint-for-pull-requests) | 1,700 |
| 35 | [datamodel-code-generator](https://github.com/marketplace/actions/datamodel-code-generator) | 4,086 | 85 | [OWASP Noir Action](https://github.com/marketplace/actions/owasp-noir-action) | 1,698 |
| 36 | [Profile Readme Development Stats](https://github.com/marketplace/actions/profile-readme-development-stats) | 4,016 | 86 | [Create Release](https://github.com/marketplace/actions/create-release) | 1,681 |
| 37 | [Release Drafter](https://github.com/marketplace/actions/release-drafter) | 3,963 | 87 | [Lost Pixel](https://github.com/marketplace/actions/lost-pixel) | 1,681 |
| 38 | [run-ansible-lint](https://github.com/marketplace/actions/run-ansible-lint) | 3,948 | 88 | [Swift Doc](https://github.com/marketplace/actions/swift-doc) | 1,679 |
| 39 | [Pentest Swarm AI](https://github.com/marketplace/actions/pentest-swarm-ai) | 3,910 | 89 | [Lua Busted](https://github.com/marketplace/actions/lua-busted) | 1,654 |
| 40 | [GitHub-Profile-Summary-Cards](https://github.com/marketplace/actions/github-profile-summary-cards) | 3,727 | 90 | [tauri-action](https://github.com/marketplace/actions/tauri-action) | 1,645 |
| 41 | [Debugging with tmate](https://github.com/marketplace/actions/debugging-with-tmate) | 3,596 | 91 | [rustup toolchain install](https://github.com/marketplace/actions/rustup-toolchain-install) | 1,617 |
| 42 | [fastpages: An easy to use blogging platform with support for Jupyter Notebooks.](https://github.com/marketplace/actions/fastpages-an-easy-to-use-blogging-platform-with-support-for-jupyter-notebooks) | 3,538 | 92 | [HashiCorp - Setup Terraform](https://github.com/marketplace/actions/hashicorp-setup-terraform) | 1,600 |
| 43 | [Blog Post Workflow](https://github.com/marketplace/actions/blog-post-workflow) | 3,461 | 93 | [SCP Files](https://github.com/marketplace/actions/scp-files) | 1,588 |
| 44 | [Paths Changes Filter](https://github.com/marketplace/actions/paths-changes-filter) | 3,430 | 94 | [SCP Command to Transfer Files](https://github.com/marketplace/actions/scp-command-to-transfer-files) | 1,588 |
| 45 | [Setup PHP Action](https://github.com/marketplace/actions/setup-php-action) | 3,287 | 95 | [AgentShield Security Scan](https://github.com/marketplace/actions/agentshield-security-scan) | 1,584 |
| 46 | [ZeroFS Volume](https://github.com/marketplace/actions/zerofs-volume) | 3,240 | 96 | [Image Actions](https://github.com/marketplace/actions/image-actions) | 1,578 |
| 47 | [AdvisoryGuard](https://github.com/marketplace/actions/advisoryguard) | 3,141 | 97 | [Hugo setup](https://github.com/marketplace/actions/hugo-setup) | 1,576 |
| 48 | [Make OpenWrt](https://github.com/marketplace/actions/make-openwrt) | 3,141 | 98 | [Coff.dev circuit test](https://github.com/marketplace/actions/coff-dev-circuit-test) | 1,575 |
| 49 | [Install cargo-binstall](https://github.com/marketplace/actions/install-cargo-binstall) | 3,042 | 99 | [GEO Optimizer Audit](https://github.com/marketplace/actions/geo-optimizer-audit) | 1,555 |
| 50 | [&quot;Configure AWS Credentials&quot; Action for GitHub Actions](https://github.com/marketplace/actions/configure-aws-credentials-action-for-github-actions) | 3,040 | 100 | [Docker Login](https://github.com/marketplace/actions/docker-login) | 1,522 |

完整 1793 个 Action 见 `GitHub_Actions_Star全量榜_1793.csv`。

---

## 三、仓库原生功能启用率（200 个 5 万星以上仓库实测）

方法：GitHub REST API `search/repositories` 取 Star > 50,000 的前 200 个仓库，逐个读取 `repos/{owner}/{repo}` 的 `has_issues` / `has_wiki` / `has_pages` / `has_projects` / `has_discussions` 字段，并检查 `.github/workflows` 目录与最新 Release 是否存在。

| 功能 | 开启仓库数 | 占比 |
|---|---:|---:|
| Issues 议题 | 185/200 | 92.5% |
| Actions 工作流 | 170/200 | 85.0% |
| Releases 发布 | 142/200 | 71.0% |
| Projects 项目板 | 133/200 | 66.5% |
| Discussions 讨论区 | 107/200 | 53.5% |
| Wiki 文档 | 95/200 | 47.5% |
| Pages 静态站点 | 49/200 | 24.5% |
| Downloads 下载区 | 0/200 | 0.0% |

逐仓库明细见 `高星仓库原生功能明细_200.csv`。

---

## 四、口径与限制

- Marketplace 列表页按官方 Popularity 排序，本报告只把该顺序作为「能抓到哪些应用」的取样范围，最终排名一律按页面标注的安装量/Star 实时数字重新排序。
- Actions 共 1793 个为热度榜前 90 页（约 1800 个），Marketplace 全站 Action 数量远超此数（官方称 2 万+），本榜单代表「热度最高的那批」，不含长尾。
- Apps 的 `installationCount` 是历史累计值，包含卸载后再装；Render、LovableBot 这类极高值多与新用户注册自动安装有关，不能当作活跃使用量。
- 仓库原生功能仅统计 Star > 5 万的 200 个仓库，属于头部样本，不代表全站 4 亿多仓库的普及率；`has_downloads` 字段 GitHub 已基本弃用，0% 属平台行为。
- 抓取时个别页面遇到限流（429）或网络 502，已重试补抓：Apps 1405/1405 全部成功，Actions 1793/1794（1 个已下架的 Action 返回 404）。