# Lethink Skills

面向 Lethink CMS 的 Agent Skills，可安装到 ZCode、Codex、Trae、Qoder、OpenCode 等编程助手。三个技能分别覆盖：**造组件**、**备份组件**、**出生产基线**。

## 技能一览

| 技能 | 解决什么 | 典型说法 |
| --- | --- | --- |
| [`create-lethink-dynamic-component`](skills/create-lethink-dynamic-component/SKILL.md) | 基于静态 HTML 或业务需求生成可录入 CMS 的动态组件：`unit_json` + 动态 HTML，沿用已有 CSS/JS；覆盖产品/文章列表、产品详情子列表、配置式留资表单、产品编辑 Tab，并排查数据绑定与提交问题 | "帮我做一个两层产品分类组件" |
| [`backup-lethink-component-resources`](skills/backup-lethink-component-resources/SKILL.md) | 把只存在数据库里的组件五件套与依赖数据导出成可 diff 的 Git 快照，按原组件 id 恢复到空库，并做漂移巡检 | "把组件导出成快照并验证恢复" |
| [`cms-prod-baseline`](skills/cms-prod-baseline/SKILL.md) | 把测试环境 dump 清洗成可导入生产空库的初始化基线：临时库隔离、改前缀、空站点清洗、导出回放校验、bootstrap 与 OSS 资源迁移 | "出一版生产初始化基线" |

## 安装

### 环境

Node.js 22.20+、npm（含 npx）、Git，以及能访问仓库的网络（GitHub 或 Gitee）。

### 从 GitHub 安装（默认）

一次装齐三个技能；只装其中一个，保留对应的 `--skill` 即可：

```bash
npx skills@latest add alenschina/lethink-skills \
  --skill create-lethink-dynamic-component \
  --skill backup-lethink-component-resources \
  --skill cms-prod-baseline \
  --agent zcode --global
```

GitHub 走 SSH 时，把源换成 `git@github.com:alenschina/lethink-skills.git` 即可，其余参数不变。

### 从 Gitee 或其他 Git 源安装

内网或无法访问 GitHub 时用 Gitee 镜像，**必须写完整 Git 地址**：

```bash
# SSH（私有仓库推荐，使用本机 SSH key）
npx skills@latest add git@gitee.com:le-think/lethink-skills.git \
  --skill backup-lethink-component-resources --agent zcode --global

# HTTPS（需先配置 Git 凭据或 token）
npx skills@latest add https://gitee.com/le-think/lethink-skills.git \
  --skill backup-lethink-component-resources --agent zcode --global
```

GitLab、Azure Repos、自建 Git 服务同理，把地址换成对应的完整 Git URL。

- **不能用 `owner/repo` 简写**：那种写法只识别 GitHub。
- 非 GitHub 源没有 `skills find` 检索和 GitHub tree 直链，但 `add` / `update` / `remove` 都正常。
- 私有仓库要求本机配好该平台的凭据（SSH key 或 credential helper / token），否则 clone 失败。

### 平台参数

把命令里的 `--agent zcode` 换成对应参数；Trae 和 Qoder 按实际使用的国内版或国际版选择。

| 平台 | 参数 |
| --- | --- |
| ZCode | `--agent zcode` |
| Codex | `--agent codex` |
| Trae 国际版 | `--agent trae` |
| Trae 国内版 | `--agent trae-cn` |
| Qoder 国际版 | `--agent qoder` |
| Qoder 国内版 | `--agent qoder-cn` |
| OpenCode | `--agent opencode` |

`--global` 表示安装到用户级目录，多个项目都能用；去掉它则装进当前项目（先进入项目目录）。安装器会处理各平台的技能目录，详见 [支持的平台列表](https://github.com/vercel-labs/skills#supported-agents)。

### 安装后

在编程助手中刷新并启用技能（ZCode 的入口是「设置 → 技能」）。未识别时见[常见问题](#常见问题)。

## 使用

1. 在编程助手中打开**实际项目**，让它能读到前后端代码。
2. 刷新并启用已安装的技能。
3. 点名技能并描述任务。ZCode 也可以直接用 `$<技能名>` 指定，具体见 [ZCode Skill 文档](https://zcode.z.ai/cn/docs/skill)。

三个技能都要求相应的 CMS 账号与站点操作权限；技能产出的是配置、代码和步骤，最终的建组件、挂载、录入内容仍需在 CMS 里完成。

### create-lethink-dynamic-component — 造组件

- **适用**：新组件、设计稿动态化、排查组件的数据绑定 / 请求 / 表单问题。
- **准备**：原始静态 HTML（可选）、关联 CSS/JS、页面截图；表单另需说明字段、必填规则、验证码要求和提交去向。没有原稿也能做，技能会先问。
- **产出**：`unit_json`、动态 HTML、后台配置和验证步骤。CSS/JS 原样沿用，需改动时会说明原因和范围；涉及产品编辑 Tab 或复用产品数据时，会一并完成必要的数据接入。
- **过程**：先读原稿、相邻实现和真实接口，确认字段、维护入口与数据归属再动手；空文件会先确认是否尚未保存。
- **示例**：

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

### backup-lethink-component-resources — 备份组件

- **适用**：组件只在数据库、需要版本化 / 灾备 / 巡检。
- **准备**：能执行 `php think` 的代码库；生产 dump，需包含下面 6 张表（表名前缀随环境，`atosa_` 或 `chint_website_cms_`）。

  | 表 | 内容 | 缺失后果 |
  | --- | --- | --- |
  | `sys_component` | 组件元信息 | **必需**：缺了导不出组件 |
  | `sys_component_resource` | 五件套正文 | **必需**：缺了没有源码可导出 |
  | `sys_component_api` | 组件 → 接口绑定 | **必需**：缺了动态组件丢失数据源 |
  | `sys_component_category` | 组件分类 | **必需**：缺了分类归属丢失（`categories.json` 为空） |
  | `sys_file` | 被引用素材的元数据 | 缺了 `assets.json` 降级，恢复后素材只剩数字 id |
  | `api`（`<前缀>api`） | 接口定义 | 缺了 `apis.json` 降级，动态组件恢复后 `api_id` 悬空 |

  **不要**包含 `sys_page_component`、`sys_template_component`、`sys_component_page_binding`（页面内容、页面快照、站点装配属于内容层）。拿到的 dump 先核对 `grep '^CREATE TABLE' dump.sql`：缺前四张任一，让用户补 dump；缺 `sys_file` / `api` 可以先导出，但要在交付里标注“素材/接口未导出，恢复不完整”。

- **产出**：快照目录（`<id>/{index.html,style.css,script.js,unit.json,deps.json,meta.json}`，根目录另有 `manifest.json`、`categories.json`、`assets.json`、`apis.json`）、恢复演练结果和 `--check` 校验结论。
- **过程**：核对 dump 表清单与表前缀 → 导入临时库（前缀不一致用 `RENAME TABLE`）→ 导出并与快照仓比对 → 建空库 `component:apply --mode=restore` → `component:export --check --out=<快照目录>` 反向校验。只导出未恢复时会明确标注“尚未验证恢复”。
- **示例**：

  ```text
  请使用 backup-lethink-component-resources 技能，把正泰组件导出成快照并验证恢复。

  dump 用 DB/chint-dump-chint_website_cms-202611301348.sql，
  快照目录是 Codebase/chint.website.components.resource，恢复演练用空库。
  ```

### cms-prod-baseline — 出生产基线

- **适用**：把测试环境数据清洗成可导入生产空库的初始化 SQL；重出一版，或核对清洗规则是否跟得上 dump 结构。
- **准备**：项目根目录（能读到 `db/` 和 `cms_backend/`）、测试 dump，以及范围决策（表前缀、站点策略、清理边界、临时库）。
- **产出**：基线 SQL、表数 / 行数、sha256、回放校验结果和验收回执；生产 OSS、管理员账号等信息可以出包后再补。回执模板见 [`references/receipt-template.md`](skills/cms-prod-baseline/references/receipt-template.md)。
- **过程**：先做输入盘点、探测旧前缀与 `.env`，再确认站点策略和清理边界；每个写库动作都会停下等确认，导出后给出行数与回放校验结果。
- **示例**：

  ```text
  请使用 cms-prod-baseline 技能：dump 是 db/yindu-dump-cms_group_db-202611301411.sql，
  前缀 atosa_，空站点首发，组件去 C_，清 CB/特赞，模板库清空，临时库用本机容器。

  先做输入盘点，缺的信息一次问完；每个 --apply 前贴 dry-run 结果给我确认；
  导出后给 sha256 和回放校验结果。
  ```

## 更新与卸载

```bash
# 更新全部已安装技能（按提示选全局或项目范围）
npx skills@latest update

# 只更新本仓库的某一个技能
npx skills@latest update backup-lethink-component-resources --global

# 卸载
npx skills@latest remove backup-lethink-component-resources
```

更新按 `skills-lock.json` 里记录的源地址拉取，从 Gitee 装的就走 Gitee。如果换过源，需要先 `remove` 再按新地址重装，否则 `update` 仍会回旧源。

装在项目里的技能，把 `--global` 换成 `--project`，或先进入项目目录。更多选项见 [skills 更新说明](https://github.com/vercel-labs/skills#skills-update)。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 编程助手没识别到技能 | 确认安装时选的平台参数与实际助手一致、安装范围（全局/项目）正确，然后刷新技能列表 |
| 安装报没有仓库访问权限 | 检查对应平台的账号权限，以及 SSH key、credential helper 或 token 配置 |
| `update` 后又变回 GitHub 源 | `skills-lock.json` 记的是旧地址，先 `remove` 再按新源重装 |
| 装到了错误的范围 | 项目内安装要去掉 `--global`；全局安装则在任意目录执行 |

## 仓库结构

```
skills/<技能名>/
├── SKILL.md        技能说明（frontmatter 的 name/description 决定识别与触发）
├── agents/         各平台的展示配置
├── references/     按需加载的细节文档与模板
└── scripts/        可选的校验脚本
```

## 参考

- [skills CLI 文档](https://github.com/vercel-labs/skills)
- [Agent Skills 规范](https://agentskills.io)
