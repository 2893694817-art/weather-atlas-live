# 天气图谱 Weather Atlas · 静态版

一个不需要构建、不需要 API Key、不需要后端的天气网页应用。手机和电脑浏览器都能直接用。

## 文件夹里有什么

| 文件 | 作用 |
|---|---|
| `index.html` | 整个应用（界面 + 逻辑全部在这一个文件里） |
| `manifest.json` | 让手机可以“添加到主屏幕”，像 App 一样打开 |
| `sw.js` | 离线壳缓存（断网时至少能打开页面） |
| `icon.svg` | 应用图标 |
| `预览-桌面.png` | 桌面端截图 |

## 本地怎么跑（改完代码自己看效果）

在本文件夹打开 PowerShell，执行：

```
python -m http.server 8091 --bind 127.0.0.1
```

然后浏览器打开 http://127.0.0.1:8091/index.html

> 不能直接双击 index.html 打开——浏览器的定位功能和部分缓存功能在 `file://` 下会被禁用。

## 数据来源（全部免费、无需 Key）

| 用途 | 服务 | 说明 |
|---|---|---|
| 天气预报 / 风场 | Open-Meteo | 当前、逐小时、7 天；风场是 10 米高度的预报模型风，不是实测 |
| 城市搜索 | Open-Meteo Geocoding | 支持中文 |
| 降雨雷达 | RainViewer | 只有过去约 2 小时、10 分钟一帧的“已观测”数据，没有预报帧 |
| 卫星云图 | NASA GIBS（NOAA-20 真彩） | 当日真实影像，约几小时延迟；夜间区域偏暗 |
| 底图 | OpenStreetMap | 免费瓦片，需保留署名；已设 maxZoom 19 |
| 定位反查地名 | BigDataCloud | 免 Key |

## 部署方式

### 方式一：Netlify 拖拽（最简单，30 秒）
1. 打开 https://app.netlify.com/drop
2. 把 `weather-atlas.zip`（或整个文件夹）拖进去
3. 得到 `https://随机名.netlify.app`，可在 Site settings 里改成好记的名字

### 方式二：Cloudflare Pages（国内访问通常更稳）
1. 注册 https://dash.cloudflare.com
2. Workers & Pages → Create → Pages → Upload assets
3. 上传同一个 zip，得到 `https://项目名.pages.dev`

### 方式三：GitHub + 自动部署（以后改完自动上线）
1. 把本文件夹内容推到一个 GitHub 仓库
2. Netlify / Cloudflare Pages 里选 “Connect to Git”，指向该仓库
3. 以后只要改文件推上去，网站自动重新发布，还能一键回滚到任意历史版本

## 后续优化怎么做

1. 提需求（例如“雷达图层默认打开”“加一个空气质量”“夜间自动切暗色底图”）
2. 改 `index.html`（所有逻辑都在这一个文件里，改完本地刷新即可看到）
3. 重新部署：Netlify 拖拽方式就再拖一次 zip；GitHub 方式会自动上线
4. 改动前建议把 `index.html` 复制一份改名备份，出问题可以回退

## 已知限制

- RainViewer 的卫星红外图层目前偶尔返回空数组，所以云图默认走 NASA GIBS；
- 雷达只覆盖有雷达布站的地区，海上/偏远地区可能没有回波；
- 境外免费托管（netlify.app / vercel.app / pages.dev）在中国大陆的访问速度不保证，若打不开需换托管或绑定自有域名走 CDN。


---

自动部署测试：本行由 2026-12-23 提交，用于验证 GitHub 推送后 Netlify 自动重新发布。


自动部署已验证：本仓库已设为公开（免费计划下私有仓库只允许一个贡献者，会导致构建被拒绝）。
