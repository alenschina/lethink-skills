---
name: cms-prod-baseline
description: 当需要把 Lethink CMS 测试环境的 SQL dump 清洗成"可导入生产空库"的初始化基线时使用，也用于重出一版基线、核对清洗规则是否跟得上 dump 结构、排查导入后的体检告警。首次加载先做输入盘点（缺什么问什么），再按临时库隔离、改前缀、空站点清洗、导出校验、bootstrap 建站与 OSS 资源迁移的顺序执行。
---

# CMS 生产基线（测试 dump → 生产初始化 SQL）

目标产物是一份**空站点**基线：平台菜单/权限模板/组件/标准模型/级联/敏感词齐全，站点、页面、内容、运行时菜单、正泰（或其他站群）残留一律清零；导入生产空库后由 bootstrap 建管理员、后台人工建站。

核心原则：**测试库、生产库都不当加工场**。所有清洗在一份临时库里做完再导出。

## 启动：先采集输入，再动手

本技能是**交互式**的：先用一轮问答把输入盘点清楚，再按流水线执行。不要在没有 dump 路径、
临时库和目标前缀的情况下开始任何写库动作。

1. 先自动读能读的：dump 路径与旧前缀、当前后端代码库与分支、`.env` 现值、本机 MySQL 容器。
2. 把「已知 / 待确认 / 缺失」列成一张表给用户，**只问缺的**，一次最多 4 项，能给默认值的直接给默认值。
3. 阻断项（dump、代码、临时库、生产前缀）缺失时，只做只读步骤（导入临时库、dry-run），不 `--apply`。
4. 每个 `--apply` 前把 dry-run 的计数摘要贴给用户确认；导出后给 sha256 与校验结果。

问题怎么分批、每批给什么默认值、哪些算阻断项，见 [输入采集](references/intake.md)。

用户如果第一句话就把范围说全（dump、前缀、站点策略、是否去 `C_`、是否清 CB/特赞、模板库、临时库），
就可以跳过第 2 批提问，只确认剩余阻断项后开工。典型开场：

```text
用 cms-prod-baseline：dump 是 db/yindu-dump-cms_group_db-202611301411.sql，前缀 atosa_，
空站点首发，组件去 C_，清 CB/特赞，模板库清空，临时库用本机容器。
```

## 先要齐的输入

1–3 缺了开不了工；4–6 在导出与上线前必须补齐；7–10 可以与出包并行准备。

| # | 输入 | 说明 |
|---|---|---|
| 1 | 测试环境 dump 文件 | 记下来源库名、导出时间；dump 里的表前缀（站群 dump 常见 `chint_website_cms_`） |
| 2 | **与 dump 对齐的后端代码版本** | 清洗规则、导出/体检命令都在代码里；dump 比代码新会漏表，反之报错 |
| 3 | 一台 MySQL 8.0+ 实例 + 两个空库 | 一个加工库、一个校验库；账号要能建表/删表/建库 |
| 4 | 生产表前缀 | 例：银都是 `atosa_` |
| 5 | 生产 OSS：bucket、region、对外域名 | 域名可以是 CDN；决定 `db:assets-rehost --to-host` |
| 6 | 源 OSS 的**读权限** | dump 只有 URL 没有文件，`static/`、`abc/`、`uploads/` 的对象要单独搬 |
| 7 | 管理员初始化账号 | 用户名/类型/密码；密码由执行人现场给，不写进任何文件 |
| 8 | 站点策略 | 推荐空站点首发；要保留/克隆某站点则改 `--keep-sites` |
| 9 | 生产 `.env` 值 | 库、Redis、`CMS_ADMIN_ORIGIN`/`CORS_ALLOW_ORIGIN`、`SITE_PUBLISH.*`、`STORAGE.DEFAULT_DOMAIN`、`FILE_ASSET.OSS_DOMAIN`、SPA 入口、邮件/SMS/SSO |
| 10 | 回滚口径 | 备份放哪、`zzb_*` 保留多久、导入窗口 |

需要业务确认的清理边界（默认值已按银都场景给好）：

- 品牌枚举只保留哪个值（`brand_color=1` 等）
- 组件名是否去掉 `C_` 前缀（**前提：代码已兼容两种写法**，先 grep 验证）
- CB/特赞（`tezign_*`、`CB`/`tezign` 菜单）清不清 —— 项目完全不用时加 `--purge-cb`；默认保留（其他项目可能在用）
- 模板库清不清 —— 站群专题模板默认全清，生产重建
- 多语言是否启用（决定 `name_en`/`title_en` 与翻译表要不要当基线）
- 是否有数据源指向独立库（dump 不含那些物理表，生产要单独建库授权）

详细采集方式和判断依据见 [输入清单](references/inputs.md)。

## 流水线

全程 5 步，全部在临时库上跑；每步都有 dry-run。

```bash
# 0) 临时库 + 环境隔离：ThinkPHP 用 PHP_ENV_NAME 加载 .env.<name>，不碰本地 .env
mysql atosa_prep < 测试dump.sql
# .env.prep：DB_NAME=atosa_prep、DB_PREFIX=旧前缀、[CACHE] REDIS_SELECT=隔离的库号
PHP_ENV_NAME=prep php think db:rename-prefix --from=<旧前缀> --to=<生产前缀> --apply --yes   # 例 atosa_
sed -i '' 's/^DB_PREFIX = .*/DB_PREFIX = <生产前缀>/' .env.prep

# 1) 空站点清洗（先看 dry-run 数字，再 apply）
PHP_ENV_NAME=prep php think db:cleanup --empty-sites --strip-component-prefix --purge-deleted --drop-tables
PHP_ENV_NAME=prep php think db:cleanup --empty-sites --strip-component-prefix --purge-deleted --drop-tables --apply --yes
#   项目完全不用 CB/特赞时，两条命令都再加 --purge-cb

# 2) 复核：必须归零，归零说明基线是 cleanup 的不动点
PHP_ENV_NAME=prep php think db:cleanup --empty-sites --strip-component-prefix --purge-deleted --drop-tables

# 3) 导出 + 回放校验（不依赖 mysqldump）
PHP_ENV_NAME=prep php think db:baseline-export --out=runtime/atosa_baseline.sql \
  --verify --verify-db=zz_baseline_verify

# 4) 空库导入 + 体检
mysql --default-character-set=utf8mb4 atosa_prod < runtime/atosa_baseline.sql
php think db:baseline-check --allow-empty      # 期望 0 错误，警告都是"预期缺口"

# 5) 生产初始化：建管理员 → 后台建站 → 资源迁移 → 体检
php think db:bootstrap-admin --username=sysdev --password='<现场给>' --account-type=system_dev \
  --with-username=admin --with-password='<现场给>' --with-realname='站群管理员' --purge-others --apply --yes
php think db:baseline-check --site-id=<站点ID>
```

命令逐条说明、预期输出与参数含义见 [流水线](references/pipeline.md)。

## 验收口径（不看死数字，看不动点）

dump 每次都在变，行数不能当断言。用这些判据：

1. `db:cleanup` 第二次跑 = **0 行待删 / 0 组件待去前缀 / 0 张待 DROP**
2. `db:baseline-export --verify` = **回放后 95 张表行数全部一致**
3. `db:baseline-check --allow-empty` = **0 错误**；警告只应是：无站点、角色 0、无管理员、模板库 0、资源仍指向非生产 OSS
4. 引用完整性 9 项全 OK（菜单→模型、角色菜单、权限模板、页面父级、挂载、绑定、组件五类资源、unit_json、快照）
5. 导入后的库：`AUTO_INCREMENT=` 0 处、无 `zzb_` 表、无旧前缀表名、无旧前缀列注释
6. 建站探针：`DeptService::add()` 拿到 `id=1`，自动生成 6 个默认页（首页/头部/底部/侧边栏/搜索/详情）
7. 代码语义：`ProductService::productCenterComponentIdSet()` 去 `C_` 后仍返回 6 个组件 id

量级参考（银都 20261130 那一版）：95 张表 / 7,477 行 / 9 模型 / 40 接口 / 664 菜单 / 47 组件 / 128 媒体 / 0 管理员。换项目或换 dump 后数字会变，判据仍是上面 7 条。

## 最容易踩的坑

| 坑 | 现象 | 处理 |
|---|---|---|
| 写死模型/菜单/接口 id | 换一版 dump 后漏删，`cleanup` 数字变小但不报错 | 规则一律按 `table_name` / path 家族识别 |
| `model_id IS NULL` 的基础菜单 | `model_id = 0` 匹配不到，`NOT(...)` 又是 NULL 不删 | 用 `IFNULL(model_id,0)=0`，且空集合哨兵用 `-1` 不用 `0` |
| 清理后跑第二遍汇总变负数 | `SKIP` 的 -2 被计入 | 汇总只累加 `max(0, rows)` |
| 切库不清 Redis | 新库是空的，接口却返回旧库数据 | 切库必须 `FLUSHDB`；本地验证用独立 `REDIS_SELECT` |
| 页面实例固化旧 OSS 域名 | 组件资源替换了，页面还是旧图 | `unit_json` 会复制组件默认值，**先替换域名再建站/挂组件** |
| `--to-host` 带协议 | 变成 `https://https://...` | 只填裸域名，命令是字符串替换 |
| 只搬图片 | 组件 css/js/字体 404 | `static/component/**` 一起搬，按前缀复制保持 key |
| 导出包带测试凭据 | 生产上传静默写到测试 bucket | 导出默认清空 `sys_config_storage` 凭据（`--keep-storage-credentials` 可关） |
| `docs/` 被 gitignore | 报告写了但没进版本库 | 文档放 `cms_backend/docs/`（本仓库惯例），或另存仓库外 |
| 直接加工测试/生产库 | 不可逆 | 只在临时库 apply；apply 前先看 dry-run |

更多症状与修复见 [坑与排查](references/pitfalls.md)。

## 交付物

1. 基线 SQL（放 `db/`，命名 `<前缀>_baseline_empty_site_<日期>.sql`，附 sha256）
   与[验收回执](references/receipt-template.md)（表数/行数/sha256/体检结论/待办）
2. 重出报告（放 `cms_backend/docs/`）：输入 dump、规则变化、前后计数、验证记录、已知遗留
3. Runbook 更新（`docs/生产环境初始化Runbook.md`）：数字、空站点流程、OSS 迁移、bootstrap 说明
4. 代码改动清单（`DbCleanup` / `DbRenamePrefix` / `DbBaselineExport` / `DbBaselineCheck`），未提交时明确告知

## 规则跟不上 dump 时的处理

`db:cleanup` 的规则是**数据驱动**的（按表名/路径家族），dump 结构升级后：

1. 先比对新旧 dump 的表清单与 DDL（`information_schema` 或直接 diff `CREATE TABLE`）
2. 跑 `db:cleanup --json`，看哪些规则的 `rows` 从 0 变正、哪些表出现 `SKIP 表不存在`
3. 新增正泰族表/菜单路径/接口前缀时，补进对应的常量数组，**不要写死 id**
4. 用"从全新临时库一次跑完"的方式复跑，确认与上一版产物只差元数据时间戳
