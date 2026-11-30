# 镜像仓与定时任务

## 1. 仓库定位

两种模式写入规则相反，**不要混**：

| 模式 | 谁写 | 允许人工改文件 | 阶段 |
| --- | --- | --- | --- |
| 镜像仓 | 只有导出命令/机器人 | 否（下次导出会覆盖） | 当前 |
| 源码仓 | 人改文件 + PR，导出只用于漂移检测 | 是，改完 `component:apply` 回库 | 有发布流程后 |

没有 `apply` 闭环之前，保持镜像仓：只读、可 diff、可回滚、可追溯，但不要手改。

## 2. 初始化

```bash
mkdir -p <repo>
php think component:export --out=<repo> --clean
cd <repo> && git init -b main
```

三个必加文件：

```gitignore
# 导出命令每次运行都会重写这个标记，属于本地状态
.component_export

.DS_Store
```

```gitattributes
# 组件源码含 CRLF 等原始字节，禁止换行转换，保证导出→恢复逐字节一致
* -text
```

`README.md` 至少写清：镜像仓不得手改、目录含义、三步恢复命令、素材只有元数据、页面不在范围、表前缀差异。

## 3. 首次提交

```
snapshot <db_name> <YYYY-MM-DDTHH:MMZ>

source: <dump 文件名>
digest: <manifest.content_digest>

components: N
categories: N
assets: N
apis: N
```

时间用 UTC（`date -u`），便于与 dump 文件名（本地时间）区分。

## 4. 定时快照

生产机可用系统 cron：

```bash
#!/bin/sh
set -e
cd /data/component-snapshot/work
php /data/webroot/www/api-cms/think component:export --out=. --clean
git add -A
git diff --cached --quiet || git commit -q -m "snapshot $(date -u +%FT%TZ)"
git push -q origin HEAD:main
```

要点：

- `manifest.json` 不含时间戳，无变更时 `git diff --cached --quiet` 成立，不会产生空提交。
- 用 `--clean` 才不会让已删除组件的目录长期残留。
- 想接入平台自带的调度器，在 `config/console.php` 的 `schedules` 里加一条，比散落的 crontab 更可控：

  ```php
  'component_snapshot' => [
      'schedule' => '0 3 * * *',
      'command' => 'component:export --out=/data/component-snapshot/work --clean',
      'desc' => '组件资源每日快照',
  ],
  ```

  注意：调度器只执行命令，commit/push 仍需外部脚本；两者不要同时启用，避免重复执行。

## 5. 仓库边界

- 一个环境一个仓库（例：`chint.website.components.resource`、`yindu.cms.components.resource`），不要混站点。
- **不要复用人工维护的组件素材仓库**（如 `yindu-component-materials`，其结构是 `<id>_<名称>/{component.*, origin.*, deps/}`）；导出格式不同，会覆盖人工内容。
- 首次推送前确认访问范围：`assets.json` 或组件源可能含 CB 签名 URL。

## 6. 校验仓库与库是否一致

```bash
php think component:export --out=<repo> --check
```

返回 0 表示快照就是当前库状态；返回 1 说明库被改过或仓库被动过，逐条看差异再决定重新导出还是回滚。
