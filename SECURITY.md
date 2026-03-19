# 安全说明

这个项目适合公开发布到 GitHub，但前提是你要把“代码”和“私密配置”彻底分开。

## 绝对不要上传的内容

- `config.json`
- `logs/`
- `output/`
- `fonts/`
- `__pycache__/`
- 任意真实 `API Key`
- 任意真实 `appid` / `appsecret`

这些内容已经写进 `.gitignore`，但你在提交前仍然应该手动检查一次。

## 正确做法

1. 仓库里只保留 `config.example.json`
2. 下载者第一次使用时自行复制：

```powershell
Copy-Item .\config.example.json .\config.json
```

3. 然后在本地填写自己的真实配置

## 提交前如何自查

```powershell
git status
git diff --cached
```

重点看：

- 有没有 `config.json`
- 有没有 `logs/` 或 `output/`
- 有没有看起来像密钥的长字符串

## 如果密钥已经泄露了怎么办

不要只删除文件后继续使用旧密钥，正确处理方式是：

1. 立刻去对应服务商后台重置或轮换密钥
2. 更新你本地的 `config.json`
3. 如果密钥已经进入 Git 提交历史，再额外清理历史记录

## 建议

- 为公开仓库准备单独的测试账号和测试配置
- 不要把公众号生产环境账号直接用于演示仓库
- 不要把终端截图、日志截图直接发到公开页面
