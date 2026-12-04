# TaplusEnhance 自定义规则仓库

传送门增强（TaplusEnhance）自定义规则的云端仓库。应用内「自定义规则」页面右上角的下载图标会读取 `index.json`。

## 结构

```
index.json          索引，列出全部可下载规则
modules/<id>.json    单条规则，格式与本地导出完全一致
自定义规则.md        字段与占位符说明
```

## index.json

```json
{
  "format": "taplus-rule-index",
  "schemaVersion": 1,
  "name": "仓库名称",
  "rules": [
    {
      "id": "与规则文件里的 id 一致；同 id 视为同一条规则，用于更新",
      "name": "规则名称",
      "author": "作者",
      "version": 3,
      "versionName": "1.2",
      "description": "简介",
      "file": "modules/<id>.json"
    }
  ]
}
```

`file` 也可以是完整 URL。`index.json` 里还可以用 `"sources": ["其它索引地址"]` 引用别人的索引，客户端会合并去重。

## 发布一条规则

1. 在应用里写好规则，导出为 JSON。
2. 把该文件放到 `modules/`，文件名建议用规则 id。
3. 在 `index.json` 的 `rules` 里加一条，`version` 每次更新递增。
4. 提交推送。客户端看到 `version` 比本地大就会显示「更新」。

## 命名约定

- `id` 一旦发布不要改，改了会被当成新规则。
- `version` 是整数且必须递增；`versionName` 只是给人看的。
- 同一条规则不要用不同 id 重复发布。
