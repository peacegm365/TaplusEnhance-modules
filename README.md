# TaplusEnhance 自定义规则仓库

传送门增强（TaplusEnhance）自定义规则的云端仓库。应用内「自定义规则」页点右上角下载图标进入「模块仓库」。

仓库没有索引文件：客户端通过 GitHub API 列出仓库根目录（和 `modules/` 下）全部 `.json` 文件，逐个按自定义规则格式解析，其余文件忽略。**仓库里每一个规则 .json 就是一条规则。**

## 结构

```
modules/夸克分享链接.json   单条规则，格式与本地导出完全一致
自定义规则.md               字段与占位符说明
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
      "template": "跳转模板",
      "pageId": "访问网盘",
      "switchTitle": "设置页开关标题"
    }
  ]
}
```

## 发布与更新

1. App 内写好规则，导出 JSON，把文件放进 `modules/`，文件名用规则名。
2. 更新已有规则时保持 `id` 不变，把 `version` 加一（整数，必须递增）。
3. 提交推送即可。客户端每次进入仓库页会重新列表；缓存里没有 → 显示「下载」；远端 `version` 更大 → 显示「更新」；否则「已安装」。

## 缓存机制

客户端把下载过的规则存到应用私有目录 `files/repo/<id>.json`。刷新列表时逐条对比远端与缓存的 `version`，**远端不比缓存新就不重新下载**，省流量；点击「下载/更新」才真正写缓存并装进规则库。
