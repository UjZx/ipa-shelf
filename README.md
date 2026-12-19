# IPA SHELF

一个轻量的 iOS 应用收藏与下载展示页，使用 Cloudflare Pages 部署。

## 资源数据

首页从 `apps.json/apps.json` 读取应用列表。新增、修改或下架资源时，更新这个文件并提交到 `redesign` 分支即可；Cloudflare Pages 会在配置正确且自动部署开启时重新发布。

数据格式：

```json
{
  "apps": [
    {
      "id": "sample-app",
      "name": "示例应用",
      "name_en": "Sample App",
      "version": "1.0.0",
      "category": "工具",
      "size": "25 MB",
      "icon": "https://example.com/icon.png",
      "description": "应用介绍。",
      "download_url": "https://example.com/sample.ipa",
      "published_at": "2026-12-19",
      "updated_at": "2026-12-19"
    }
  ]
}
```

### 字段说明

- `id`：唯一标识，建议使用英文和短横线。
- `name`：显示名称。
- `name_en`：英文名称，可留空。
- `version`：版本号。
- `category`：使用“软件”“游戏”或“工具”。
- `size`：文件大小，可留空。
- `icon`：图标图片的公开 HTTPS 地址，可留空。
- `description`：详情介绍。
- `download_url`：下载地址；没有时可留空。
- `published_at` / `updated_at`：日期，格式为 YYYY-MM-DD。

## 当前功能

- 手机端优先的两列应用卡片
- 按名称、英文名称、版本和介绍搜索
- 分类筛选
- 最新上架、最近更新和名称排序
- 应用详情与下载入口

## 备注

IPA 文件本身不放进 Git 仓库。下载地址应指向你有权分享的文件或对象存储地址。