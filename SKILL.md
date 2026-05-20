---
name: shimo-exporter
description: 石墨文档（shimo.im）批量导出工具。将 shimo.im/desktop 中的文档、表格、幻灯片、思维导图等批量下载到本地，支持断点续传、增量同步、并发导出。Use whenever the user says "导出石墨文档"、"石墨批量导出"、"把石墨的文件下载到本地"、"shimo export"、"shimo-exporter"、"导出我的石墨"、"石墨文档备份"、"石墨导出"、"下载石墨"、"备份石墨"、"石墨迁移"，或提到从 shimo.im 导出/下载/备份文档，即使用户没有明确说 skill 名称也要触发。
version: 0.2.0
---

# 石墨文档批量导出（shimo-exporter）

将 shimo.im/desktop 的文档、表格、幻灯片、思维导图批量导出到本地。工具位于 `~/shimo-exporter/`，基于 Python 异步 CLI 实现（`shimo-export` 命令全局可用），支持断点续传和增量同步。

## 工作流

```
任务进度：
- [ ] Phase 1: 环境检查
- [ ] Phase 2: Cookie 配置
- [ ] Phase 3: 执行导出
```

---

## Phase 1: 环境检查

**1.1 检查 shimo-exporter 是否已安装：**

```bash
shimo-export --help 2>/dev/null && echo "OK" || echo "NOT_INSTALLED"
```

如果未安装，先找到可用的 Python（≥3.9）和对应的 pip：

```bash
# 找可用的 Python 3.9+
for py in python3.11 python3.12 python3.10 python3.9 python3; do
  v=$($py --version 2>/dev/null) && echo "$py: $v" && break
done
```

若上方命令无任何输出，说明系统无 Python ≥3.9，macOS 用户可通过 Homebrew 安装：`brew install python@3.11`

用找到的版本安装（macOS Homebrew 环境下 `pip3` 可能被限制，需用 `pythonX.Y -m pip`）：

```bash
# 替换 python3.11 为上面找到的版本
python3.11 -m pip install -e ~/shimo-exporter/
```

若 `~/shimo-exporter/` 目录不存在，告知用户：

> shimo-exporter 工具尚未生成。请先在此对话中构建工具，工具目录应在 `~/shimo-exporter/`。

---

## Phase 2: Cookie 配置

**2.1 检查配置文件或 session 缓存：**

```bash
test -f ~/shimo-exporter/config.yaml && echo "CONFIG_EXISTS" || echo "NO_CONFIG"
test -f ~/.shimo_exporter_session && echo "SESSION_EXISTS" || echo "NO_SESSION"
```

**若无配置**，询问用户 Cookie 来源，按格式处理（三选一）：

### 格式 A：Cookie-Editor 插件导出的 JSON（常见）

用户粘贴 JSON 数组后，用以下命令转换为 cookie 字符串并生成配置：

```python
# 运行此 Python 片段（替换 COOKIES_JSON_HERE 为用户粘贴的内容）
import json, pathlib, yaml
cookies = json.loads('''COOKIES_JSON_HERE''')
cookie_str = "; ".join(f"{c['name']}={c['value']}" for c in cookies)
print(cookie_str)
```

若报 `json.JSONDecodeError`，说明粘贴内容格式有误——请确认复制了完整的 JSON 数组（从 `[` 开头到 `]` 结尾），Cookie-Editor 导出时选择 **All** 而非单个 cookie。

### 格式 B：浏览器 DevTools 手动提取

1. 打开浏览器，访问 shimo.im/desktop 并登录
2. 按 **F12** → **Application** → **Cookies** → 选中 `https://shimo.im`
3. 复制所有 Cookie，格式：`name1=value1; name2=value2; ...`（单行，分号分隔）

### 格式 C：Playwright 自动登录

```bash
shimo-export run --auto-login
```

---

拿到 cookie 字符串后，生成配置文件（将 `COOKIE_STRING` 替换为实际内容）：

```bash
cat > ~/shimo-exporter/config.yaml << 'YAMLEOF'
auth:
  cookie: "COOKIE_STRING"

output:
  dir: "~/Documents/shimo-export"
  formats:
    newdoc: docx
    document: docx
    modoc: docx
    sheet: xlsx
    slide: pptx
    mindmap: xmind

export:
  concurrency: 3
  sleep_ms: 500
  max_retries: 5
  recursive: true

filter:
  folder_id: ""
  skip_unchanged: true
YAMLEOF
```

**2.2 询问用户的导出需求：**

- 全部导出 vs 指定文件夹（可提供 shimo.im/folder/xxx URL）
- 输出目录（默认 `~/Documents/shimo-export`）
- 有无不需要导出的文件类型

---

## Phase 3: 执行导出

### 先列出文件树（验证连接是否正常）

```bash
shimo-export list-files --config ~/shimo-exporter/config.yaml
```

如果返回文件列表，连接正常，继续导出。如果返回空或报错，检查 Cookie 是否有效。

### 导出全部文档

```bash
shimo-export run --config ~/shimo-exporter/config.yaml
```

### 导出指定文件夹

```bash
shimo-export run --config ~/shimo-exporter/config.yaml --folder "https://shimo.im/folder/文件夹ID"
```

### 查看导出状态统计

```bash
shimo-export status --config ~/shimo-exporter/config.yaml
```

### 重试失败的文件

```bash
shimo-export run --config ~/shimo-exporter/config.yaml --retry-failed
```

---

## 常见问题处理

| 现象 | 原因 | 处理 |
|------|------|------|
| `401 / Unauthorized` 或文件列表为空 | Cookie 过期或不完整 | 重新提取 Cookie，更新 config.yaml |
| `server busy` / 5xx 错误 | 请求过快触发限速 | 增大 `sleep_ms`（改为 1000-2000） |
| 导出中断，部分文件未完成 | 网络或进程中断 | 直接重跑，断点续传自动跳过已完成文件 |
| 状态显示 `downloading` 未更新 | 进程被强制中断 | 运行下方重置命令后重试 |
| 文件被删除但状态显示 `done` | 手动删除了文件 | 运行下方重置命令后重试 |

**重置卡住或丢失文件的状态：**

```python
python3 -c "
import sqlite3, pathlib
db = pathlib.Path.home() / 'Documents/shimo-export/.shimo_state.db'
conn = sqlite3.connect(str(db))
# 重置 downloading（进程中断未完成）
conn.execute(\"UPDATE export_state SET status='pending' WHERE status='downloading'\")
# 重置本地文件已删除的记录
import os
for guid, path in conn.execute(\"SELECT guid, local_path FROM export_state WHERE status='done' AND local_path != ''\"):
    if path and not os.path.exists(path):
        conn.execute(\"UPDATE export_state SET status='pending' WHERE guid=?\", (guid,))
conn.commit()
print('Reset', conn.total_changes, 'records')
conn.close()
"
```

---

## 导出结果说明

- 文件保存路径：`~/Documents/shimo-export/`（按原文件夹层级）
- 状态数据库：`~/Documents/shimo-export/.shimo_state.db`
- 增量同步：再次运行只下载 `updatedAt` 有变化的文件；手动标记为 `skipped` 的文件永久跳过
