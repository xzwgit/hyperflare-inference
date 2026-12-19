# Flare carried patches (base: upstream main 2b4676da)

长期外挂补丁系列：基于上游 NVIDIA/hyperflare-inference main 分支维护，不提上游，内部迭代。
每个补丁一个提交，`git am` 依序打上。基线提交写在下面，换基后重出本分支。

| # | 补丁 | 内容 |
|---|---|---|
| 0001 | `*-x-api-key-*` | 鉴权中间件全路由接受 `x-api-key`（常量时间比对；任一呈现的头不匹配即拒） |
| 0002 | `*-gemini-*` | Gemini 协议适配：`/v1beta/models/{model}:generateContent / streamGenerateContent[?alt=sse] / countTokens` + `GET /v1beta/models`，降级到 Chat 管线，`x-goog-api-key` 鉴权、Google 错误信封、`flare_http_requests_total{api="gemini"}` 计数 |

## 当前基

- upstream main `2b4676da`（fix(helios): make HTTP sleep, wake_up, and auto-wake cancellation-safe #1025）
- 0001 提交 `b9aea413`，0002 提交 `2c652f8f`（父 = 0001）；对应分支 `x-api-key-main`、`gemini-route`（本仓同仓同名分支即本系列的分支形态）。

## 该基上的验证（2026-12-13）

- helios 全量单测 `cargo test --locked --release --manifest-path helios/Cargo.toml --features server,runtime-core --lib`：
  纯上游基线 2495 过 / 7 败；加 0001 后 2495 过 / 7 败；再加 0002 后 2506 过 / 7 败——三个失败集完全相同（缓存选择 1、jinja 模板 4、模板兼容 1、解码提示词 1，均为上游既有失败）。
- 真机（DeepSeek-V4.1-Flash-1017，4 卡 TP4）：48 项 Gemini 线协议探针全过；Gemini CLI 0.73 与无头 agent 的文件读取工具回合端到端全通（细节见工作区会话记忆 12-13）。

## 换基（跟随上游 main 前进时）

1. 跳板机：`git fetch upstream main && git bundle create delta.bundle <旧基>..upstream/main`，取回构建机。
2. 构建机：`git fetch delta.bundle`（按 `git bundle list-heads` 的 ref 名）→ 新 worktree 检出 upstream/main → `git am 0001 0002`（冲突则解）→ 改写提交信息保持双尾注（DCO + `Design-Signed-Off-By: <评审者>; design-review=<docs/design-review.md sha256 前 4 位>`，文件变了要重算）。
3. 三个树（纯新基 / +0001 / +0001+0002）各跑全量 helios 单测，失败集与纯基线一致才继续；再按需构建二进制并实测。
4. 刷新本仓分支与补丁文件：`x-api-key-main`、`gemini-route` 指向新提交，本分支重出 0001/0002 与本 README（更新「当前基」）。

## 注意

- 不提上游 PR（2026-12-13 定：API 兼容类有法律风险、上游不收）。
- 三仓同步：0002 与引擎补丁线一样推三个 Gitea（.7 / .241 / 阿里云公网 fork），没有「公开仓不放」的限制（用户 2026-12-19 确认：没说过不放，这个引擎和补丁一直三仓同步）。
