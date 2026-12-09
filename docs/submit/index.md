---
title: Submit a GitHub repository
description: How to get a course-note repository or a tool listed on this site.
sidebar_label: Submit a repository
slug: /submit/repository
---

# <Bi en="Submit a GitHub repository" zh="提交 GitHub 仓库" />

<Bi en="Westlake Drawer now accepts two kinds of submissions: a PDF uploaded directly to Course Notes, or an existing public GitHub repository. This page covers the repository listing flow." zh="Westlake Drawer 现在接受两种提交：直接上传到 Course Notes 的 PDF，或已有的公开 GitHub 笔记仓库。本页说明仓库收录流程。" />

<Bi en="If you want to upload a PDF instead, use the [PDF upload page](/submit/upload)." zh="如果你想直接上传 PDF，请使用[PDF 上传页](/submit/upload)。" />

## <Bi en="What we list" zh="我们收录什么" />

- <Bi en="Course notes for a course at Westlake University, kept in a public GitHub repository." zh="西湖大学某门课程的笔记，放在公开的 GitHub 仓库里。" />
- <Bi en="A tool you maintain, or one whose author has agreed to be listed." zh="你自己维护的工具，或作者同意被收录的工具。" />

## <Bi en="What we do not list" zh="我们不收录什么" />

- <Bi en="Problem sets, solution keys, and past exam papers are not accepted for now. A dedicated section for these is planned for a later release." zh="题集、答案册与往年试题目前暂不接收；后续会开设专门分区处理这些内容。" />
- <Bi en="Instructor slides, handouts, or recordings uploaded without written permission." zh="未经书面许可上传的教师课件、讲义或录音。" />
- <Bi en="Private repositories, credentials, or anything containing personal data." zh="私有仓库、凭据，或任何含个人数据的内容。" />

## <Bi en="Check before you submit" zh="提交前请确认" />

<Bi en="Your repository should already have:" zh="你的仓库应当已经具备：" />

- <Bi en="a `LICENSE` file with a named licence (MIT and CC BY are common; 'no licence' means nobody may reuse it);" zh="带有明确许可的 `LICENSE` 文件（常见的是 MIT 与 CC BY；没有许可意味着任何人都不能二次使用）；" />
- <Bi en="a `README.md` that says what the notes cover and how to build or read them;" zh="说明内容范围与编译/阅读方式的 `README.md`；" />
- <Bi en="sources plus, where possible, a compiled PDF;" zh="源文件，并尽量附上编译好的 PDF；" />
- <Bi en="no personal data: no student IDs, no email lists, no grades." zh="不含个人数据：没有学号、邮箱名单与成绩。" />

<Bi en="If the notes follow a course, name the course and the term (for example, *Calculus, 2025–2026*) so we can place them under the right subject." zh="如果笔记对应某门课，请写明课程与学期（例如 *Calculus, 2025–2026*），方便我们放到正确的学科下。" />

## <Bi en="GitHub workflow" zh="GitHub 提交流程" />

1. <Bi en="Fork `westlake-drawer/notes-index` and create a branch for your change." zh="Fork `westlake-drawer/notes-index`，并为这次改动新建一个分支。" />
2. <Bi en="Add or update the note set under `docs/notes/<subject>/<course>/<term>/<author>/index.md`, and declare the PDF in its frontmatter." zh="在 `docs/notes/<subject>/<course>/<term>/<author>/index.md` 添加或更新笔记集，并在 frontmatter 中声明 PDF。" />
3. <Bi en="Run `npm test`, `npm run build`, and `git diff --check`; then open a pull request against `main`. After merge, publish updates the catalog and matches repository contributions to your GitHub login." zh="运行 `npm test`、`npm run build` 和 `git diff --check`，然后向 `main` 开 pull request；合并并发布后，目录会更新，仓库贡献会按 GitHub 登录名匹配到个人贡献页。" />

<Bi en="Maintainers are students doing this in their own time; nothing here is a service-level promise. Corrections and updates afterwards go through the same pull-request flow." zh="维护者是利用自己时间做这件事的学生，这里没有任何服务等级承诺。之后的更正与更新同样走 pull request 流程。" />

## <Bi en="Rights" zh="权利" />

<Bi en="By submitting you confirm you have the right to publish the content, and you accept the" zh="提交即表示你确认有权发布这些内容，并接受" /> [<Bi en="contributor licence" zh="贡献者许可" />](/legal/cla)<Bi en=". Notes that reproduce instructor material without permission will be removed on request — see" zh="。未经许可转载教师材料的笔记会在收到请求后移除，见" /> [<Bi en="takedown" zh="侵权处理" />](/legal/takedown).
