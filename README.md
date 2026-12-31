# 锦瑞软件 · ERP 套件官网（V2.25）

官网首页（10 套 ERP 总览）：https://253705805.github.io

本目录是官网构建源：`build_site.py` 生成门户首页 `index.html`、10 套独立产品页（`<slug>/index.html`）与旧地址跳转页（`<slug>.html`），截图取自 `screens/` 并内嵌到产品页中；发布仓库为 `gh-pages-repo/`。

## 当前 10 套 ERP（4-3-3 分类）

| 分类 | 序 | 系统 | 独立网址 |
|---|---|---|---|
| 平台/综合型 ERP | 01 | 星核ERP | https://253705805.github.io/xinghe/ |
| 平台/综合型 ERP | 02 | 磐石ERP | https://253705805.github.io/panshi/ |
| 平台/综合型 ERP | 03 | 经纬ERP | https://253705805.github.io/jingwei/ |
| 行业垂直 ERP | 04 | 锦瑞ERP | https://253705805.github.io/jinrui/ |
| 行业垂直 ERP | 05 | 正言ERP | https://253705805.github.io/zhengyan/ |
| 行业垂直 ERP | 06 | 风华ERP | https://253705805.github.io/fenghua/ |
| 专业单点系统 | 07 | 鼎仓ERP | https://253705805.github.io/dingcang/ |
| 平台/综合型 ERP | 08 | 衡通ERP | https://253705805.github.io/hengtong/ |
| 专业单点系统 | 09 | 汇业ERP | https://253705805.github.io/huiye/ |
| 专业单点系统 | 10 | 九章ERP | https://253705805.github.io/jiuzhang/ |

> 旧地址 `/{名称}.html` 会自动跳转到对应网址；各系统页面（包括锦瑞ERP）均提供“返回首页”回到门户首页。柠檬ERP 已于 2026-12-30 退役，不再参与官网与打包发布。

## 安装包下载（V2.25 构建，10 套）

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
| 10 | 九章ERP | [JiuZhangERP_V2.25_Setup.exe](https://github.com/253705805/253705805.github.io/releases/download/v2.25/JiuZhangERP_V2.25_Setup.exe) | 约 11.6 MB |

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
