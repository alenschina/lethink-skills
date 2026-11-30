# 流水线：逐条命令与预期输出

所有命令在 `cms_backend/` 下执行；`php think` 通过容器或本机 PHP 均可。

> 下文用银都的取值举例（前缀 `atosa_`、库 `atosa_prep`），换项目时替换成自己的前缀与库名。

## 0. 临时库与环境隔离

ThinkPHP 的 `App::loadEnv()` 支持 `.env.<name>`：设置 `PHP_ENV_NAME=<name>` 时只加载该文件，
**不加载 `.env`**。用它把加工环境与本地开发环境彻底隔开。

```bash
# 加工库、校验库
CREATE DATABASE atosa_prep DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE zz_baseline_verify DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

# 导入 dump（大文件走 stdin，避免拷进容器）
mysql --default-character-set=utf8mb4 atosa_prep < dump.sql

# 复制 .env → .env.prep，只改三项
#   DB_NAME     = atosa_prep
#   DB_PREFIX   = <旧前缀>
#   [CACHE] REDIS_SELECT = <独立的库号，避免和开发缓存串>
```

`.env.*` 通常已在 `.gitignore` 里，不会误提交。

## 1. 改表前缀

```bash
PHP_ENV_NAME=prep php think db:rename-prefix --from=<旧前缀> --to=atosa_           # dry-run
PHP_ENV_NAME=prep php think db:rename-prefix --from=<旧前缀> --to=atosa_ --apply --yes
```

一次做三件事：

1. 批量 `RENAME TABLE`（实测 133 张）；
2. 修复以文本形式引用旧前缀的标识列：`sys_datasource.prefix`、`sys_dict_sql.table_name`、
   `api_table.table_name`、`api_field.field`；
3. 修复列注释里的旧表名（`COLUMN_COMMENT`），并按 information_schema 重建 `MODIFY COLUMN`。

其余文本列（如审计日志）只提示不自动改，需要人工确认。
`--update-env` 可顺带把 `.env` 的 `DB_PREFIX` 改掉（备份 `.env.bak.prefix`）。

完成后把 `.env.prep` 的 `DB_PREFIX` 也改成新前缀。

复核：`SELECT COUNT(*) FROM information_schema.tables WHERE table_name LIKE '<旧前缀>%'` 应为 0。

## 2. 空站点清洗

```bash
PHP_ENV_NAME=prep php think db:cleanup --empty-sites --strip-component-prefix --purge-deleted --drop-tables
#   项目完全不用 CB/特赞（Tezign 内容库集成）时追加 --purge-cb
```

`--purge-cb` 只删菜单层的集成入口（`特赞接口` 目录、`CB-sso认证`/`CB-配置`/`CB-保存选中的资产`、
`特赞文章导入` 等权限节点，实测 7 条），不动代码：`app/controller/tezign/`、`app/model/tezign/`、
前端 `src/components/tezign/`、`.env` 的 `[CB]` 段都保留，代码移除是独立项目。

先读 dry-run 输出，重点看四块：

| 输出块 | 判读 |
|---|---|
| `合计待删 N 行（M 条规则）` | 量级应与上一次同数量级；突增说明规则或 dump 变了 |
| `软删行物理清除：T 张表，共 R 行` | 测试环境长期积累，通常上万 |
| `待 DROP 正泰专属表` | 站群专属表（`site54_*`/`exhibition_*`/`shadow_asset_*`/`tezign_*`/`component_runtime_*`） |
| `识别为 ... 正泰专属全局模型 / 正泰基础菜单 / 正泰专属接口` | id 列表；核对数量与内容是否符合预期 |

确认后加 `--apply --yes`。执行时会：

- 按表建 `zzb_*` 回滚备份表（大表会慢，属正常）；
- 单事务内 DELETE；
- 把被 DROP 的表结构写到 `runtime/cleanup_backup/schema_<ts>.sql`；
- 剪掉 `sys_default_role_permission.rules_json` 里已不存在的菜单 id。

**必须再跑一次 dry-run**，要求 `0 行 / 0 组件 / 0 张待 DROP`。不归零说明规则有漏，回第 1 步查。

## 3. 导出基线

```bash
PHP_ENV_NAME=prep php think db:baseline-export --out=runtime/atosa_baseline.sql \
  --verify --verify-db=zz_baseline_verify
```

命令默认行为：

- 排除 `zzb` 表；
- `CREATE TABLE` 去掉 `AUTO_INCREMENT=n`，空库导入后首个站点就是 `id=1`；
- 字符串单行转义，语句以 `;\n` 结尾，便于回放；
- **清空 `sys_config_storage` 的 AK/SK/bucket/domain/endpoint**（`--keep-storage-credentials` 可关），
  基线不携带测试云凭据；导入后未填生产值前上传会直接失败，而不是静默写到测试 bucket。

`--verify` 把产物回放进校验库、逐表比对行数，**校验不通过不要拿去生产**。导出是纯 PHP 实现，不依赖 `mysqldump`。

## 4. 空库导入与体检

```bash
CREATE DATABASE cms_group_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
mysql --default-character-set=utf8mb4 cms_group_db < atosa_baseline.sql
```

```bash
php think db:baseline-check --allow-empty
```

预期 `0 错误`，警告只应是：

1. `sys_dept 没有任何站点行`（空站点基线）
2. `自定义角色 0 个`（生产后台重建）
3. `没有可用管理员`（等 bootstrap；`--allow-empty` 下由 error 降级为 warn）
4. `模板库 0 个`（站群模板已清）
5. `组件资源仍指向非生产 OSS/CDN`（等资源迁移；迁移完自动转 OK）

引用完整性 9 项必须全 OK。`--strict` 会把警告也算失败，首发阶段不要用。

## 5. 管理员与建站

```bash
php think db:bootstrap-admin --username=sysdev --password='<现场给>' --account-type=system_dev \
  --with-username=admin --with-password='<现场给>' --with-realname='站群管理员' \
  --purge-others --apply --yes
```

- 两个账号各一行 `sys_admin` + 一行 `sys_admin_auth`（`dept_id=0`）；
- 第二个账号不传 `--with-account-type` 时自动取互补类型；
- `--purge-others` 软删其余管理员并清其站点授权。

建站走后台「站点管理 → 新增」，或服务层：

```php
(new app\service\system\DeptService())->add([
  'parent_id' => 0, 'name' => 'ATOSA品牌站', 'sort' => 100, 'status' => 1, 'remark' => '',
]);
```

实测：`sys_dept.id=1`，自动建 6 个默认页（`/index`、`/header-nav`、`/footer-nav`、
`/sidebar-config`、`/search`、`/news`），`sys_page_component` 为 0（默认页是空壳）。

```bash
php think db:baseline-check --site-id=1
```

预期 `0 错误`；警告：角色 0、模板 0、站点资料缺失（保存站点信息后消失）、站点接口 0。

## 6. 资源迁移（先复制，再替换，最后建站/挂组件）

```bash
# 清点 sys_file 里的对象（相对 key）
php think db:assets-manifest --out=runtime/atosa_media.csv

# 换域名（先 dry-run）
php think db:assets-rehost \
  --from-host=<源域名1>,<源域名2> \
  --to-host=<生产bucket域名或CDN域名>
```

- `--to-host` 只填裸域名；
- `--from-bucket/--to-bucket` 只改 `sys_config_storage.bucket`，不改资源地址；
- 执行时按表建 `zzb_rh_*` 备份，事务内替换；再跑 dry-run 应为 `0 列 / 0 行`。

对象复制（保持 key，key 不变才能只换域名）：

```bash
ossutil cp -r oss://<源bucket>/static oss://<生产bucket>/static
ossutil cp -r oss://<源bucket>/abc    oss://<生产bucket>/abc
# 其它源 bucket 上的零散对象逐个搬
```

## 7. 清缓存与冒烟

```bash
rm -rf runtime/cache/*
redis-cli -n <REDIS_SELECT> FLUSHDB      # 切库必须清，会强制重新登录
```

```bash
curl -s 'https://<生产域名>/cmsapi/system.siteProfile/productSceneData?site_id=1'
curl -s 'https://<生产域名>/cmsapi/system.siteProfile/newsCategoryData?site_id=1'
```

后台冒烟建议按这个顺序：登录 → `admin.index/index`（菜单树）→ 组件库 → 接口管理 →
内容管理（空列表）→ 系统设置/菜单管理 → 文件管理 → 上传一张图（验证 OSS 配置）。

本地验证可另起一个临时端口 + 独立 `REDIS_SELECT`，避免污染开发环境的缓存：

```bash
cp .env .env.http   # 改 DB_NAME 和 [CACHE] REDIS_SELECT
docker exec -d -e PHP_ENV_NAME=http <php容器> sh -c 'cd /app && php -S 0.0.0.0:8011 -t public public/router.php'
# 验证完：杀进程、FLUSHDB 对应的 redis 库、删 .env.http
```
