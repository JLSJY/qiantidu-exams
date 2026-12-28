# 千题渡 · 公开试卷资源库

这是「千题渡」App 的公开试卷资源仓库，专门存放可直接下载、导入 App 的试卷文件，与 App 打包仓库 [`JLSJY/jlsjy-App-2`](https://github.com/JLSJY/jlsjy-App-2) 分开维护。

- 仓库地址：<https://github.com/JLSJY/qiantidu-exams>
- 在线目录页（启用 GitHub Pages 后）：<https://jlsjy.github.io/qiantidu-exams/>

## 当前状态

仓库骨架已经搭好，**首批试卷尚未上传**。`papers/` 目录和试卷清单 `catalog.json` 已预留，后续按下面的约定往里加卷即可。

## 目录约定

```text
papers/
  <试卷ID>/
    paper.docx     # Word 版，可直接在千题渡 App 里导入
    paper.txt      # 纯文字版（可选）
catalog.json       # 试卷清单，供网页和 App 读取
README.md
```

`catalog.json` 里每套试卷对应一条记录，示例：

```json
{
  "id": "example",
  "title": "示例试卷",
  "subject": "计算机",
  "tags": ["期末", "选择题"],
  "file": "papers/example/paper.docx",
  "txt": "papers/example/paper.txt",
  "questions": 60,
  "hasAnswers": true,
  "size": 12345,
  "sha256": "……",
  "updatedAt": "2026-12-28"
}
```

目前 `papers` 是空数组，等你把试卷放进来。

## 怎么下载和使用

1. 在仓库的 `papers/<试卷ID>/` 目录找到试卷文件。
2. 点开 `paper.docx`，用「Download / Raw」下载到本机。
3. 打开千题渡 App → 题库 → 导入试卷 → 选择刚下载的 Word / JSON 文件。
4. 核对预览后保存。

后续会接入 App 内的在线试卷库：App 读取 `catalog.json`，自动从 GitHub 和备用镜像下载试卷，不再需要手动找文件。

## 收录规则

- 只收录自制、已获授权，或明确允许公开传播的试卷。
- 不收录有版权、内部资料或含个人隐私的试卷。
- 上传前请核对题目、答案和解析。
- 如发现侵权内容，请通过仓库的 Issue 联系删除。

## 维护约定

- 新增试卷：在 `papers/<试卷ID>/` 放入文件，并在 `catalog.json` 的 `papers` 数组中追加一条记录。
- 试卷 ID 用小写英文、数字和短横线，例如 `bigdata-final-a`。
- 每次更新后把改动提交到 `main` 分支。
- 本仓库只存试卷，不存 App 源码、签名密钥、Token 或用户数据。
