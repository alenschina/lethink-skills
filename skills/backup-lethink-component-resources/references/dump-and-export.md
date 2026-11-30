# 生产 dump 与导出

## 1. 确定 dump 范围

只 dump 组件及其依赖，**不要** dump 页面内容表。

| 表 | 作用 | 导出去向 |
| --- | --- | --- |
| `sys_component` | 组件元信息 | `<id>/meta.json` |
| `sys_component_resource` | 五件套正文 | `<id>/index.html` 等 5 个文件 |
| `sys_component_api` | 组件 → 接口绑定 | `<id>/meta.json` 的 `apis` |
| `sys_component_category` | 分类树 | `categories.json` |
| `sys_file` | 被引用素材的元数据 | `assets.json` |
| `api` | 接口定义 | `apis.json` |

`api` 是项目自己的表名（带前缀即 `chint_website_cms_api` / `atosa_api`），不是 `sys_api`。

**不要 dump**：`sys_page_component`、`sys_template_component`、`sys_component_page_binding`——页面内容、页面快照、站点装配，属于内容层。

用户直接给 dump 时，先核对表清单再往下走：

```bash
grep '^CREATE TABLE' dump.sql | sed 's/CREATE TABLE `\([^`]*\)`.*/\1/'
```

对照结果决定处理方式：

| 情况 | 处理 |
| --- | --- |
| 缺 `sys_component` / `sys_component_resource` / `sys_component_api` | 无法导出，让用户补 dump |
| 缺 `sys_component_category` | 能导出，但分类归属丢失；建议补 |
| 缺 `sys_file` / `api` | 可先导出，交付时明确写"素材/接口未导出，恢复不完整" |
| 混入了页面三表 | 忽略即可，不要导出到快照 |

## 2. dump 命令

```bash
mysqldump -h HOST -u USER -p \
  --single-transaction --no-tablespaces --skip-triggers \
  --set-gtid-purged=OFF --default-character-set=utf8mb4 --complete-insert \
  DB_NAME sys_component sys_component_resource sys_component_api \
          sys_component_category sys_file api \
  > components_$(date +%Y%m%d_%H%M).sql
```

表名不带前缀，mysqldump 会补。托管库常见报错 `Access denied; you need PROCESS privilege` 由 `--no-tablespaces` 解决；`--set-gtid-purged=OFF` 解决 GTID 库的导入限制。

## 3. 导入临时库

```bash
mysql -uroot -e "
  DROP DATABASE IF EXISTS components_tmp;
  CREATE DATABASE components_tmp DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
  GRANT ALL PRIVILEGES ON components_tmp.* TO 'USER'@'%';
  FLUSH PRIVILEGES;"

mysql -uUSER -p --default-character-set=utf8mb4 --max-allowed-packet=256M components_tmp < components_YYYYMMDD_HHMM.sql
```

`--max-allowed-packet` 不够时，大 dump 的 extended insert 会报 `MySQL server has gone away`。

## 4. 前缀不一致时改名

生产库与本地 `.env` 的 `DB_PREFIX` 可能不同（例：银都生产 `chint_website_cms_`、本地 `atosa_`）。导入后的表名必须与 `.env` 一致，否则导出会读到 0 个组件。

用 `RENAME TABLE` 精确改名，**不要** `sed 's/old_prefix/new_prefix/g'` 改整个 SQL——组件 HTML/CSS/JS 内容里可能出现同名字符串，sed 会连内容一起改坏。

```sql
RENAME TABLE
  old_prefix_sys_component          TO new_prefix_sys_component,
  old_prefix_sys_component_resource TO new_prefix_sys_component_resource,
  old_prefix_sys_component_api      TO new_prefix_sys_component_api,
  old_prefix_sys_component_category TO new_prefix_sys_component_category,
  old_prefix_sys_file               TO new_prefix_sys_file,
  old_prefix_api                    TO new_prefix_api;
```

## 5. 导出

```bash
php think component:export --db=components_tmp --out=<快照目录> --clean
```

| 参数 | 说明 |
| --- | --- |
| `--db` | 只覆盖库名，host/user/pass 仍取 `.env` |
| `--out` | 导出目录，默认 `runtime/component_export`；相对路径按仓库根解析 |
| `--clean` | 删除库里已不存在的组件目录 |
| `--id` | 只导指定组件，必须显式给 `--out`，防止覆盖全量快照 |
| `--check` | 只比对不写文件，差异退出码 1 |
| `--raw-json` | JSON 保留库内原始字节（默认格式化，便于 diff） |

## 6. 输出与告警

目录结构：

```
<out>/
├── manifest.json      组件清单 + content_digest / category_sha256 / asset_sha256 / api_sha256
├── categories.json
├── assets.json
├── apis.json
└── <id>/
    ├── index.html  style.css  script.js  unit.json  deps.json  meta.json
```

告警处理：

| 告警 | 含义 | 处理 |
| --- | --- | --- |
| `缺少 active 资源：js` | 组件确实没有该类型 | 正常 |
| `unit_json 不是合法 JSON` | 库内数据已损坏 | 记录组件 id 单独修 |
| `sys_file 表不可读` / `api 接口定义表不可读` | dump 漏表 | 补 dump，否则恢复缺素材/接口 |
| `N 个引用 id 在 sys_file 中不存在` | 组件引用了已删素材 | 记录，按需清理 |

## 7. 确定性

`manifest.json` 不含时间戳；同样的库导出两次，整树 sha256 不变。`content_digest` 只随组件资源变化——可用于判断"这次 dump 到底有没有变"，也可用于 commit message。
