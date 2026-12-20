# ai-workspace · AI 文件中转仓

给 AI 用的公开文件仓库：把「AI 做出来的成品/源码」和「你喂给 AI 的原始文件」都放进来。
仓库是 **公开的**，任何 AI 只要拿到链接就能直接读取/下载，**不需要登录 GitHub**。

> 写入（上传/修改/删除）只能由仓库主人 `shuoye414` 登录后完成——这是 GitHub 的硬规则，公开仓库不允许匿名写入。

## 仓库链接

| 用途 | 链接 |
| --- | --- |
| 仓库主页（看目录） | https://github.com/shuoye414/ai-workspace |
| 总索引（给 AI 先读这个） | https://raw.githubusercontent.com/shuoye414/ai-workspace/main/index.md |
| 目录树 API（免登录 JSON） | https://api.github.com/repos/shuoye414/ai-workspace/git/trees/main?recursive=1 |

## 目录约定

```
projects/     AI 产出的成品、源码、文档（一个项目/一次任务 = 一个文件夹，保留原始目录结构）
uploads/      你投喂给 AI 的原始文件（保持原文件名，不改动）
index.md      总索引：每个文件一行，写清楚是什么、在哪
README.md     本说明
```

命名建议：
- 项目文件夹：`projects/2026-12-20_项目名/`
- 原始文件：`uploads/2026-12-20_一句话说明/原文件名`

## 每次任务结束后怎么存（3 步）

1. 把 AI 产出的整个文件夹放进 `projects/`，新建一个带日期和名字的文件夹；
2. 把这次发给 AI 的原始文件放进 `uploads/`，同样按日期建文件夹；
3. 在 `index.md` 里补几行索引，然后提交（commit + push）。

### 方式 A：网页拖拽（最省事）

1. 打开 https://github.com/shuoye414/ai-workspace
2. 点 **Add file → Upload files**
3. 把文件/整个文件夹拖进去（网页支持拖文件夹），填写提交说明后 **Commit changes**
4. 要放进子目录：先点进 `projects/` 或 `uploads/`，再拖

> 网页上传单个文件上限 100MB，仓库建议控制在 1GB 以内。

### 方式 B：命令行（本机已克隆好，位于 `C:\Users\33074\ai-workspace`）

```bash
cd C:\Users\33074\ai-workspace
git add -A
git commit -m "add 2026-12-20 项目名"
git push
```

## 下次问 AI 时怎么用（直接复制这段）

```
我的文件仓库在 https://github.com/shuoye414/ai-workspace
请先读取 https://raw.githubusercontent.com/shuoye414/ai-workspace/main/index.md 看里面有哪些文件，
再按需要从里面的链接下载/读取文件，然后继续做。
做完的新产物我自己会再传回仓库。
```

## 给 AI / 抓取工具看的直链规则

- 看文件目录（网页）：`https://github.com/shuoye414/ai-workspace/tree/main/<路径>`
- 看单个文件（网页，带行号）：`https://github.com/shuoye414/ai-workspace/blob/main/<路径>`
- 取原始内容（纯文本，推荐给 AI）：`https://raw.githubusercontent.com/shuoye414/ai-workspace/main/<路径>`
  - 例：`https://raw.githubusercontent.com/shuoye414/ai-workspace/main/index.md`
- 列全仓库文件（JSON，免登录）：`https://api.github.com/repos/shuoye414/ai-workspace/git/trees/main?recursive=1`
- 二进制文件（zip/图片/文档）：raw 直链同样可下载

更新说明：文件改完 push 后链接**不变**，下次 AI 抓取就是新版；raw 链接可能有几分钟缓存。

## 注意

- **公开仓库**：不要放密码、Token、身份证件、客户数据等敏感内容；必须放就先脱敏/打码。
- **匿名只能读不能写**：想看 AI 直接帮你 commit 到仓库，只能把 token 发给它（风险高，不建议）。
- 不建议把 `git` 打包成大文件塞仓库（超过 50MB 的单个文件建议用网盘或 Release 附件）。
