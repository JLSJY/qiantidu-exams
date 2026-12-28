# 给上传 AI 的任务说明：千题渡 5000 套试卷库（独立仓库 qiantidu-exams）

你好！请把这份压缩包解压后的**全部内容**上传到 GitHub 仓库 **`JLSJY/qiantidu-exams`** 的**根目录**（这是专门放试卷的独立仓库，不要传到软件仓库 `JLSJY/jlsjy-App-2`）。

## 目标目录结构（重要：直接放根目录，不要再多套一层文件夹）
上传并 push 到 `main` 分支后，仓库 `JLSJY/qiantidu-exams` 根目录必须长这样：
```
JLSJY/qiantidu-exams/
  ├── .nojekyll                      （压缩包里已带，保持存在，跳过 Jekyll）
  ├── index.json                     （总索引，total = 5000，直接在最外层！）
  ├── 教材与基准说明.md
  ├── 护理/
  │     ├── 基础卷/护理基础卷001.json ...（共 30 个中文专业文件夹）
  │     ├── 提高卷/...
  │     └── 冲刺卷/...
  ├── 药学/
  └── ……合计 30 个中文专业文件夹 + 5000 个试卷 .json 文件
```
⚠️ 不要把解压出来的内容再套进 `paper-bank/` 文件夹，也不要只上传 zip 不解压。压缩包里的 `.nojekyll` 是隐藏文件，复制时注意不要漏掉（可用 `git add -A` 全部加入）。

## 上传步骤（一次提交推完最稳）
1. 如果 `JLSJY/qiantidu-exams` 已存在：先 `git clone` 或 `git pull origin main` 拉到本地，确认 `main` 分支。
2. 把压缩包解压出的所有文件（`index.json`、`.nojekyll`、30 个中文专业文件夹、说明文档）复制到该仓库根目录。
3. 一次提交推送：
   `git add -A && git commit -m "上传5000套试卷库（30个专业）" && git push origin main`
   请不要分专业、分批次多次 push（一次推完避免 Pages 几十次排队部署）。5000 个 JSON 压缩后 git 体积不大，push 时耐心等待。
   若 macOS 操作，保持 git 默认 `core.precomposeunicode=true`（文件名保持 NFC）。

## 开启 GitHub Pages（推荐开启，App 会优先走 Pages 下载，速度更稳）
本仓库必须为 **Public（公开）**（已确认是公开仓库）。
- 网页操作：打开 `https://github.com/JLSJY/qiantidu-exams` → `Settings` → 左侧 `Pages` → `Build and deployment` 下 `Source` 选 **`Deploy from a branch`** → `Branch` 选 **`main`** 和 **`/(root)`** → 点 `Save`。
- 若你有仓库管理权限的 token/gh CLI，也可执行：
  `gh api -X POST repos/JLSJY/qiantidu-exams/pages -f source[branch]=main -f source[path]=/`
  （如果提示已存在 pages site 报错 409，忽略即可，或改用 `PUT` 确认 branch=main, path=/）

## 上传完成后自检（必须全部通过再回复用户）
GitHub Pages 首次开启并部署约需 1～3 分钟；raw 直连通常在 push 后 1 分钟内生效（App 内置了 Pages → raw → 镜像三线路自动切换，即使 Pages 还没生效也能下载）。
1. **raw 自检（最先通）**：
   `curl -sL https://raw.githubusercontent.com/JLSJY/qiantidu-exams/main/index.json`
   期望返回 JSON，`total` 为 `5000`，`papers` 数组长度也是 5000。
   抽查试卷：
   `curl -sL "https://raw.githubusercontent.com/JLSJY/qiantidu-exams/main/%E6%8A%A4%E7%90%86/%E5%9F%BA%E7%A1%80%E5%8D%B7/%E6%8A%A4%E7%90%86%E5%9F%BA%E7%A1%80%E5%8D%B7001.json"`
   期望返回 JSON 且 `questions` 数组长度为 50。
2. **Pages 自检（开启 Pages 并等部署完成后）**：
   `curl -sI https://jlsjy.github.io/qiantidu-exams/index.json`
   期望返回 HTTP 200，响应头含 `access-control-allow-origin: *`。
   `curl -sL https://jlsjy.github.io/qiantidu-exams/index.json | python3 -c "import sys,json; d=json.load(sys.stdin); assert d['total']==5000; print('Pages index OK, total=5000')"`
3. 若返回 404，优先检查：① 是不是多套了一层文件夹（比如传成了 `xxx/index.json` 或 `paper-bank/index.json`）；② Pages 是否选了 `main` 分支的 `/(root)`；③ Actions 里 `pages-build-deployment` 是否跑完。

## 边界提醒（重要）
- **只操作 `JLSJY/qiantidu-exams` 这一个仓库**。绝对不要往软件仓库 `JLSJY/jlsjy-App-2` 推送这 5000 个文件或修改它的代码，软件更新由主开发者单独处理。
- 试卷索引中 `url` 字段是相对于仓库根目录的相对路径（如 `护理/基础卷/护理基础卷001.json`），App 会自动拼上 `https://jlsjy.github.io/qiantidu-exams/` 请求，请严格按上述根目录结构放置，不要修改 `index.json` 里的 `url` 字段。
