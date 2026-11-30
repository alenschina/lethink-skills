# 恢复到空库

## 1. 建空库与表结构

表结构从任一现有环境复制（`CREATE TABLE ... LIKE` 只复制结构）：

```sql
DROP DATABASE IF EXISTS component_restore;
CREATE DATABASE component_restore DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

CREATE TABLE component_restore.<prefix>sys_component            LIKE <source_db>.<prefix>sys_component;
CREATE TABLE component_restore.<prefix>sys_component_resource   LIKE <source_db>.<prefix>sys_component_resource;
CREATE TABLE component_restore.<prefix>sys_component_category   LIKE <source_db>.<prefix>sys_component_category;
CREATE TABLE component_restore.<prefix>sys_component_api        LIKE <source_db>.<prefix>sys_component_api;
CREATE TABLE component_restore.<prefix>api                      LIKE <source_db>.<prefix>api;
CREATE TABLE component_restore.<prefix>sys_file                 LIKE <source_db>.<prefix>sys_file;
```

`<prefix>` 必须与**目标库** `.env` 的 `DB_PREFIX` 一致。新环境没有可参照的库时，用 `mysqldump --no-data` 的 schema 文件导入。

## 2. 预演

```bash
php think component:apply --from=<快照目录> --db=component_restore --mode=restore --dry-run
```

输出各表将写入的行数，对照 `manifest.json` 的 `component_count` 与目录数。数量级不对先停下查，不要直接写。

## 3. 写入

```bash
php think component:apply --from=<快照目录> --db=component_restore --mode=restore
```

写入顺序：接口定义 → 分类 → 素材 → 组件 → 资源 → 接口绑定。全程单事务，失败整体回滚。

| 模式 | 语义 | 适用 |
| --- | --- | --- |
| `restore`（默认） | 按原 id 插入；遇到已存在 id 直接中止 | 空库、灾备 |
| `upsert` | 按 id 更新，不存在则插入 | 已有库同步 Git 改动 |

其他参数：`--ids` 局部写入（只带该组件引用的接口与素材，不动共享分类）、`--strict` 要求文件 sha256 与 `meta.json` 严格一致。

## 4. 校验（必做）

```bash
php think component:export --db=component_restore --out=<快照目录> --check
```

用恢复库比原始快照目录，不写文件。期望输出：

```
一致：N 个组件、M 个资源文件与数据库 active 完全相同。
```

差异退出码 1，会指出是哪个组件的哪个资源/元信息/分类/素材/接口不一致。

## 5. 恢复后还需要做什么

| 事项 | 说明 |
| --- | --- |
| 页面与快照 | 不在本工具范围。`sys_page_component` 存页面内容和组件快照，需要 DB 备份 |
| 素材文件 | `assets.json` 只有元数据；文件本体在 CB/对象存储，确认那份存储有独立备份 |
| 缓存 | Redis 里有组件使用热度等缓存，可 `FLUSHDB` 或等 TTL |
| 静态资源 | 组件若引用 `/public/components/...` 等本地文件，确认随代码部署 |
| 接口定义 | `apis.json` 只含被组件引用的接口；接口实际能否执行还依赖模型/数据源配置 |

## 6. 常见判断

- **恢复后 `--check` 报素材/接口不一致**：源 dump 缺 `sys_file` 或 `api` 表。补 dump 重新导出，不要改快照数据绕过。
- **`restore` 中途失败**：事务已回滚，目标库不会有半写状态；修正后重跑即可。
- **想回滚单个组件**：用旧快照 `--mode=upsert --ids=<id>`，不要整库回滚。
