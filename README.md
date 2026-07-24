# 同态加密文献雷达（Homomorphic Encryption Literature Radar）

基于 **CCF 推荐国际学术会议和期刊目录（第七版，2026年3月）**，逐期刊/会议检索 **2022-01 至 2026-07** 期间 CCF 目录内 **50 种期刊/会议**发表的 **481 篇同态加密（HE/FHE）研究论文**，提供可交互的文献浏览、检索与计量可视化。

在线访问：https://szy12021130.github.io/homomorphic-encryption-radar/

## 覆盖领域

- **网络与信息安全**：CRYPTO、EUROCRYPT、ASIACRYPT、PKC、TCC、CCS、IEEE S&P、USENIX Security、NDSS、CHES、FSE、FC、TDSC、TIFS、JoC 等
- **计算机体系结构**：ISCA、MICRO、ASPLOS、HPCA、DAC、SC、TC、TPDS、TCAD 等（HE 硬件加速）
- **人工智能**：NeurIPS、ICML、AAAI、IJCAI、JMLR（HE × 机器学习）
- **计算机网络**：TMC、TON、JSAC、INFOCOM 等（HE 应用）
- **数据工程**：SIGMOD、VLDB、ICDE、TKDE（加密数据库与查询）

## 功能特性

- **期刊/会议折叠面板**：一个期刊或会议一栏，按发文量排序，点击展开全部论文（标题、作者、年份、摘要、研究方向标签、DOI 链接、被引数）
- **分页浏览**：每页 9 栏，共 6 页
- **站内检索**：全局跨库检索 + 每个期刊/会议下拉框内独立检索（标题/摘要/作者，支持空格多词）
- **排序功能**：时间（新→旧/旧→新）、被引量
- **年份趋势**：每个期刊/会议面板内嵌 2022–2026 发表趋势图
- **统计可视化**：发文量排行（按 CCF-A/B/C 着色）、Top 8 期刊年份堆叠趋势、研究方向分布环图
- **筛选器**：期刊/会议类型、CCF 等级多维度筛选

## 数据说明

| 项目 | 说明 |
|------|------|
| 时间范围 | 2022-01 ~ 2026-07 |
| 论文总量 | 481 篇 |
| 覆盖阵地 | 50 种 CCF 期刊/会议 |
| 检索词 | homomorphic / CKKS / TFHE / BGV / BFV（标题级，dblp） |
| 数据来源 | dblp API（逐期刊/会议流枚举）、Semantic Scholar（摘要与被引补全） |
| 数据文件 | `public/he_data.json` |

方向标签：FHE方案与理论基础、HE硬件与系统加速、HE编译器与工具链、隐私机器学习与密文推理、联邦学习与HE、加密数据库与查询检索、多方计算与隐私协议、生物医疗与健康数据、物联网与云应用安全、综述与评测基准。

## 本地运行

```bash
npm install
npm run dev      # 开发预览
npm run build    # 构建到 dist/
```

## 技术栈

React 18 + TypeScript + Vite + Tailwind CSS + Recharts
