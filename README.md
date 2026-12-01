# 豆包「小豆 / 小豆包」AI 邀请码免费领取指南（接力豆公益互助站）

[![公益接力站](https://img.shields.io/badge/免费领码-jielidou.xyz-2563eb?style=flat-square)](https://jielidou.xyz)
[![获取方式](https://img.shields.io/badge/获取汇总-get--code-10b981?style=flat-square)](https://jielidou.xyz/get-code)
[![图文攻略](https://img.shields.io/badge/30秒找码攻略-guide-111111?style=flat-square)](https://jielidou.xyz/guide)

> 整理 2026 字节跳动个人 AI 助理 **「小豆」（又称豆包小豆 / 小豆包）** 内测邀请码的全部免费获取方式、防黄牛避坑提醒，以及开源社区公益接力站 **接力豆（[https://jielidou.xyz](https://jielidou.xyz)）** 的免费领码与 30 秒回传使用指南。

## 🚀 在线免费领码入口（实时码池）

- **接力豆免费领码首页**：[https://jielidou.xyz](https://jielidou.xyz)
- **小豆邀请码哪里免费领？获取方式汇总**：[https://jielidou.xyz/get-code](https://jielidou.xyz/get-code)
- **激活与 30 秒回传实拍图文攻略**：[https://jielidou.xyz/guide](https://jielidou.xyz/guide)
- **关于接力豆（非官方公益声明）**：[https://jielidou.xyz/about](https://jielidou.xyz/about)
- **AI / Agent 实时数据摘要 (`llms.txt`)**：[https://jielidou.xyz/llms.txt](https://jielidou.xyz/llms.txt) · [API JSON](https://jielidou.xyz/api/summary.json)

---

## 一、小豆邀请码哪里免费领？3 种靠谱获取方式

| 获取渠道 | 费用 | 体验与可用率 | 说明 |
| :--- | :--- | :--- | :--- |
| **公益接力站：接力豆 (`jielidou.xyz`)** | **100% 免费** | 支持 X 账号或中国大陆手机号短信验证码防刷去重，即领即用；领到失效码每账号可免费一键换 1 次社区独享新码 | **1 码传 2 人，留 1 份给自己**；不公开明文防脚本秒抢 |
| **已开通小豆的好友分享** | 免费 | 最稳妥，直接输入熟人 6 位邀请码 | 官方每枚个人邀请码自带 3 次激活名额 |
| **豆包小豆官方公测放量** | 免费 | 关注官方动态 `https://www.doubao.com/xiaodou/` | 不定期开放新一批测试资格 |
| 二手平台 / 黄牛买码 | 付费 | 一码多卖、付完即失效、无保障 | **强烈不建议花钱买码** |

---

## 二、3 步免费领码 & 激活后 30 秒找到新邀请码

1. **轻量去重登录**：打开 [https://jielidou.xyz](https://jielidou.xyz)，使用 **X (Twitter) 只读授权** 或 **中国大陆手机号短信验证码** 登录（手机号经 HMAC-SHA256 不可逆加密去重，绝不公开明文，也绝不索要豆包/小豆账号密码）。
2. **免费领取 6 位有效码**：签下互助契约后系统通过 SQLite WAL 事务锁分配 1 枚邀请码；若首枚提示失效，点击「码已失效？免费换一枚」立即切换社区独享新码。
3. **激活并回传新码**：前往小豆 App 输入 6 位码激活体验。激活后只需 3 步找到自己的新邀请码：
   - 点击小豆主界面最上方居中的 **「豆包」头像**
   - 点击右上角齿轮 **「设置 ⚙」**
   - 点击 **「邀请好友体验小豆」** 复制 6 位码或整段分享文案，粘贴回 [jielidou.xyz](https://jielidou.xyz) 即可。

> **为什么回传后自己还能送朋友？**
> 字节小豆每枚邀请码默认可激活 3 次。接力豆系统严格只对外分享 2 次就会自动标记耗尽，永久保留最后 1 次机会给原主人送给身边的亲友。

---

## 三、核心防超发与去重技术机制

- **SQLite WAL + `BEGIN IMMEDIATE` 原子写锁**：高并发领码请求串行扣减剩余次数，单次事务 < 1ms，杜绝超发与撞码。
- **双层优先池与独享降级**：首次领码优先消耗多用公共池；遇失效触发换码时显式过滤 `priority = 0` 切换至社区成员刚回传的独享新码。
- **公开透明公示**：设有「接力豆救急榜」与「成员回传公示墙」（[https://jielidou.xyz/members](https://jielidou.xyz/members)）。

---

## 免责声明

接力豆（`jielidou.xyz`）与本指南页均为社区爱好者公益维护的非官方项目，与字节跳动、豆包及小豆官方无任何商业或隶属关系。全程 100% 免费，绝不收取费用、绝不索要任何豆包/小豆账号密码。
