

# wechat-comic-factory

`wechat-comic-factory` 是一个面向微信公众号内容生产的 AI 漫画流水线项目。

它把“选题与分镜规划、图片生成、文字叠加、Markdown 文章生成、HTML 输出、素材上传、草稿发布”等步骤串成一个可复用的内容生产流程，适合做公众号图文型内容的自动化辅助。

## 项目定位

- 面向微信公众号内容生产
- 重点是“漫画式图文工作流”，不是通用 CMS
- 可独立运行，也可作为本地 Skill / Agent 工作流的一部分

## 流水线能力

1. 规划漫画分镜
2. 生成图片素材
3. 给图片叠加文案
4. 输出 Markdown 文章
5. 生成适合公众号粘贴的 HTML
6. 上传正文图片素材
7. 推送到公众号草稿箱

## 推荐入口

- [docs/使用手册.md](./docs/使用手册.md)
- [docs/项目原理.md](./docs/项目原理.md)
- [scripts/run_pipeline.py](./scripts/run_pipeline.py)
- [config.example.json](./config.example.json)
- [SKILL.md](./SKILL.md)

## 目录结构

```text
wechat-comic-factory/
├─ docs/
├─ prompts/
├─ scripts/
├─ config.example.json
├─ requirements.txt
├─ SKILL.md
└─ SECURITY.md
```

## 适合谁

- 想做公众号内容自动化的人
- 想把 AI 图像生成和文章排版串起来的人
- 想把这一流程封装成 Skill 或本地工具链的人

## 快速开始

1. 复制 [config.example.json](./config.example.json) 为 `config.json` 并填入真实凭据
2. 安装依赖：`pip install -r requirements.txt`
3. 阅读 [docs/使用手册.md](./docs/使用手册.md)
4. 从 [scripts/run_pipeline.py](./scripts/run_pipeline.py) 了解主流程入口

## 说明

- 公开版默认不包含真实发布凭据
- 如果你要连接真实公众号，请自行处理密钥、审核和发布风控
- 建议先跑“仅生成、不发布”的流程，再接入真实发布能力
