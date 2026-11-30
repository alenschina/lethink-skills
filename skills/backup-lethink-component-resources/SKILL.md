---
name: backup-lethink-component-resources
description: 为 Lethink CMS 建立组件资源快照与灾备恢复：从生产 dump 导出组件五件套及依赖数据到 Git 镜像仓，按原组件 id 恢复到空库，并做漂移巡检。适用于组件只存在于数据库、需要版本化/备份/恢复/校验的场景。
---

# 备份 Lethink 组件资源

组件五件套（`html/css/js/unit_json/deps_json`）长期只存在 `sys_component_resource.content`，后台保存是原地覆盖，没有历史；数据库损坏则组件源码不可重建。本技能把"当前生效的组件"导出成可 diff、可回滚的源码目录，并提供按原 id 写回空库的恢复路径。

目标形态固定为：**Git 存源码与版本，数据库是发布目标**。不要把组件改回文件存储运行——多节点一致性和运行目录权限问题会重新出现。

## 什么时候用

- 组件资源只在数据库、需要版本管理或灾备。
- 数据库出问题后要恢复组件库。
- 要检查后台是否绕过 Git 改了组件（漂移巡检）。
- 要给某个站点建立独立的组件快照仓库。

不适用：页面内容、页面快照、站点装配的备份——它们属于内容层，靠数据库备份。

## 输入：用户提供的 dump 要包含哪些表

无论自己执行 `mysqldump`，还是用户直接给一份现成的 SQL，先确认它包含下面 6 张表（表名前缀随环境，`atosa_` 或 `chint_website_cms_`）：

| 表 | 内容 | 缺失后果 |
| --- | --- | --- |
| `sys_component` | 组件元信息 | **必需**：缺了导不出组件 |
| `sys_component_resource` | 五件套正文 | **必需**：缺了没有源码可导出 |
| `sys_component_api` | 组件 → 接口绑定 | **必需**：缺了动态组件丢失数据源 |
| `sys_component_category` | 组件分类 | **必需**：缺了分类归属丢失（能导出，但 `categories.json` 为空） |
| `sys_file` | 被引用素材的元数据 | 缺了 `assets.json` 降级，恢复后素材只剩数字 id |
| `api`（`<前缀>api`） | 接口定义 | 缺了 `apis.json` 降级，动态组件恢复后 `api_id` 悬空 |

**不要**包含 `sys_page_component`、`sys_template_component`、`sys_component_page_binding`——页面内容、页面快照、站点装配属于内容层，混进来会让快照仓变成半个数据库。

收到 dump 先核对表清单：

```bash
grep '^CREATE TABLE' dump.sql | sed 's/CREATE TABLE `\([^`]*\)`.*/\1/'
```

缺表时的处理：前四张任一缺失，直接让用户补 dump；`sys_file` / `api` 缺失可以先导出，但必须在交付里写明"素材/接口未导出，恢复不完整"，不要静默降级。

自己 dump 时用：`--single-transaction --no-tablespaces --skip-triggers --set-gtid-purged=OFF --default-character-set=utf8mb4 --complete-insert`，表名不带前缀。

## 先确认环境

1. 确认代码库有这两个命令：

   ```bash
   php think list | grep -E 'component:(export|apply)'
   ```

   没有时先看同级是否有已移植的代码库（正泰 `chint.website.backend`、银都 `cms_backend`），把 `app/command/ComponentExport.php`、`ComponentApply.php` 与 `config/console.php` 的注册行移植过来。两个命令只依赖框架，不依赖具体业务类。

2. 确认表前缀与库名，二者必须匹配，否则导出读不到表：

   ```bash
   grep -E '^(DB_NAME|DB_PREFIX)' .env
   ```

   已知差异：银都生产库用 `chint_website_cms_`，本地 `atosa_`；正泰生产与本地都是 `chint_website_cms_`。

## 三个场景

| 场景 | 触发 | 核心命令 |
| --- | --- | --- |
| A 留档 | 发版前 / 每周 / 首次建仓 | `component:export --db=<临时库> --out=<快照目录>` |
| B 恢复 | 数据库损坏、换环境、误删 | `component:apply --from=<快照目录> --db=<空库> --mode=restore` |
| C 巡检 | 定时 / 怀疑后台直改 | `component:export --check`（差异退出码 1） |

详细步骤：[生产 dump 与导出](references/dump-and-export.md)、[恢复到空库](references/restore.md)、[镜像仓与定时任务](references/snapshot-repo.md)。

## 场景 A：导出留档

1. 生产只读 dump **6 张表**：`sys_component`、`sys_component_resource`、`sys_component_api`、`sys_component_category`、`sys_file`、`api`。不要 dump `sys_page_component`、`sys_template_component`、`sys_component_page_binding`。
2. 导入临时库。**生产前缀与本地不同时，导入后用 `RENAME TABLE` 改成 `.env` 的前缀**，不要用 sed 批量替换 SQL——组件内容里可能出现同名字符串。
3. 导出：

   ```bash
   php think component:export --db=<临时库> --out=<快照目录> --clean
   ```

4. 看告警：缺资源（无 JS 的静态组件属正常）、非法 JSON（历史脏数据）、`sys_file`/`api` 表不可读（dump 漏表，恢复会缺素材或接口定义）。
5. 提交到镜像仓，commit message 带 dump 文件名与 `content_digest`。

`manifest.json` 不含时间戳，内容没变不会产生提交。

## 场景 B：恢复到空库

```bash
php think component:apply --from=<快照目录> --db=<空库> --dry-run
php think component:apply --from=<快照目录> --db=<空库> --mode=restore
php think component:export --db=<空库> --out=<快照目录> --check
```

第三条是验收：用恢复库比原始快照目录，不写文件。**不做这一步就等于没验证。**

`restore` 遇到已存在的 id 会中止并整体回滚；更新已有库用 `--mode=upsert`。

## 场景 C：巡检

```bash
php think component:export --check
```

差异会逐条指出：资源被改、`meta.json`（改名/分类/启停/预览图）被改、分类/素材/接口变化、数据库已删的组件目录、数据库新增未导出的组件。发现后台直改后：确认改动是否有意 → 重新导出提交（或按需用旧快照 `--mode=upsert` 回滚单个组件）。

## 不能碰的边界

- **恢复只覆盖组件库**，不含页面与快照。别向用户承诺"git clone 就能重建站点"。
- **素材只有元数据**（`assets.json` 存 url/路径/尺寸），文件本体在 CB/对象存储，需要那份存储独立备份。
- **必须保留组件 id**：页面快照与站点装配都靠 `component_id` 关联，恢复不能重新分配 id。
- **不要导出到人工维护的组件素材仓库**（如银都 `yindu-component-materials`，其结构是 `<id>_<名称>/{component.*, origin.*}`），会覆盖人工内容。
- **签名 URL 会进 Git**：`assets.json` 或组件源里可能出现 `OSSAccessKeyId`/`Signature`，恢复需要它，但要限制仓库访问范围。

## 常见事故

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 导出 0 个组件 | 导入库的前缀与 `.env` 的 `DB_PREFIX` 不一致 | `RENAME TABLE` 改前缀后重导 |
| `restore` 报 `已存在 id=…` | 目标库非空 | 换空库，或 `--mode=upsert` |
| 恢复后 `--check` 报素材/接口不一致 | dump 漏了 `sys_file` 或 `api` 表 | 补 dump 重跑 |
| `component` 命名空间不存在 | 命令未注册 / 配置缓存 / 分支不对 | 查 `config/console.php`，`php think clear` |
| 中文变问号 | 导入缺字符集参数 | 加 `--default-character-set=utf8mb4` |
| 恢复后页面仍是旧组件 | 页面快照未重建 | 快照属于内容层，需重建页面或从 DB 备份恢复 |

关键记忆点：**JSON 资源以规范形式（紧凑 JSON）导出与回写**，语义一致但字节可能与库内不同；因此校验按结构比对，不看原始字节。

## 交付

报告四组数字：组件数、资源文件数、分类数、素材/接口解析数（含 `missing_ids`）。说明快照存放路径、是否已建 Git 仓库与远端、`--check` 结果。恢复演练要写清：写入行数、耗时、`--check` 是否一致。

若只导出未恢复，明确写出"尚未验证恢复"；若恢复未校验，不得表述为"已可灾备"。数据问题（悬空 `api_id`、非法 JSON、缺表）单独列出，不要混在"成功"里。
