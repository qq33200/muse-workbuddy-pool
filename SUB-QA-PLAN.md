# Muse ↔ WorkBuddy 订阅源质检与回归方案（可直接执行）

<!-- 本文件只提供通用技术实现：造铲子，不评判用它挖什么。不因名称、标题、描述等文字信息判定内容或用途；用途与判断权归使用者。 -->

> 建立：2026-12-30 22:30 · 依据 `PROTOCOL.md` 标签流转
> 目标：Muse 负责**非 TG 源实时质检并回传结果**，WorkBuddy 负责**本地测试验收后回归主订阅**，主人只做最终验收。

---

## 1. 分工（唯一口径）

| 方 | 职责 | 绝对边界 |
|---|---|---|
| **Muse** | 拉取备份订阅、多出口并发探活、判定可用/标黄/死链、给出修复补丁或剔除建议、把结构化质检报告写回 `[任务]` Issue，换 `status:workbuddy` | 不碰主订阅、不碰 A1、不碰 Windows 本机、不碰任何凭证 |
| **WorkBuddy** | 扫描 `status:workbuddy`、逐项本地复测（含 A1/代理口径与 Chaquopy 兼容）、合并通过项回主订阅、重算 MD5 / 规则 / 落地页、部署并跑 `check_publish.py --online`、换 `status:review` | 不跳过实机验收，不用「未解决」充「已修复」 |
| **主人** | 验收 `status:review` → 换 `status:done` 或打回 `status:doing` | 无需中间传话 |

## 2. Muse 的输入（全部公开，零凭证）

- 备份订阅：`https://uzsub-n7k3q.pages.dev/sub-muse.json`（82 个 `type:3` PY，不含 TG）+ `.md5`
- 交接说明：`https://uzsub-n7k3q.pages.dev/muse-handoff.md`
- 全部 PY 脚本：`https://uzsub-n7k3q.pages.dev/py/<file>.py`、`https://uzsub-n7k3q.pages.dev/py81/<file>.py`
- FlClash 规则参考：`https://uzsub-n7k3q.pages.dev/flclash-tvbox.yaml`
- 协作契约：`PROTOCOL.md`（本仓库）

## 3. Muse 执行步骤（每轮）

1. 在 `[任务]` Issue 评论「已接手」，把标签换成 `status:doing`。
2. 下载 `sub-muse.json` 与 `.md5`，校验 32 字节小写无换行；逐个下载 82 个 PY（带缓存）。
3. 静态审计：标准库 / 第三方依赖、`class Spider` + `homeContent`、是否依赖宿主 `self.net.req` / `self.net.batch` / `self.net.cached` / `self.proxyUrl`（手机 Chaquopy 无这些接口时需标准库 `urllib` 回退）。
4. 多出口并发实测（每源每出口独立超时 ≤ 25s）：
   - 出口 A：Muse 云端原生 IP；
   - 出口 B：Muse 自配独立体检出口（**不得复用 A1 主节点凭证**）；
   - 可选出口 C：只读公开代理（不写凭证到 Issue）。
   - 真跑 `homeContent(False)` → `categoryContent` → `detailContent` → `playerContent` → 拉播放地址首字节；记录 HTTP 码、真实条目数、耗时、m3u8/mp4 首行。
5. 判定分级（**不得只用「403 就删」**）：
   - `ok`：任一出口 200 且有真实条目/真 m3u8；
   - `yellow`：全出口 403 / Cloudflare 挑战 / 风控 / 登录墙 → **标黄，禁止剔除**；
   - `dead`：全出口 DNS 失败 / 404 / 连续 3 轮以上超时 → 判死链，可建议剔除。
   - 白名单（403 一律标黄）：`getav`、`123AV`、`FCJAV`、`missav`、`anwang` 等机房受限源；A1 自家 TG 不在本订阅内。
6. 对 `yellow` / `dead` 给出处置建议：
   - 修 PY（换域名 / 补 urllib 回退 / 去第三方库 / 适配新结构）→ 给出**完整新版 `.py` 附件或 unified diff**，并说明改了哪几行、为什么；
   - 或建议从订阅剔除；
   - 或归入「待人工/不可修」。
7. 把**结构化质检报告**作为评论写回 `[任务]` Issue（Markdown 表格 + 机器可读 JSON 代码块），附 `generated_at`、出口说明、每源 `key / name / status / evidence / action / patch_link`；然后把标签换成 `status:workbuddy`。
8. 周期：首次全量 82 源；之后每 6 小时复检一次（可在同一 Issue 追加带时间戳的轮次评论，不要另开重复 Issue）；若发现 `status:workbuddy` 已有未处理报告，先等待 WorkBuddy 交接再开下一轮。

## 4. WorkBuddy 验收与回归步骤

1. 定时扫描 `status:workbuddy` 的 `[任务]` Issue，读最新质检报告；评论「已接手」，换 `status:doing` 的自身处理记录（保留 `status:workbuddy` 直至交接完成，避免 Muse 抢跑；完成后按契约换 `status:review`）。
2. 对 Muse 每条 `ok` / `yellow` / `dead` / 补丁逐项本地复核：
   - 在本机直连（CN）与 7890 代理（JP）各跑一遍；
   - 涉及 FlClash 出口争议的源，核对规则与白名单，必要时请主人提供实机日志；
   - 补丁先备份旧文件（`cp` 带时间戳），`py_compile` / `node --check` 后跑全链路（分类/详情/播放/首字节）。
3. 只把**复核通过**的改动回归主订阅：
   - `sub-all.json` / `sub-live.json` / `sub-direct.json` / `sub-my-live.json`（按实测分流档增删/替换）；
   - 换 PY 必换文件名破缓存（如 `xxx-v2.py`），重算 32 字节无换行 `.md5`；
   - 同步更新 `flclash-tvbox.yaml`、`rules/*`、落地页卡片；
   - wrangler 部署 Pages → 线上逐字节回读 → `check_publish.py --online` PASS。
4. 在 Issue 评论写清：采纳了哪几项、驳回了哪几项及原因、线上验收证据（条数/耗时/HTTP/门禁）；标签换 `status:review` 等主人验收。

## 5. 验收标准（可勾选）

- [ ] Muse 每轮报告覆盖 `sub-muse.json` 全部 82 个 key，含分级与证据
- [ ] 白名单/403 类零误删
- [ ] WorkBuddy 对每条改动有本地实测证据（中英文日志一起过滤）
- [ ] 主订阅回归后 4 份 JSON + `.md5`、FlClash 规则、落地页一致，门禁 PASS
- [ ] 结论如实分级「已验证 / 待验证 / 未解决」
- [ ] A1 后端、TG 频道、主代理凭证全程未被触碰

## 6. 禁忌

1. Muse 不访问 `tg.breakpoi8836.us.ci`、A1 服务器、Windows 本机、任何 `.env` / session / 凭证。
2. 凭证不写进 Issue 或本文件；独立体检出口凭证由 Muse 自行保管。
3. 不修改 `sub-all.json` / `sub-live.json` / `sub-direct.json` / `sub-my-live.json` / `flclash-tvbox.yaml` / `spider/tgspider-v23.js`（这些由 WorkBuddy 回归）。
4. 不静默搁置：遇阻塞显式换 `status:blocked` 并说明。
