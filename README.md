# TaplusEnhance 自定义规则仓库

传送门增强（TaplusEnhance）自定义规则的云端仓库。应用内「自定义规则」页点右上角下载图标进入「规则仓库」。

仓库不维护 `index.json`。客户端使用 GitHub Git Trees API 递归列出文件，每次进入「规则仓库」重新拉取所有 `.json`，只展示能通过自定义规则校验且恰好包含一条规则的文件。

## 结构

```
夸克分享链接.json     单条规则，格式与本地导出完全一致

README.md                   本文件
```

## 规则文件格式

与 App 内「导出为本地 JSON」一致：

```json
{
  "format": "taplus-custom-rules",
  "schemaVersion": 1,
  "rules": [
    {
      "id": "固定 UUID，同 id 视为同一条规则",
      "name": "规则名称",
      "author": "作者",
      "version": 3,
      "versionName": "1.2",
      "description": "简介",
      "trigger": "匹配正则",
      "extract": "提取正则（可空）",
      "template": "${url:input}",
      "pageId": "访问网盘",
      "switchTitle": "设置页开关标题"
    }
  ]
}
```

## 发布与更新

1. App 内写好规则，导出 JSON，把文件放进仓库，文件名用规则名。
2. 更新已有规则时保持 `id` 不变，把 `version` 加一（整数，必须递增）。
3. 提交推送即可。仓库里的文件名建议使用可读的规则名。

## 缓存与安装

每次进入仓库都会拉取规则文件并校验。有效规则写入应用私有缓存，内容相同不重复写入。缓存不会自动启用规则；点击「安装」才添加到自定义规则。相同 ID 的云端版本号较高时显示「更新」，更新保留本地启停状态。
