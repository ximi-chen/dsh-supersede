# Publishing this plugin / 发布流程

这套仓库同时面向两条发布路径。**DSH 官方 Discover 没有中心索引**：任何人把自己的 format-1 索引 JSON 挂到公网，用户在 Discover 里添加索引源即可。**社区 dshmarket** 的插件目录来自 [`awesome-dsh-plugin`](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) 仓库，需要提一个单文件 PR。

## 0. 前置事实

- 仓库：`https://github.com/ximi-chen/dsh-supersede`
- 包名：`dsh-supersede`
- 版本：`package.json` 的 `version`，首次发布为 `0.1.0`
- 安装源：Git，提交用 40 位 SHA 固定（索引里不能写分支或 tag）
- 许可证：MIT

## 1. 发布一个版本（本地）

首次发布已经停在 `0.1.0`（tag `v0.1.0`）。以后每次发版从下面第 1 步开始：

```sh
# 1) 改版本号
npm version patch --no-git-tag-version   # 或 minor / 手改 package.json

# 2) 提交 release commit（索引会指向这个提交）
git add -A
git commit -m "release: v0.1.0"
git tag v0.1.0

# 3) 基于这个 release commit 生成索引，再单独提交索引
node scripts/make-index.mjs
git add plugin-index.json
git commit -m "chore: update plugin index for v0.1.0"
```

索引必须指向 **release commit**，不能指向包含索引的那个提交（提交无法包含指向自己 SHA 的文件）。所以每次发布固定是「release commit → 生成索引 → 索引 commit」两步。`scripts/make-index.mjs` 默认读取 `HEAD`；如果在 release commit 之后又改了工作区，先提交或显式传 `--commit`。

## 2. 推到 GitHub

本仓库的 `origin` 已配置为 `https://github.com/ximi-chen/dsh-supersede.git`。首次推：

```sh
git remote -v                             # 应显示 origin
git push -u origin main --follow-tags
```

之后：

```sh
git push origin main --follow-tags
```

在仓库 **Settings → General → Topics** 添加 `dsh-plugin`（社区列表的硬性要求之一）。从 `v0.1.2` 起，推 `v*` tag 后 `Publish Package` 会在 npm 发布成功后自动用该 tag 创建 GitHub Release（见第 5 节）；`v0.1.0` 和 `v0.1.1` 的 Release 是手工建的。

## 3. 官方 Discover（自托管索引）

1. 确认 `plugin-index.json` 已在 `main` 上，且 `curl` 直接返回 200、无重定向：
   `https://raw.githubusercontent.com/ximi-chen/dsh-supersede/main/plugin-index.json`
2. DSH → **Plugins → Experimental plugins** 打开 **Custom plugin indexes**。
3. **Plugins → Discover → Index sources → Add index source**，粘贴上面的 URL。
4. 索引里的 `source.git.commit` 必须是已推送的 release commit；`path` 不写（包在仓库根）。

验证（可选，用装机自带的校验器）：

```sh
ELECTRON_RUN_AS_NODE=1 "$DSH_NODE_EXECUTABLE" -e "
const { createRequire } = require('node:module')
const req = createRequire(process.env.DSH_INSTALL_DIR + '/package.json')
const { parseMarketIndex } = req('@deepseek-ai/dsh-plugin-market-index')
const fs = require('node:fs')
parseMarketIndex(JSON.parse(fs.readFileSync('plugin-index.json','utf8')), 'https://raw.githubusercontent.com/ximi-chen/dsh-supersede/main/plugin-index.json')
console.log('index ok')
"
```

## 4. 社区市场（awesome-dsh-plugin PR）

社区市场只收录 curated 列表里的插件；列表在 `awesome-dsh-plugin/awesome-dsh-plugin` 的 `data/plugins/`，一个插件一个 YAML。已准备好的文件在 [`market/ximi-chen__dsh-supersede.yml`](market/ximi-chen__dsh-supersede.yml)。

1. Fork `awesome-dsh-plugin/awesome-dsh-plugin`。
2. 新建 `data/plugins/ximi-chen__dsh-supersede.yml`，内容复制 `market/ximi-chen__dsh-supersede.yml` 的全部内容。一个文件就是全部投稿：不加注释、不加别的文件、不动两个生成的 README。
3. 提交、推送、开 PR。标题用 `Add dsh-supersede`，正文复制 [`market/PR_BODY.md`](market/PR_BODY.md)——创建时间（`2026-11-26T03:47:12Z`）与 `dsh-plugin` topic 两项已经填好，不需要再改。
4. CI 会检查：仓库存在且未归档、`package.json` 声明 `dsh.bundle`、仓库创建满 **1 天**、YAML 文件名/URL/category/description 合法、README 生成一致。
5. 合并后列表、站点和 dshmarket 会自动收录（通常一天内）。

**当前状态**：已收录。PR [#19958](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/19958) 用 `market/ximi-chen__dsh-supersede.yml` 原样提交（一个文件 +7/-0），两项检查全绿（`PR check` 全过；`Submission gate`：**Entries look good**），维护者 `fkysly` 于 2026-12-01 00:31（北京时间）squash 合并，条目一字未改。

合并后自动生效的东西：

- 列表行：`README.md` / `README.zh.md` 已由 `sync-readme` 重新生成。
- 站点详情页：<https://awesome-dsh-plugin.com/p/ximi-chen/dsh-supersede/>（中文 <https://awesome-dsh-plugin.com/zh/p/ximi-chen/dsh-supersede/>）。
- 目录数据里的安装命令：`dsh plugin --profile web add github:ximi-chen/dsh-supersede`。
- dshmarket 读取同一份目录数据，随它下次同步出现；没有 npm 包时条目 `version` 为空，只影响下载量展示。

以后改条目（换分类、改描述）仍然只推 `data/plugins/ximi-chen__dsh-supersede.yml` 一个文件、rebase 到最新 `main`，不要手工改 README。

**时间门槛**：仓库创建于 `2026-11-26T03:47:12Z`，要到 `2026-11-27T11:47:12+08:00` 才满 1 天。早于这个时间提 PR 会拿到年龄红叉——那条检查会自己重跑，不需要推空提交，也不用重开 PR。

**投稿口径**（与 contributing.md 一致）：

- 条目只认 `url` `name` `category` `description` `icon` `tarball` 这些键。多写任何键（尤其 `npm:`）都会被校验拒绝；npm 映射从 registry 自动采集。
- `name` 写 `owner/repo`（它是链接文字）；`description.en` 必填、单行、以句号结尾；描述里含 `: ` 时必须加引号——本条目已经加了。
- 一个 PR 最多 3 条；只改自己那一条，不重新格式化别人的条目。
- 描述会被当作对插件的声明，评审会拿代码核对：写到的命令、API、计数都要真的存在。
- 被要求修改时维护者会打 `held: author`：把修复推到同一分支，再留下**一条**评论说明改了什么。标签只在重新评审后消失，反复推送或追问不会加速。

## 5. 发布到 npm 与 GitHub Release

社区列表**不要求** npm；条目照常从 GitHub 安装。发布 npm 影响两件事：市场显示下载量，以及官方 Discover 索引——format 1 只收「npm 包 + 精确版本 + 发布时间」的条目，纯 GitHub 条目进不去。

正常发版由 tag 推动：推 `v*` tag 后，[`.github/workflows/publish.yml`](.github/workflows/publish.yml) 依次执行 `npm test`、`npm publish --access public`，成功后用仓库自带的 `GITHUB_TOKEN` 创建一个同名 GitHub Release，正文由 `gh release create --generate-notes` 自动生成。npm 认证走 Trusted Publishing（OIDC），所以 workflow 要 `id-token: write`；创建 Release 要 `contents: write`，仓库里不存 npm token。`workflow_dispatch` 只发布 npm，不创建 Release。

- tag 必须指向包含当前 workflow 的提交。`v0.1.1` 的 tag（`40740c3`）早于 `publish.yml` 首次加入的 `3fe76c9`，所以当时推 tag 没有触发发布；`0.1.1` 的 npm 包是用 `workflow_dispatch` 在 `main` 上手工跑的。0.1.1 的 GitHub Release 则是补建的。
- 如果同名 Release 已存在，自动步骤保留原正文、不覆盖。自动创建失败时，可以到 GitHub Releases 页面为这个 tag 手工补建 Release；npm 同一版本不能重复 publish。

手工兜底命令（在已登录的机器上）：

```sh
npm publish --access public
```

- 首次发布 `0.1.0` 已完成（2026-12-01）。但新包第一次 publish 常只留下 `0.0.0-stage` 占位，`dist-tags.latest` 指向它；过一两分钟真正的版本会挂上，这里是 02:05Z 挂上 `0.1.0`。
- 手工 publish 且账号开了 2FA 时，普通 `npm login` 的 token 可能直接被 `E403 ... Two-factor authentication or granular access token with bypass 2fa enabled is required` 拒掉；要么给 `npm publish --otp=<6 位码>`，要么换一个勾了 **Bypass 2FA** 的 granular token 写进 `~/.npmrc`。
- 发布后核对 `https://registry.npmjs.org/dsh-supersede` 的 `dist-tags.latest` 等于版本号、`dist.tarball` 能下载且 shasum 与 `npm pack --dry-run` 一致；npmmirror 一般自动同步，滞后时 `curl -X PUT https://registry.npmmirror.com/dsh-supersede/sync`。
- `package.json` 的 `repository` 指回本仓库，列表会自动建立 npm 映射；`dsh-plugin-catalog` 的夜间构建随后会把条目从「纯 GitHub」升级为带版本的 npm 安装。

## 6. 每次发版后的检查清单

- [ ] `npm test` 通过
- [ ] `package.json` 版本与 tag 一致
- [ ] `plugin-index.json` 的 `version` / `commit` / `publishTimestamp` 指向本次 release commit
- [ ] `Publish Package` 运行成功，GitHub Releases 里出现同名 Release（正文由 `--generate-notes` 生成）
- [ ] raw 索引 URL 直接 200，无重定向
- [ ] GitHub topic `dsh-plugin` 存在
- [ ] 社区条目 YAML 只改自己的文件
- [ ] DSH 里从一个**全新会话**安装并验证：开关出现、空闲发送不被打断、运行中发送接替并留标记
