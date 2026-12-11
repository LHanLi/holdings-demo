# 机构持仓 Demo 与前端开发参考

本目录用于手机扫码体验 Demo，以及后续前端页面开发。运行页面、样式、图表库、字体与模拟数据均包含在 `index.html` 内，无需安装依赖或构建。

## 手机访问

手机访问地址及 `share-qr.png` 编码内容为：<https://lhanli.github.io/holdings-demo/?v=24686e730d02>。

![手机扫码入口](share-qr.png)

二维码指向 GitHub Pages 站点，地址中的 `v` 为本次 `index.html` 的 SHA-256 前 12 位，用于区分页面版本。页面内容更新后，应同步更新版本参数与二维码。

发布仓库：<https://github.com/LHanLi/holdings-demo>。将本目录的 5 个文件同步到仓库 `main` 分支根目录后，由现有 GitHub Pages 流程部署。修改本地文件不会自动更新线上内容；发布后应核验线上 `index.html` 的 SHA-256 与本地一致。

## 目录内容

| 文件 | 用途 |
| --- | --- |
| `index.html` | 可独立打开的 Demo；页面结构、交互、样式与计算逻辑参考 |
| `share-qr.png` | 手机扫码入口 |
| `展示结论规则.md` | 持有、买入结论及显著区间的量化条件与展示文案 |
| `展示结论覆盖清单.md` | 61 条持有结论对应的股票，供逐项开发验收 |
| `README.md` | 访问方式、开发入口与文件说明 |

## 本地预览

可以直接用浏览器打开 `index.html`。需要通过 HTTP 预览时，在本目录执行：

```sh
/Users/h1nlee/miniconda3/bin/python -m http.server 8000 --bind 0.0.0.0
```

电脑访问 `http://localhost:8000/`；同一局域网的手机访问 `http://电脑局域网IP:8000/`。现有二维码指向线上站点，不指向这个临时本地服务。

## 前端开发入口

- 页面：`index.html` 的 HTML、内联样式与脚本。`ThsDataVStandardChart` 是内嵌图表库；`ap-` 类名和 CSS 变量承载页面样式。
- 数据：`stockCatalog` 是 61 只示例股票的数据；`history` 为历史披露数据，`observations` 为日度推测序列，`latestParts` 为最新机构分类占比。`createSeries` 计算逐日变化，`loadStock` 切换当前股票。
- 结论：`holdingTrendConclusion` 生成“已经持有”结论，`historicalConclusion` 生成“准备买入”结论，`sustainedTrendPhases` 识别显著加仓／减仓区间。实现和验收以规则文档为依据。
- 路由：`#/stock/六位股票代码`，例如 `#/stock/600519`。页面包括股票搜索、持有／买入视角、机构类型筛选、图表点选、数据口径与反馈交互。
- 桌面“埋点设计地图”保留为交互及采集方案参考；当前 Demo 没有接入真实采集结果。

股票名称与代码真实，持仓数据全部为模拟。统一以 2026-06-30 为披露基准，截至 2026-09-24 共 62 个工作日估计点，日期按周一至周五生成，未接入真实交易日历。每只股票的日度随机游走参数全程固定。当前页面不接入实时行情或持仓接口。

## 发布目录以外的辅助资料

以下工具和归档供项目内维护使用，不是本目录页面的运行依赖；单独交付本目录即可查看 Demo 并开展前端开发。

- 数据生成：项目根目录 `tools/holdings-demo/regenerate_random_walk_data.py`，生成过程需要 Python、NumPy 和 Node.js。完整生成记录写入该工具所在目录的 `生成记录.md`，发布目录只输出精简覆盖清单。重新生成会覆盖模拟数据，应仅在需要更换样本时运行。
- 固定参数逐点重放测试：项目根目录 `tests/test_random_walk_data.py`。从项目根目录执行 `/Users/h1nlee/miniconda3/bin/python -B tests/test_random_walk_data.py`。
- 原始完整生成记录与旧截图：项目根目录 `archives/holdings-demo/2026-12-11/`。归档文件保留当时内容，其中的脚本命令路径以本 README 的现行路径为准。
