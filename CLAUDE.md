# ko_02 每日动漫推荐：开发说明

本仓库是 Koishi v4 的机器人部署项目，主要业务插件是
`koishi-plugin-daily-animation-recommend` v6.4.0：接收 `recommend` 与 `ureview` 两个命令，
按推荐人的数据集返回推荐条目。机器人可接 QQ、Discord、Telegram、Kook 等平台，带网页控制台。

本文件只写改代码需要的信息。安装与使用见 `README.md`，开发辅助工具与它们的归属见
`docs/dev-tools.md`。

## 命令

```bash
yarn dev      # 开发启动，esbuild-register 与 yml-register 提供热重载
yarn start    # 生产启动
yarn build    # 构建，由 yakumo 依次执行 tsc、esbuild 与 client
yarn clean    # 清理构建产物
yarn new      # 在 external/ 下新建插件工作区
yarn setup    # 安装 external 插件依赖
yarn clone    # 克隆 external 插件依赖

# 插件自检（数据格式、查询逻辑、命令接线）
yarn workspace koishi-plugin-daily-animation-recommend test

# 发布插件到 npm
npm publish --workspace koishi-plugin-daily-animation-recommend --access public --registry https://registry.npmjs.org
```

## 目录结构

仓库使用 Yarn 4 workspaces，`package.json` 里声明的路径是 `external/*`、`packages/*` 与
`plugins/*`。只有 `external/daily-animation-recommend/` 有代码，`packages/` 与 `plugins/`
是留待以后使用的空目录。

```text
external/daily-animation-recommend/
├── src/              # 插件源码：core.ts（数据与查询）、index.ts（命令接线）
├── test/             # 数据自检与接线测试
├── data/             # 本地调试用的数据副本（不入库，也不进 npm 包）
├── lib/              # 构建产物（声明文件与 JS）
└── package.json      # koishi-plugin-daily-animation-recommend v6.4.0
```

## 插件源码

`external/daily-animation-recommend/src/` 下两个文件，合计不到 300 行：

| 文件 | 内容 |
| --- | --- |
| `core.ts` | 数据加载与查询：解析清单、字段映射、随机取条、按名称或别名查找。不依赖 Koishi，可直接测 |
| `index.ts` | 插件接线：配置项、两条命令、发封面、按清单修改时间重载数据 |

插件向 ctx 注册两个命令：

- `recommend <name:text>`：参数是推荐人名字（Bangumi 用户名、昵称或名单里的别名），从该
  推荐人的收藏里随机返回一部；名字不识别时返回可用列表。
- `ureview <title:text>`：「老悠神评」，按作品名称或别名查评论，别名命令 `review`。

插件在 `koishi.yml` 里以 `daily-animation-recommend:74mian: {}` 一行注册；
同一个插件在配置文件里被注册了很多次，数据按目录缓存，重复实例只解析一次。

构建产物 `lib/index.js` 约 10 KB：数据不在代码里。

## 推荐数据

数据与插件分开发布，包里只有 `lib/`。

- 生成：`sc_04` 的 `src/export_recommenders.py`，调用 Bangumi 接口，需要在本机开代理；
  名单在 `sc_04/bin/requirements/recommenders.json`，产出写在共享数据目录（`sc_04` 的
  `local.json` 里 `data_dir` 指定）下的 `recommend-data/`
- 线上位置：`C:\data\animation_daily_recommend_data\`，`instances\default\data\daily-animation-recommend`
  是指向它的目录链接，插件按实例 data 目录查找
- 格式：`index.json` 记录 id、昵称、别名、文件与条数，其余每个推荐人一个 JSON，一条一行
- 封面：Bangumi 图床在国内连不上，导出时已把地址换成图片代理 `https://wsrv.nl/?url=...&w=400`，
  由代理去取并缓存；要换代理改 `sc_04` 名单里的 `cover_mirror`
- 更新后不用重启：插件按 `index.json` 的修改时间判断是否重载

`老悠` 的数据已冻结，只在 `sc_04/bin/requirements/recommend-legacy/` 里维护，不再重新拉取。

## 插件系统

`koishi.yml` 里的插件按组归类：

| 组 | 内容 |
| --- | --- |
| `group:server` | HTTP 与 Satori 服务，端口 5140，冲突时顺延到 5149 |
| `group:basic` | 基础插件（admin、commands、help、rate-limit 等） |
| `group:console` | 网页控制台相关插件（market、config、sandbox、analytics 等） |
| `group:storage` | 数据库与本地资源；默认 SQLite，Postgres、MySQL、Mongo 的配置为注释状态 |
| `group:adapter` | 平台适配器，全部以 `~` 前缀禁用，默认不连接任何平台 |
| `group:develop` | HMR 插件，只在 `NODE_ENV=development` 时启用 |

`~` 前缀表示插件被禁用，去掉前缀即启用。

## 构建

`yakumo.yml` 定义的构建流程分三步：`tsc` 只输出声明文件（`emitDeclarationOnly: true`），
`esbuild` 通过 `yakumo-esbuild` 打包，`client` 通过 `@koishijs/client/lib` 打包控制台前端。

`tsconfig.json` 继承 `tsconfig.base.json`（ES2022、ESNext 模块、bundler 解析），路径别名把
`koishi-plugin-*` 与 `@koishijs/*` 映射到 `external/*`，便于在 monorepo 内直接引用插件源码。

## 数据与日志

SQLite 数据库在 `data/koishi.db`，日志写在 `data/logs/`，两者都不提交到仓库。

## CI/CD

`.github/workflows/` 下有四个工作流：`build.yml` 在发布时做跨平台构建（Windows、Linux、
macOS，amd64 与 arm64），并触发 Docker 构建；`docker.yml` 构建 Docker 镜像；`tag.yml` 管理
标签；`clean.yml` 清理构建缓存。同目录另有 `prepare`、`tag`、`upload` 等 shell 脚本。

## 项目根之外的配套数据

项目根之外还有一组配套数据，放在 `Koishi_data/` 目录下，本仓库位于其中的 `Recommend/`：

- `chat/`：雪城穗乃香的角色提示词 YAML，按日期分目录（如 `chat/07.16/穗乃香.yml`），属于
  提示词模板，不是源码；
- `推荐数据/`：各推荐人的动漫推荐原始 Excel 表格。这是插件早期数据来源，现在改为
  由 `sc_04` 的导出脚本从 Bangumi 接口拉取，表格只作对照；
- `运行资料/`：运行时的参考资料；
- `安装包/`：安装包。

## 约定

- 自定义插件按 `koishi-plugin-*` 命名，放在 `external/<名字>/` 下。
- 插件配置只写在 `koishi.yml`，控制台保存配置时改写这个文件。
- npm registry 用 `https://registry.npmmirror.com`，在 `.yarnrc.yml` 的
  `npmRegistryServer` 里设置。
- `.env` 设置 GitHub 与 Gravatar 的镜像地址；`NODE_ENV=development` 时启用 develop 组的
  HMR 插件。
- 数据与代码分开：推荐数据不进仓库、不进 npm 包，由 `sc_04` 的导出脚本生成后推到线上目录；
  插件只读文件，不联网。
- 一个仓库同时承担开发与日常使用，开发专用文件（工具、临时数据、本机配置）由 `.gitignore`
  排除，不另开镜像仓库。
