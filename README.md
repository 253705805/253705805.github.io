# 锦瑞软件 · ERP 套件官网（V2.25 · 9 套在运系统）

官网首页（9 套 ERP 总览，横向分组）：https://253705805.github.io

本目录是官网构建源：`build_site.py` 生成门户首页 `index.html`、9 套在运系统独立产品页（`<slug>/index.html`）与旧地址跳转页（`<slug>.html`）；截图取自 `screens/` 并内嵌到产品页中，发布仓库为 `gh-pages-repo/`。

## 门户布局（三大分类横向分组，4-3-2）

| 分类（横排） | 套数 | 系统（从左到右，与总控 01–09 一致） |
|---|---|---|
| 第一分类 · 平台/综合型 ERP | 4 套 | 星核ERP → 磐石ERP → 经纬ERP → 衡通ERP |
| 第二分类 · 行业垂直 ERP | 3 套 | 锦瑞ERP → 正言ERP → 风华ERP |
| 第三分类 · 专业单点系统 | 2 套 | 鼎仓ERP → 汇业ERP |

## 当前 9 套官网产品

| 序 | 系统 | 分类 | 独立网址 |
|---|---|---|---|
| 01 | 星核ERP | 平台/综合型 ERP | https://253705805.github.io/xinghe/ |
| 02 | 磐石ERP | 平台/综合型 ERP | https://253705805.github.io/panshi/ |
| 03 | 经纬ERP | 平台/综合型 ERP | https://253705805.github.io/jingwei/ |
| 04 | 锦瑞ERP | 行业垂直 ERP | https://253705805.github.io/jinrui/ |
| 05 | 正言ERP | 行业垂直 ERP | https://253705805.github.io/zhengyan/ |
| 06 | 风华ERP | 行业垂直 ERP | https://253705805.github.io/fenghua/ |
| 07 | 鼎仓ERP | 专业单点系统 | https://253705805.github.io/dingcang/ |
| 08 | 衡通ERP | 平台/综合型 ERP | https://253705805.github.io/hengtong/ |
| 09 | 汇业ERP | 专业单点系统 | https://253705805.github.io/huiye/ |

> 旧地址 `/{名称}.html` 会自动跳转到对应网址；各系统页面（包括锦瑞ERP）均提供“返回首页”回到门户首页。
> 柠檬ERP、九章ERP 已下线：官网不再展示九章卡片与产品页（`/jiuzhang/` 已移除），发布清单与 `SHA256SUMS.txt` 只统计 9 套在运系统；九章 V2.25 安装包仍保留在 GitHub Release `v2.25` 供历史下载。

## 安装包下载（V2.25 构建，官网 9 套）

| 编号 | 软件 | 安装包 | 大小 |
|---|---|---|---|
| 01 | 星核ERP | [XingHeERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/XingHeERP_V2.25_Setup.exe) | 约 85.8 MB |
| 02 | 磐石ERP | [PanShiERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/PanShiERP_V2.25_Setup.exe) | 约 107.8 MB |
| 03 | 经纬ERP | [JingWeiERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/JingWeiERP_V2.25_Setup.exe) | 约 29.6 MB |
| 04 | 锦瑞ERP | [JinRuiERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/JinRuiERP_V2.25_Setup.exe) | 约 17.1 MB |
| 05 | 正言ERP | [ZhengYanERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/ZhengYanERP_V2.25_Setup.exe) | 约 11.4 MB |
| 06 | 风华ERP | [FengHuaERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/FengHuaERP_V2.25_Setup.exe) | 约 18.3 MB |
| 07 | 鼎仓ERP | [DingCangERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/DingCangERP_V2.25_Setup.exe) | 约 53.0 MB |
| 08 | 衡通ERP | [HengTongERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/HengTongERP_V2.25_Setup.exe) | 约 28.9 MB |
| 09 | 汇业ERP | [HuiYeERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/HuiYeERP_V2.25_Setup.exe) | 约 13.6 MB |

发布页：https://github.com/253705805/253705805.github.io/releases/tag/v2.25

> 安装包体积、校验值与发布状态以总控「发布中心」及 `SHA256SUMS.txt` 为准；修改版本前请先更新 `build_site.py` 的 `V225_FILES`、`GUIDES` 与 `config/release_plan.json`。

## 构建与更新

```powershell
# 1. 重建静态站（在本目录）
python build_site.py

# 2. 推荐由总控发布中心统一执行（重建 + 更新 SHA256SUMS + 复制到 gh-pages-repo + 提交 + 推送）
python "D:\Program Files\ERP总控\tools\release_center.py" sync-site
```

发布中心在直连 `github.com:443` 失败时会自动改用 GitHub Git Data API 推送 `gh-pages-repo`，无需手工复制文件。

## 说明

GitHub Pages 仅托管静态介绍页；各 ERP 服务端程序需在本机或服务器安装运行。锦瑞ERP面向服装门店与批发企业，覆盖基础资料、采购、销售、库存、会员、调价活动、报表分析、财务管理、系统维护、生产制造十大业务模块。
