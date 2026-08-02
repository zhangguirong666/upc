# UPC-B 方法伪代码仓库

本仓库已按照 GitHub 项目的标准形式整理，用于公开 UPC 与 UPC-B 骨架重建流程的**非可执行伪代码、元数据模板和复现协议**。

## 仓库中包含

- 字体扫描和字体元数据字段；
- 字体族级训练集、验证集、测试集拆分；
- Unicode 清单格式和蒙古文基础字符示例；
- 字体来源及许可证元数据模板；
- 骨架提取、细化、断裂修复、伪分支删除和拓扑验证；
- 骨架图、Pathlet、UPC 代码簿和 UPC-B 编码；
- Transformer、循环网络、像素基线、确定性解码和消融实验；
- 阈值选择、随机种子、批次大小和精度模式；
- Dice、IoU、clDice、Chamfer 距离和拓扑指标；
- model-only 与 end-to-end 计时方案；
- 人工抽样审计、失败案例和结果表结构；
- GitHub 所需 README、LICENSE、CITATION、Issue、PR 和贡献规范。

## 仓库中不包含

- 可执行 Python、C++、Shell 或 Notebook 代码；
- 私有字体文件和完整训练数据；
- 已训练模型权重；
- K-means 代码簇中心；
- 未公开的底层工程实现和异常处理表。

因此，其他研究者可以依据该仓库理解和重新实现方法，但不能直接运行仓库，也不能仅依靠该仓库精确复现论文数值。

## 上传前必须处理

请在 GitHub 上传前全文搜索 `REPLACE_ME`，填写作者、论文题目、DOI、仓库地址、硬件环境、batch size、精度模式、阈值范围及真实字体许可证信息。

不要将该仓库称为 `full source-code release`。建议称为：

> Methodological pseudocode and reproducibility protocol repository
