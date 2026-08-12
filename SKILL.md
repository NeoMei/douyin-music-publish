---
name: douyin-music-publish
description: 发布歌曲到抖音音乐开放平台（汽水音乐）。支持 WAV/MP3 上传、封面（需 ≥1440×1440）、歌词、AI 创作声明、专辑信息，经 CDP 驱动 CloakBrowser 填表发布。适用于任何来源的歌曲（Suno、Lyria3 等）。
allowed-tools: Bash, Read, Edit, Write, Bash(node:*)
---

# 抖音音乐发布技能

把歌曲发布到抖音音乐开放平台（music.douyin.com / 汽水音乐）。

**独立于音乐创作**：本技能只负责「发布」，歌曲来源不限（Suno 生成、Lyria3 生成、或其他渠道），输入是音频文件 + 封面 + 元信息。

## 前置条件

1. **CloakBrowser 已登录抖音音乐开放平台**（music.douyin.com，创作者账号），profile 在 `~/.openclaw/chrome-profile/`
2. **CDP 端口 9222 可用**：发布脚本经 CDP 连接 CloakBrowser（`CDP_URL` 默认 `http://127.0.0.1:9222`）
3. **playwright-core 可用**：脚本自动尝试全局或 aily-browser skill 的 node_modules
4. **封面尺寸 ≥1440×1440**（抖音硬性要求，Suno 原生 1024×1024 需先放大）

## 快速使用

```bash
node ~/.openclaw/workspace/skills/douyin-music-publish/scripts/publish-douyin.cjs \
  --audio /path/to/song.wav \
  --cover /path/to/cover.jpg \
  --title "歌曲标题" \
  --lyrics "歌词文本" \
  --artist "表演者" \
  --ai-tools Suno \
  --music-type 原创 \
  --submit
```

**不加 `--submit` = 只填表单 + 上传 + 点确认（不真发布）**，用于先核对。核对无误后加 `--submit` 正式发布。

## 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| `--audio` | ✅ | 音频文件（WAV 最佳，MP3 也可） |
| `--cover` | ✅ | 封面图（≥1440×1440） |
| `--title` | ✅ | 歌曲标题 |
| `--lyrics` | 建议 | 歌词文本 |
| `--artist` | 否 | 表演者名 |
| `--ai-tools` | 否 | AI 工具声明（Suno/Udio/天音/其他，多选逗号分隔） |
| `--music-type` | 否 | 原创/原创伴奏/翻唱/Remix |
| `--submit` | 否 | 加此参数才真正提交发布 |
| `--submit-delay` | 否 | 提交前等待秒数（默认 2） |

## 封面处理

抖音硬性要求 **≥1440×1440**：
- Suno 原生封面 1024×1024 → **发布前必须放大**
- Lyria3 生成的歌曲没有封面，需先做一张（可用 diandian-image-edit 技能或 ImageMagick 生成 1440×1440 图）
- 放大方法（ImageMagick）：`convert input.jpg -resize 1440x1440 output.jpg`

## 完整发布流程（推荐顺序）

1. **准备素材**：
   - 音频：Suno 用 `download --formats wav --confirm-paid` 拿 WAV；Lyria3 直接用生成的 MP3
   - 封面：1440×1440 以上
   - 歌词：生成时的歌词文件
2. **预检表单**（不加 --submit 跑一遍，核对字段和上传是否正常）
3. **正式发布**（加 --submit）

## 与生成技能的分工

```
music-creator-lyria3 / music-creator-suno（生成歌曲）
        ↓ 输出：MP3/WAV + 封面 + 歌词
douyin-music-publish（发布到抖音）
        ↓
汽水音乐上线
```

## 注意

- 用 `ocli douyin-music publish` adapter 有已知 bug（封面上传后不点裁剪确认、Suno 多选下拉不关闭 → 超时），**优先用本技能自带的 publish-douyin.cjs 脚本**
- 发布是真实操作，**先用非 --submit 模式核对**，确认无误再正式发
- 音频建议用 WAV（平台要求无损），MP3 可能被拒
