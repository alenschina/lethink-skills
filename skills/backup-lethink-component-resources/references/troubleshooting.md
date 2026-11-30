# 排查

## 命令不可用

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `There are no commands defined in the "component" namespace` | 命令文件未移植 / `config/console.php` 未注册 / 配置缓存 | 确认 `app/command/ComponentExport.php` 与 `ComponentApply.php` 存在、`config/console.php` 有注册行；`php think clear` |
| `Access level to ...::table() must be protected` | 自定义方法名与 `think\console\Command::table()` 冲突 | 换成 `dbTable()` 之类的方法名 |
| 改了代码但命令行为不变 | 容器内 opcache / 代码未同步 | 重启容器或 `php think clear` |

## 导出侧

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 导出 0 个组件 | `.env` 的 `DB_PREFIX` 与库内表名不一致 | `RENAME TABLE` 改前缀，或在配置正确的环境执行 |
| `导入 0 行` / 表不存在 | dump 未带 `--complete-insert` 或库名写错 | 检查 dump 头部的 `Database:` 与导入目标 |
| `Unknown column 'xxx'` | 目标表结构比导出端旧（如本地无 `name_en`） | 导出用 `*` 取全字段；`apply` 会按目标真实列过滤 |
| 中文变问号 | 字符集参数缺失 | `--default-character-set=utf8mb4` |
| `MySQL server has gone away` | extended insert 超过 `max_allowed_packet` | 客户端加 `--max-allowed-packet=256M` |

## 恢复侧

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `api 已存在 id=…，restore 模式不会覆盖` | 目标库非空 | 换空库，或 `--mode=upsert` |
| 写入中途报错 | 目标表缺列/约束冲突 | 事务已回滚；修表结构后重跑 |
| 恢复后 `--check` 报 `assets.json` 不一致 | dump 缺 `sys_file` | 补 dump 重导 |
| 恢复后 `--check` 报 `apis.json` 不一致 | dump 缺 `api` 表 | 补 dump 重导 |
| 恢复后组件在列表里但页面不显示 | 页面快照引用的是旧 html/css/js | 快照属内容层，需重建页面 |

## `--check` 输出解读

| 输出 | 含义 | 处理 |
| --- | --- | --- |
| 组件 X 的 `css/js/html` 与数据库 active 不一致 | 后台改了组件但没重新导出 | 重新导出提交 |
| 组件 X 的 `meta.json` 与数据库元信息不一致 | 改名/换分类/启停/改预览图 | 同上 |
| 导出目录中存在数据库已无的组件：X | 组件被删除 | 重导时 `--clean` |
| 组件 X 未导出 | 数据库新增组件 | 重新导出 |
| `categories.json` 与数据库分类不一致 | 分类增删改 | 重新导出 |

## 数据问题的识别

导出告警即数据质量报告，常见三类：

- **悬空接口**：`apis.json` 的 `missing_ids` 有值，说明 `sys_component_api.api_id` 指向不存在的接口定义。组件能导出，但动态组件恢复后取不到数，需要补接口或删绑定。
- **非法 JSON**：`unit_json` 无法解析，导出按原始字节保存。这类组件导入后台可能报错，属于历史脏数据，单独修。
- **缺资源**：组件缺 `js`/`css`/`deps_json`。纯静态无 JS 属正常；缺 `html` 才是异常。

## 不能用的绕过方式

- 用 `sed` 批量替换 dump 里的表前缀——会改坏组件内容里的同名字符串。
- 直接改快照仓库里的文件来"修复"组件——镜像仓下次导出会覆盖，且破坏了"仓库=数据库快照"的可信关系。要改就改库再导出。
- 用 `restore` 往非空库写——它设计上就会中止，这不是 bug。
