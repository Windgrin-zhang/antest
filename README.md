# antest

# Android 已提交工程修改指南

**合订本：[下载全部 5 个工程的完整修改教程（91 页）](guides/00_Android_Exam_Complete_Guide.pdf)**

合订本顺序：Ass3 MVP → Ass3 MVVM → Ass3 MVI → Ass4 联网版 → Ass5 存储版。起始页分别为 1、16、31、46、66；保留分册书签和各册目录跳转。

5 份独立的中文图文 PDF，以原提交 ZIP 为依据。每份从 **Part 1 改名** 开始，再讲 **Part 2 沿原架构换题**。点击 PDF 首页目录可跳转；黄底为原代码，绿色为改动示例，红箭头指操作位置。

| 对应工程 | 指南 | 页数 | 重点 |
| --- | --- | ---: | --- |
| Ass3 / BMI-MVP | [MVP 修改指南](guides/01_Ass3_MVP.pdf) | 15 | Presenter / View 回调、计算、菜单、双语、横屏、状态恢复 |
| Ass3 / BMI-MVVM | [MVVM 修改指南](guides/02_Ass3_MVVM.pdf) | 15 | LiveData / SavedStateHandle、一次性导航、输入与报告 |
| Ass3 / BMI-MVI | [MVI 修改指南](guides/03_Ass3_MVI.pdf) | 15 | Intent / Store / Reducer / State / Effect |
| Ass4 / BMI-MVVM | [MVVM 联网版修改指南](guides/04_Ass4_MVVM_Network.pdf) | 20 | POST、JSON、语言、异步状态、重试、缓存、Key / 模型设置 |
| Ass5 / BMI-Storage | [MVVM 存储版修改指南](guides/05_Ass5_MVVM_Storage.pdf) | 26 | 联网功能、SharedPreferences、SQLite、迁移、同日覆盖、月度查询与 Canvas |

每册还包括安装 ID / Java 包名 / 类名重构、新增字段、Intent 传值、新 Activity、布局和资源、编译排错与交件检查。Fragment / RecyclerView 等原提交没有的功能，明确标为“新增定位”，提供接入步骤。

## 使用方式

1. 先复制自己对应的原提交工程，再按指南修改副本；保留原 ZIP。
2. 行号对应未修改的原提交。改动后通过类名、方法名和原代码查找，不继续机械套用旧行号。
3. 绿色片段是局部新增 / 替换示例，不是完整工程。例子以 `ExamApp` 为新名字，以正数求和演示换公式。
4. 完成一段就编译并运行。教程不能代替题目要求的源码、APK 和真实截图。
5. 作为考前学习材料使用；考场可参考的资料以教师最终要求为准。

## 原文件依据

- Ass3：`60322385_ZhangZirui_Assignment03.zip` 内三个独立根工程。
- Ass4：`60322385_ZhangZirui_Assignment04.zip` 内 `BMI-MVVM/`。
- Ass5：`Assignment05_ZhangZirui_60322385.zip` 内 `BMI-Storage/`。

本仓库放 5 份独立 PDF、1 份合订本和本索引，不包含原源码包、APK、构建缓存或 API Key。

## 检查记录

- 共 91 页，逐页检查标题、页码、文本边界和目录链接。
- 746 处原代码行与对应 ZIP 核对。
- 每个工程的示例公式在独立临时 Model 副本中执行：`3 + 4 = 7`、`1.5 + 2.5 = 4`。
- 修改指南未更改原提交源码；未对新增 Fragment / RecyclerView 路线声称已完成整工程构建验证。
