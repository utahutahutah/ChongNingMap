# 崇宁通宝折十版别图谱 · 手机端检索应用

将《崇宁通宝折十版别对照图谱》(2025 全彩高清，吴保升 / 宋捷 主编，陕西电子音像出版社) 扫描版 PDF 转化为**手机端可检索的 HTML 图谱应用**。

- **在线地址**：https://utahutahutah.github.io/ChongNingMap/
- **收录**：崇宁通宝折十铜钱 **370 种**，按书法风格分 **15 章**，其中 361 枚配高清图、9 枚仅元数据。

---

## 目录结构

```
08.崇宁通宝图谱/
├── 01_Inputs/                # 原始素材
│   ├── 崇宁通宝折十版别对照图谱.pdf   # 源图册（363MB，202页，纯扫描）
│   └── UI示例.pptx                    # UI 参考稿
├── 02_Templates/             # 单枚币图片切图模板样例
├── 03_Processing/            # 数据处理管线（脚本 + 中间数据）
├── 04_Outputs/               # ★ 交付物（= GitHub Pages 站点仓库根，本 README 所在目录）
│   ├── README.md             # 本文件（同时作为 GitHub 仓库首页）
│   ├── index.html            # 应用主页面（检索 / 排序 / 分类）
│   ├── data.json             # 370 枚币结构化数据（HTTP 异步加载）
│   ├── data.js               # 同数据的全局变量版（file:// 双击兜底）
│   ├── coins/                # 高清币图（1476 张，~900×900px）
│   └── coinsHD/              # HD 源 / 回滚备份（gitignore，不上线）
└── .workbuddy/               # 项目记忆与配置（勿删）
```

---

## 数据处理管线（03_Processing）

源 PDF 为纯图片扫描件（无文字层），需 AI 视觉识别提取。完整链路：

| 步骤 | 脚本 | 说明 |
|------|------|------|
| 1. 渲染 | `render_pdf.py` | PDF 内容页 → 逐页 PNG（供视觉识别） |
| 2. 提取 | `extract_coins_v4.py` | 视觉识别每页 3 枚币的版别名/段谱/周谱/点评/价格/直径/页码，分 6 批输出 `extracted_batch_1..6.json` |
| 3. 修复 | `repair_batch.py` | 修复 AI 输出的 JSON 引号损坏 → `*_fixed.json` |
| 4. 合并 | `merge_extracted.py` | 6 批去重合并 → `coins_full.json`（370 枚） |
| 5. 匹配 | `match_images.py` | 按章节+编号+名称匹配 `coins/` 图片 → `coins_full_matched.json` |
| 6. 构建 | `build_full.py` | 生成前端 `data.json` + `data.js`（路径归一化为正斜杠） |
| —  | `swap_to_hd.py` | 一次性：用 coinsHD 高清图替换旧标准分辨率图 |
| —  | `build_data.py` / `coins_data.json` | 早期 57 枚预览版构建脚本与数据（已被全量库取代，留存备查） |

> 重新生成全量数据：`render_pdf.py → extract_coins_v4.py → repair_batch.py → merge_extracted.py → match_images.py → build_full.py`。

---

## 前端应用（04_Outputs/index.html）

单文件移动优先应用，核心功能：

- **每枚币 = 一张详情卡**：左侧文字区（编号 / 版别名 / 段谱 / 周谱 / 点评 / 估价 / 页码），右侧图片区（彩照 → 拓片正 → 彩背）纵向堆叠，图默认 35mm 近似 1:1 真币尺寸。
- **关键词检索**：跨全部章节匹配 编号/名称/段谱/周谱/点评/估价/直径；多关键词空格分词做 AND；命中片段黄底高亮。
- **底部分类联动**：搜索时相关分类 chip 琥珀色高亮，数字变为该类命中数，无匹配显示 0 并变暗；15 章始终全显。
- **排序**：分类排序（默认，章节顺序）/ 估价排序（点击切换 低→高 ↑ / 高→低 ↓）。
- **加载兜底**：优先 `fetch('data.json')`，纯 `file://` 双击时回退 `data.js` 全局变量。

### 本地预览
```bash
# 在本目录（= 仓库根 / 04_Outputs）执行
python -m http.server 8000     # 然后浏览器打开 http://localhost:8000
# 或直接双击 index.html（依赖 data.js 兜底）
```

---

## 部署（GitHub Pages）

- 仓库：`utahutahutah/ChongNingMap`（Public，默认分支 `main`），本地仓库根 = `04_Outputs/`。
- 发布：Settings → Pages → Deploy from a branch → `main` / `root`。
- 更新流程：修改 `04_Outputs/` 内文件 → commit → `git push origin main` → GitHub Pages 自动更新。

```bash
# 在本目录（= 仓库根 / 04_Outputs）执行
git add . && git commit -m "更新说明"
git push origin main
```

---

## 数据字段（data.json / coins[])

| 字段 | 含义 |
|------|------|
| `id` | 编号（如 NO.001） |
| `name` | 版别名 |
| `chapter` | 所属章（15 类之一） |
| `duanpu` / `zhoupu` | 段谱 / 周谱编号 |
| `description` | 点评文字 |
| `price` | 参考估价 |
| `page_book` | 书内页码 |
| `diameter_mm` | 直径（mm，标准 34.5–35.5） |
| `img_photo` / `img_photo_back` | 彩照正 / 背 |
| `img_rubbing_front` / `img_rubbing_back` | 拓片正 / 背 |
