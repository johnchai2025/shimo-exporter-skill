# shimo-exporter skill

A Claude Code skill that guides you through batch-exporting all your shimo.im documents to local files.

## What it does

When triggered, the skill walks through three phases:

1. **Environment check** - verifies shimo-export CLI is installed, finds the right Python version
2. **Cookie setup** - supports Cookie-Editor JSON, browser DevTools, or Playwright auto-login
3. **Export execution** - list-files to verify, then run with progress tracking, retry, and status

Supports documents (docx/md), spreadsheets (xlsx), slides (pptx), mind maps (xmind), and native downloads.

## Prerequisites

Requires the shimo-exporter CLI tool:

```bash
git clone https://github.com/johnchai2025/shimo-exporter.git ~/shimo-exporter
python3.11 -m pip install -e ~/shimo-exporter/
```

- Python >= 3.9
- A shimo.im account
- Cookie-Editor browser extension (recommended)

## Installation

Download shimo-exporter-skill.zip from Releases, then:

```bash
unzip shimo-exporter-skill.zip -d ~/.claude/skills/
```

Or clone directly:

```bash
git clone https://github.com/johnchai2025/shimo-exporter-skill.git ~/.claude/skills/shimo-exporter
```

## Trigger phrases

- 导出石墨文档 / 石墨批量导出 / 石墨导出
- 备份石墨 / 石墨文档备份 / 石墨迁移
- 把石墨的文件下载到本地
- shimo export / shimo-exporter

## Output

Files saved to ~/Documents/shimo-export/ organized by original folder structure.
SQLite state database enables incremental sync and resume on interruption.

## Related

- shimo-exporter CLI tool: https://github.com/johnchai2025/shimo-exporter
