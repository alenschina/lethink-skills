# Lethink Skills

为 Lethink CMS 开发提供的 Agent Skills，可安装到 ZCode、Codex、Trae、Qoder、OpenCode 等编程助手，帮助你根据业务需求创建和排查动态组件、备份与恢复组件资源，以及把测试环境的数据清洗成可导入生产空库的初始化基线。

## 可用技能

| 技能 | 用途 |
| --- | --- |
| [create-lethink-dynamic-component](skills/create-lethink-dynamic-component/SKILL.md) | 基于静态 HTML 或业务需求创建动态组件，输出 `unit_json` 和动态 HTML，支持产品/文章列表、产品详情子列表及配置式留资表单，接入产品编辑 Tab，并排查数据请求、字段绑定、验证码和管理入口问题 |
| [backup-lethink-component-resources](skills/backup-lethink-component-resources/SKILL.md) | 把只存在数据库里的组件五件套与依赖数据导出为可 diff 的 Git 快照，按原组件 id 恢复到空库，并做漂移巡检；覆盖生产 dump、前缀差异、镜像仓与恢复演练 |
| [cms-prod-baseline](skills/cms-prod-baseline/SKILL.md) | 把测试环境 dump 清洗成生产初始化基线 SQL：临时库隔离、改表前缀、清空站点与站群残留、导出回放校验；固化空库导入、管理员初始化、体检口径与 OSS 资源域名迁移 |

## 安装

先安装 Node.js 22.20+、npm（包含 npx）和 Git，并确保能访问仓库。默认源是 [GitHub](https://github.com/alenschina/lethink-skills)，内网环境可改用其他 Git 源（见下文）。无需手动克隆仓库。

在终端执行以下命令，以安装到 ZCode 为例：

```bash
npx skills@latest add alenschina/lethink-skills --skill create-lethink-dynamic-component --agent zcode --global
```

需要组件资源备份技能时，把 `--skill` 换成对应名称。两个技能也可以分别安装：

```bash
npx skills@latest add alenschina/lethink-skills --skill backup-lethink-component-resources --agent zcode --global
```

使用其他平台时，将 `--agent zcode` 替换为表中的对应参数。Trae 和 Qoder 请按实际使用的国内版或国际版选择。

| 平台 | 安装参数 |
| --- | --- |
| ZCode | `--agent zcode` |
| Codex | `--agent codex` |
| Trae 国际版 | `--agent trae` |
| Trae 国内版 | `--agent trae-cn` |
| Qoder 国际版 | `--agent qoder` |
| Qoder 国内版 | `--agent qoder-cn` |
| OpenCode | `--agent opencode` |

`--global` 表示安装到用户级目录，可在多个项目中使用。如果只想在某个项目中使用，先进入该项目目录，再去掉 `--global` 执行安装命令。安装器会处理各平台的技能目录，详见 [支持的平台列表](https://github.com/vercel-labs/skills#supported-agents)。

如果你使用 SSH 访问 GitHub，可改用以下命令，并按需替换 Agent 参数：

```bash
npx skills@latest add git@github.com:alenschina/lethink-skills.git --skill create-lethink-dynamic-component --agent zcode --global
```

### 使用其他 Git 源（Gitee 等）

内网或无法访问 GitHub 时，改用 Gitee 镜像 `le-think/lethink-skills`，必须写完整 Git 地址：

```bash
# SSH（私有仓库推荐，使用本机 SSH key）
npx skills@latest add git@gitee.com:le-think/lethink-skills.git --skill create-lethink-dynamic-component --agent zcode --global

# HTTPS（需先配置 Git 凭据或 token）
npx skills@latest add https://gitee.com/le-think/lethink-skills.git --skill create-lethink-dynamic-component --agent zcode --global
```

任何 Git 托管都能用这种方式：GitLab、Azure Repos、自建 Git 服务同理，把地址换成对应的完整 Git URL 即可。

注意三点：

- **不能用 `owner/repo` 简写**。那种写法只识别 GitHub，其他托管平台必须写完整 Git 地址。
- 换源后要确认 `skills-lock.json` 里记录的是新地址；从 GitHub 装过的需要先 `npx skills remove <skill>` 再按新源重装，否则 `skills update` 仍会回 GitHub。
- 私有仓库要求本机已配好该平台的凭据：SSH 用对应 key，HTTPS 用 credential helper 或 token，否则 clone 会失败。

非 GitHub 源没有 `skills find` 检索、GitHub tree 直链等 GitHub 专属能力，但 `add` / `update` / `remove` 都正常。

若安装时提示没有仓库访问权限，请先确认对应平台的账号权限，以及 Git 凭据或 SSH 密钥配置。

## 使用

1. 在编程助手中打开实际的 Lethink 应用项目，让它能够读取相关前后端代码。
2. 刷新并启用已安装的技能。ZCode 的入口为“设置 → 技能”；其他平台按各自的技能管理方式操作。
3. 在对话中指定技能名称，并描述组件布局、业务字段和数据用途。

如果已有原始静态 HTML markup，可以同时提供代码、附件或文件路径；技能会优先沿用现有结构完成动态化。未提供时，编程助手会询问是否有现成 markup；没有也可以根据需求及项目已有样式约定生成 HTML。关联的 CSS、已有 JS 和页面截图可一并作为输入提供。表单还应说明输入字段、必填规则、验证码要求及提交数据用途；技能会先核对已有表单能力。

默认输出为 `unit_json`、动态 HTML、后台配置和验证步骤。CSS、JS 原样沿用，不作为新增输出；技能会核对兼容性，发现需要改动时说明原因和范围。用户要求增加产品编辑 Tab 或复用已有产品数据时，也会完成必要的表单、保存和详情接口接入，具体见[产品详情组件接入指引](skills/create-lethink-dynamic-component/references/product-detail-content.md)。

例如：

```text
请使用 create-lethink-dynamic-component 技能，帮我创建一个两层产品分类动态组件。

页面按一级分类展示卡片：
- 一级分类包含名称、说明文案和展示图片。
- 每个一级分类下面展示二级分类名称，点击后跳转到对应的产品列表。
- 分类信息需要在站点的内容管理中维护。

请先核对当前项目的数据接口和站点隔离方式，判断是否适合复用现有产品分类数据，
再提供完整的 unit_json、动态 HTML，以及后台配置和验证步骤。
请沿用已有 CSS、JS，不新增或改动样式和脚本。
```

ZCode 也可以通过 `$create-lethink-dynamic-component` 指定技能，再填写需求。具体调用方式参见 [ZCode Skill 文档](https://zcode.z.ai/cn/docs/skill)。

生成结果后，按步骤在 CMS 中创建组件、挂载到测试页面、录入内容并检查展示效果。使用技能仍需要相应的 CMS 账号和站点操作权限。

如果编程助手未识别技能，先检查安装时选择的平台和安装范围，再刷新技能列表并确认已启用。

## 更新

批量更新已安装的技能：

```bash
npx skills@latest update
```

按提示选择用户级或项目级安装范围。该命令会更新所选范围内的全部技能，包括从其他仓库安装的技能。

如果只想更新本仓库的动态组件技能，以用户级安装为例：

```bash
npx skills@latest update create-lethink-dynamic-component --global
```

从 Gitee 镜像安装的技能同样用 `update` 原地更新，它会按 `skills-lock.json` 记录的源地址拉取。

如果当初安装在项目内，请先进入该项目目录，将 `--global` 改为 `--project` 再执行。

更新后刷新编程助手中的技能列表。更多选项参见 [skills 更新命令说明](https://github.com/vercel-labs/skills#skills-update)。
