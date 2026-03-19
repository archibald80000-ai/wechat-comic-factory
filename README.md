# wechat-comic-factory

`wechat-comic-factory` 是一个用于微信公众号内容生产的 AI 漫画流水线项目。

你只需要提供漫画类型、主题和数量，脚本就会按顺序完成：

1. 规划漫画分镜
2. 生成漫画图片
3. 给图片叠加字幕
4. 生成 Markdown 文章
5. 输出适合公众号粘贴的 HTML
6. 上传正文图片素材
7. 推送到微信公众号草稿箱

这个仓库既可以独立运行，也可以作为 OpenClaw / Codex 风格的本地技能目录使用。

## 功能特点

- 一个统一入口：`scripts/run_pipeline.py`
- 支持“仅生成、不发布”和“生成后直接发布”
- 支持把最近一次生成结果再次发布到公众号
- 支持多种漫画模板，当前内置：
  - `小林漫画`
  - `育儿漫画`
- 输出目录结构清晰，方便排查和复用
- 默认对敏感配置做了隔离，适合发布到 GitHub

## 项目结构

```text
wechat-comic-factory/
├─ README.md
├─ SECURITY.md
├─ SKILL.md
├─ config.example.json
├─ requirements.txt
├─ docs/
│  ├─ 使用手册.md
│  └─ 项目原理.md
├─ prompts/
└─ scripts/
```

## 运行环境

- Windows / macOS / Linux
- Python 3.10 或更高版本
- 已安装 `pip`
- 如果要发布到公众号，还需要：
  - 可用的文本模型 API
  - 可用的图片模型 API
  - 微信公众号 `appid` / `appsecret`

## 如何下载项目

### 方式 1：直接克隆

```powershell
git clone <你的 GitHub 仓库地址>
cd wechat-comic-factory
```

### 方式 2：下载 ZIP

1. 打开 GitHub 仓库主页
2. 点击 `Code`
3. 点击 `Download ZIP`
4. 解压后进入项目目录

## 安装依赖

```powershell
python -m pip install -r requirements.txt
```

## 第一次使用：先创建本地配置

公开仓库里不会包含你的真实密钥，所以第一次下载后只有 `config.example.json`，不会有真实的 `config.json`。

请先复制一份：

```powershell
Copy-Item .\config.example.json .\config.json
```

然后打开 `config.json`，把示例占位值改成你自己的真实配置。

## `config.json` 应该怎么填

### 文本模型

```json
"text_llm": {
  "provider": "deepseek",
  "model": "deepseek-chat",
  "api_key": "你的文本模型 API Key",
  "base_url": "https://api.deepseek.com"
}
```

字段说明：

- `provider`：模型提供商标识，建议和你自己的服务保持一致
- `model`：文本模型名，例如 `deepseek-chat`
- `api_key`：文本生成接口密钥
- `base_url`：文本接口根地址

### 图片模型

```json
"image_llm": {
  "provider": "qwen",
  "model": "wanx-v1",
  "api_key": "你的生图 API Key",
  "base_url": "https://dashscope.aliyuncs.com/api/v1"
}
```

字段说明：

- `provider`：图片服务提供商标识
- `model`：生图模型名，例如 `wanx-v1`
- `api_key`：图片接口密钥
- `base_url`：图片接口根地址
- `workspace_id`：可选；部分 DashScope 工作空间场景可自行补充

### 微信公众号

```json
"wechat": {
  "appid": "你的公众号 appid",
  "appsecret": "你的公众号 appsecret"
}
```

字段说明：

- `appid`：微信公众号开发者 ID
- `appsecret`：微信公众号开发者密钥

### 默认参数

`defaults` 用于控制默认生成参数和排版参数，常用项如下：

- `default_count`：默认生成几张漫画
- `image_width` / `image_height`：生图尺寸
- `output_dir`：输出目录
- `font_path`：本地字体路径，建议使用可显示中文的字体
- `publisher_name`：文章底部品牌名
- `publisher_tagline`：文章底部品牌描述
- `cover_width` / `cover_height`：封面图尺寸
- `cover_max_kb`：封面压缩大小上限

如果你不填 `publisher_name` 和 `publisher_tagline`，脚本会回退到内置默认值。

## 怎么运行

### 生成并直接发布到公众号草稿箱

```powershell
python scripts/run_pipeline.py --comic_type "小林漫画" --topic "成年人的体面" --count 3
```

### 只生成，不发布

```powershell
python scripts/run_pipeline.py --comic_type "育儿漫画" --topic "当妈三年我学会了精打细算" --count 4 --skip_publish
```

### 发布最近一次生成结果

```powershell
python scripts/run_pipeline.py --publish_latest
```

### 发布指定任务目录

```powershell
python scripts/run_pipeline.py --publish_output_dir ".\\output\\<task_dir>"
```

## 输出目录怎么看

每次运行后，项目会在 `output/` 下创建一个任务目录，常见文件包括：

- `plan.json`：分镜规划结果
- `images/`：加字幕后的成图
- `raw_images/`：原始生成图
- `article.md`：Markdown 文章
- `final.html`：公众号可用 HTML
- `publish_assets.json`：上传图片记录
- `publish_result.json`：草稿发布结果
- `task_result.json`：本次任务摘要

最近一次任务状态会记录在：

- `output/latest_task.json`

## OpenClaw / Codex 集成方式

如果你要把它作为技能目录使用，可以把整个仓库复制到你的技能目录下，并保持目录名一致。

示例：

```powershell
Copy-Item . "$env:USERPROFILE\\.openclaw\\workspace\\skills\\wechat-comic-factory" -Recurse -Force
```

## 扩展漫画类型

如果你想增加新的漫画风格，通常需要同时做两件事：

1. 在 `prompts/` 下新增一个提示词模板
2. 在 `scripts/common.py` 的 `comic_profiles()` 中注册新的类型和别名

当前代码内置支持的类型为：

- `小林漫画`
- `育儿漫画`

## 常见问题

### 1. 运行时报 `stage=config`

说明通常是：

- 还没有创建 `config.json`
- `config.json` 里还是占位值
- 少填了必须字段

请重新复制 `config.example.json` 并填写真实配置。

### 2. 微信 token 获取失败

常见原因：

- `appid` 或 `appsecret` 填错
- 公众号后台接口权限未开通
- 接口白名单 IP 未配置

### 3. 中文字体显示不正常

请确认：

- `defaults.font_path` 指向有效字体文件
- 或者系统中存在可用中文字体

脚本会优先尝试配置字体，再回退到系统字体。

### 4. HTML 粘贴到公众号后样式异常

请确认：

- 使用的是项目生成的 `final.html`
- 你是在浏览器中打开后复制渲染结果
- 而不是直接复制源代码文本

## 安全说明

这个仓库默认按“可以公开发布”来整理，但前提是你必须遵守下面几条：

- 不要提交真实 `config.json`
- 不要把 API Key 写进源码、README、Issue 或截图
- 不要提交 `logs/`、`output/`、字体文件、缓存文件
- 如果你曾把真实密钥提交到任何 Git 历史里，必须立即去服务商后台轮换密钥

更多安全建议见 [SECURITY.md](./SECURITY.md)。

## 发布到 GitHub 前的自查清单

推送前建议确认：

1. `config.json` 没有被加入暂存区
2. `logs/` 和 `output/` 没有被加入暂存区
3. `README.md` 中没有真实账号、密钥、公众号名称敏感信息
4. 首次运行说明已经写清楚“先复制 `config.example.json`”

## 文档

- [使用手册](./docs/使用手册.md)
- [项目原理](./docs/项目原理.md)
- [安全说明](./SECURITY.md)
