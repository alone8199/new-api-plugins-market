# ALONE 插件市场

[new-api-rust](https://github.com/alone8199/new-api-rust) 的社区插件索引。市场页通过 **jsDelivr CDN** 拉取本仓库的 `index.json`，国内网络直连可达：

```
https://cdn.jsdelivr.net/gh/alone8199/new-api-plugins-market@main/index.json
```

备用源（GitHub 原始地址，海外环境使用）：

```
https://raw.githubusercontent.com/alone8199/new-api-plugins-market/main/index.json
```

## 目录结构

```text
index.json                # 市场索引（格式见下）
plugins/
  content-guard/          # 每个插件一个目录，与插件 id 同名
    plugin.toml
    plugin.js
    ui/...
```

## 收录规范

欢迎提交 Pull Request 收录插件。要求：

1. 插件为**单目录**结构（`plugin.toml` + `plugin.js` + 可选 `ui/`），目录名 = 插件 `id`；
2. `plugin.toml` 校验通过：id 合法、permissions 声明最小化、hooks 均为已知扩展点；
3. `index.json` 的 `versions[].path` 指向插件目录（相对本仓库根），路径解析后的 origin 必须与 index 相同（jsDelivr 天然满足）;
4. 建议提供 `sha256`（对目录内容打包的哈希），便于客户端做完整性校验；
5. 高危能力（`db:write` / `secrets:read` / `admin:api`）需在 PR 描述中说明用途。

## index.json 字段说明

```jsonc
{
  "indexVersion": 1,          // 索引格式版本，当前必须为 1
  "name": "市场显示名",
  "plugins": [
    {
      "key": "plugin-id",             // 必填，唯一
      "name": "显示名",
      "description": "一句话说明",
      "author": { "login": "github用户名" },
      "repo": "owner/repo",           // 源码仓库（可选）
      "latest": "1.0.0",
      "recommended": false,           // true 时置顶
      "sortPriority": 0,
      "task": true,
      "versions": [
        { "version": "1.0.0", "path": "plugins/plugin-id/", "sha256": "可选" }
      ]
    }
  ]
}
```

## 已收录插件

| key | 名称 | 说明 |
| --- | --- | --- |
| `content-guard` | 内容护栏 | 请求体敏感词自动脱敏 + 命中审计 + 关键词管理 |
