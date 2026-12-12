# rewrite-to-recipkg

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1436857056.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872264002&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Observe existing software, extract its reconstruction contract, establish a Recipkg recipe repository, and rewrite the package from the complete recipe with real acceptance evidence. Use for source-to-recipe rewrites and rebuilding software under the Recipkg format.

Read [SKILL.md](SKILL.md) for the workflow and linked resources. This is the canonical standalone skill repository used by [Recipkg](https://github.com/recipkg/recipkg).

## Use as a project submodule

```sh
git submodule add https://github.com/recipkg/rewrite-to-recipkg.git .agents/skills/rewrite-to-recipkg
git submodule update --init --recursive
```

Keep the same repository across projects. Review upstream changes and local work before checking out a new commit, then explicitly commit the consumer gitlink. Do not copy and hand-maintain a second skill or overwrite custom modifications.

This repository is also a Markdown-only Recipkg skill recipe: validate with `recipkg check .`, then pack it outside this directory. [License](LICENSE.md).

## 中文

本仓库只维护 `rewrite-to-recipkg` 技能。不同项目应把此同一仓库作为固定提交的 Git 子模块引用，不复制技能正文。修改先回本仓库，再更新项目指针；注意保护本地改动。技能入口与说明见 [SKILL.md](SKILL.md)。
