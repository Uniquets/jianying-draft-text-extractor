# 剪映草稿文案提取 Skill

这是一个 Codex Skill，用于从本机剪映/Jianying/CapCut 桌面版历史草稿中批量提取文案。

默认会读取最近 20 个未删除草稿，自动选择每个草稿里“可读文字内容最多的文字轨道”作为字幕文案轨道，补全标点，还原成每个视频的完整文案，并生成文案风格分析。最后可继续让 Codex 按该风格仿写新选题。

## 功能

- 默认提取最近 20 篇历史草稿文案。
- 支持用户指定数量，例如最近 50 篇。
- 自动读取剪映 `root_meta_info.json`。
- 自动兼容明文草稿和加密草稿。
- 加密草稿会尝试通过剪映安装目录里的 `videoeditor.dll` 解密。
- 支持剪映普通文字轨和文字模板轨：
  - `materials.texts`
  - `materials.text_templates -> text_info_resources -> text_material_id`
- 自动补标点，把短字幕还原成完整口播文案。
- 输出完整文案、CSV、JSON 和文案风格分析。

## 安装

把本仓库克隆或下载到 Codex skills 目录，例如：

```powershell
git clone <repo-url> "$env:USERPROFILE\.codex\skills\jianying-draft-text-extractor"
```

也可以下载 ZIP 后解压到：

```text
C:\Users\<你的用户名>\.codex\skills\jianying-draft-text-extractor
```

目录中应包含：

```text
jianying-draft-text-extractor/
  SKILL.md
  agents/openai.yaml
  scripts/extract_jianying_draft_texts.py
```

## 使用方式

在 Codex 中直接说：

```text
使用 jianying-draft-text-extractor 提取我最近 20 个剪映草稿的完整文案，并分析文案风格
```

或直接运行脚本：

```powershell
python scripts/extract_jianying_draft_texts.py --limit 20 --output-dir outputs
```

指定数量：

```powershell
python scripts/extract_jianying_draft_texts.py --limit 50 --output-dir outputs
```

手动指定剪映索引：

```powershell
python scripts/extract_jianying_draft_texts.py --root-meta "C:\path\to\root_meta_info.json" --limit 20 --output-dir outputs
```

手动指定剪映安装目录：

```powershell
python scripts/extract_jianying_draft_texts.py --jy-install "F:\JianyingPro\10.7.0.14095" --limit 20 --output-dir outputs
```

## 输出文件

脚本会在输出目录生成：

- `*_full_scripts.md`：按视频分组的完整文案，适合阅读。
- `*_full_scripts.txt`：纯文本版。
- `*_scripts.csv`：表格版，每个草稿一行。
- `*_data.json`：结构化数据，包含轨道、条数、空文案草稿等信息。
- `*_style_analysis.md`：文案风格分析和仿写建议。

## 提取规则

每个草稿按以下规则处理：

1. 按 `tm_draft_modified` 倒序读取最近草稿。
2. 排除已删除草稿和不存在 `draft_content.json` 的草稿。
3. 枚举所有 `type == "text"` 的文字轨道。
4. 解析直接文字素材和文字模板二级引用。
5. 选择“可读文字条数最多”的文字轨道作为字幕文案轨道。
6. 如果条数相同，用总字数作为次级排序。
7. 按时间线顺序合并字幕。
8. 保守补标点，不改写、不扩写、不编造内容。

## 注意事项

- 这是本机草稿提取工具，需要在有剪映草稿的 Windows 环境运行。
- 加密草稿需要本机安装剪映，并能找到 `videoeditor.dll`。
- 如果终端中文乱码，可先设置：

```powershell
$env:PYTHONIOENCODING='utf-8'
```

- 如果某个草稿没有可读文字轨，输出中会保留该草稿并标记为空文案，不会伪造内容。

## 仿写

提取完成后，Codex 会基于 `*_style_analysis.md` 总结常见开头、句式、节奏、口播连接词和内容结构。你可以继续要求：

```text
按这个文案风格，帮我仿写一个关于 <新主题> 的 60 秒短视频口播稿
```
