# 输入清单与采集方式

## A. 必须（缺了跑不动）

### A1. 测试环境 dump

```bash
# 确认来源、表数与前缀分布
head -5 dump.sql                      # Host / Database
grep -c '^CREATE TABLE' dump.sql
grep '^CREATE TABLE' dump.sql | sed 's/CREATE TABLE `//' | cut -d_ -f1-2 | sort | uniq -c
```

要记录：dump 文件名、来源库名、导出时间、表数、前缀。前缀会作为 `db:rename-prefix --from` 的参数。

### A2. 与 dump 对齐的后端代码

清洗规则（正泰模型/菜单/接口家族）、导出实现、体检项都在 `cms_backend/app/command/` 里。
对不齐的表现：

- dump 有新表，但 `db:cleanup` 没有对应规则 → dry-run 里出现意料之外的保留数据；
- dump 缺表，`db:cleanup` 报 `SKIP 表不存在`；
- 新 dump 加了列（如 `name_en`），旧导出命令不认识 → 导出报错或丢列。

对齐方法：比对 dump 的 `CREATE TABLE` 清单与当前代码里引用到的表名（`app/service`、`app/model`），
再用一条 `db:cleanup` dry-run 看规则命中数是否和上次量级一致。

### A3. MySQL 与临时库

- MySQL 8.0+（`utf8mb4` / `utf8mb4_0900_ai_ci`）；dump 可能来自更高版本，但 DDL 通常兼容。
- 两个空库：**加工库**（导入 dump、跑改名前缀和清洗）+ **校验库**（`--verify-db`，回放产物比对行数）。
- 账号要有 `CREATE/DROP/ALTER/INSERT/DELETE`，以及建库权限（校验库可直接预建再授权）。
- 磁盘：dump 的 2–3 倍（加工库 + 备份表 + 产物）。`zzb_*` 备份表和原库同尺寸。

### A4. 生产表前缀

例 `atosa_`。改名前缀后所有 `atosa_*` 表、`.env` 的 `DB_PREFIX`、库内标识列
（`sys_datasource.prefix`、`sys_dict_sql.table_name`、`api_table.table_name`、`api_field.field`）
以及列注释都要跟着改，`db:rename-prefix` 会一次做完。

### A5. 生产 OSS

| 项 | 用途 |
|---|---|
| bucket 名 | 对象落点；`sys_config_storage.bucket`、`db:assets-rehost --to-bucket` |
| region / endpoint | `sys_config_storage.region`；内网走 endpoint 时可省流量 |
| 对外域名（CDN 或 OSS endpoint） | `db:assets-rehost --to-host`（**裸域名，不带协议**）、`STORAGE.DEFAULT_DOMAIN`、`FILE_ASSET.OSS_DOMAIN` |

注意：`--to-host` 是字符串替换，带 `https://` 会拼成 `https://https://...`；旧地址本来就是 https，替换后仍是 https。

### A6. 源 OSS 读权限

dump 只存 URL，不存文件。需要能读**所有**出现过的源 bucket：

```bash
# 盘点库里出现过的存储域名与对象数
grep -oiE 'https?://[a-z0-9.-]+\.(aliyuncs\.com|lethink\.net)[^"'"'"' )]*' dump.sql \
  | sed -E 's#https?://([^/]+)/.*#\1#' | sort | uniq -c
```

本项目实测两类前缀要搬：

- `static/component/**`（css / js / 字体 / 依赖库 / 示例图，**不只是图片**）+ `static/static/component/js/**`
- `abc/images/**`（`sys_file` 的组件预览图，库里存的是相对 key）
- 可能还有 `uploads/**`（组件引用的上传件）和 `static/component/lib/pdfjs/**`

### A7. 管理员账号

生产不继承测试账号（`db:cleanup --empty-sites` 会删掉全部管理员和个人快捷方式）。
建议一次性建两个：

| 账号 | 类型 | 用途 |
|---|---|---|
| `sysdev` | `system_dev` | 系统设置、菜单、接口、数据源、默认角色权限 |
| `admin` | `super_admin` | 客户站群管理员：站点、页面、内容、组件、留资 |

密码 6–32 位、至少三类字符，由执行人现场输入，**不要写进脚本或文档**。

### A8. 站点策略

- **空站点首发（推荐）**：`--empty-sites`，生产后台人工建站；首个站点 `id=1`。
- 保留某站点：`--keep-sites=<id>`，会连带保留该站内容、模型、接口、页面——只有确实要搬测试内容时才用。

## B. 生产 `.env`（导入后必须改）

| 键 | 说明 |
|---|---|
| `DB_*` / `DB_PREFIX` | 生产库与 `atosa_` |
| `REDIS_*` | 生产 Redis；**切库必须 `FLUSHDB`**，缓存键只带 `site_id` 不带库名 |
| `CMS_ADMIN_ORIGIN` / `CORS_ALLOW_ORIGIN` | 后台域名；前后端分离时必须填完整 origin，不能 `*` |
| `CMS_FRONTEND_INDEX_FALLBACK` | 后台 SPA 入口兜底，仅特定部署形态需要 |
| `STORAGE.DEFAULT_DOMAIN` | 存储行缺 domain 时的兜底（`SysConfigStorage`） |
| `FILE_ASSET.OSS_DOMAIN` | 生成文件 URL 用（`FileAssetUrlService`） |
| `SITE_PUBLISH.*` | 产物仓库、站点根目录、部署 hook |
| `ALIYUN_SMS` / 邮件 / SSO / 微信 | 第三方凭据 |
| `APP_DEBUG` | 生产必须 `false` |

## C. 业务边界（需要拍板）

| 决策 | 默认 | 影响 |
|---|---|---|
| 品牌枚举保留值 | 只留本项目品牌（如 `1`） | 组件/模板的 `brand_color`、前端下拉 |
| 是否去组件名 `C_` 前缀 | 去，但**先 grep 验证代码已兼容** | 老代码按 `C_XXXX` 识别组件，未适配会静默失效 |
| CB / 特赞 | 项目不用时清（`--purge-cb`） | `tezign_*` 表已 DROP；菜单/权限节点共 7 条，清掉后后台不再出现 `特赞接口` 目录 |
| 模板库 | 全清 | 站群专题模板不可复用，生产重建 |
| 多语言 | 随 dump 保留列，不做翻译数据 | 影响 `name_en`/`title_en` 与翻译表 |
| 敏感词 / 地区级联 | 保留 | 留资表单与发布前检测依赖 |
| 独立数据源库 | 生产单独建库授权 | dump 不含那些物理表，`sys_model.table_name` 会悬空 |

## D. 回滚

| 对象 | 位置 |
|---|---|
| 清洗前全量 | 建议 `db/<库名>_pre_cleanup.sql`（仓库外） |
| 被删行 | 加工库里的 `zzb_*` 表（`db:cleanup` 自动建） |
| 被 DROP 表结构 | `runtime/cleanup_backup/schema_<ts>.sql` |
| 域名替换 | `zzb_rh_*` 表（`db:assets-rehost` 自动建） |
| 旧 `.env` | 切生产前备份一份，回滚时还原并 `FLUSHDB` |
