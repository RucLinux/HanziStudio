# HanziStudio 汉字学习软件 V1.0.2

HanziStudio 是一款用 **C++ / Qt 6** 开发的 Windows 汉字学习软件，聚焦「学字-拼音-笔顺-复习-考试-打印」完整闭环，适合长期系统学习中文。

## 基本信息

- **当前版本**：V1.0.2
- **作者**：RucLinux  
- **官网**：<https://www.myzhenai.com.cn/>  
- **中文介绍**：<https://www.myzhenai.com.cn/hanzi/hanzi-cn.html>  
- **英文介绍**：<https://www.myzhenai.com.cn/hanzi/hanzi-en.html>  

## 下载与安装

> 安装建议：绿色软件，免安装，解压后直接运行程序。

- **天翼云盘下载**：<https://cloud.189.cn/t/QZNjuyJVbIzi>（访问码：`th8u`）
- **夸克网盘下载**：<https://pan.quark.cn/s/0de8ade70d4b>（提取码：`X42D`）
- **百度网盘下载**：<https://pan.baidu.com/s/1NtTPOhA9FHotfzQc4WykGw>（提取码：`r8qa`）

## 核心功能

### 1) 汉字学习
- 每日学习三个汉字
- 经典文本学习模式
- 智能跨文本学习
- 严格避免重复学习

软件会自动选择 3 个不重复汉字进行学习，学习进度按文本独立统计。

### 2) 拼音学习
- 自动获取汉字拼音
- 数字声调转换为声调符号
- 语音朗读（离线，使用系统语音）

使用 Windows 自带的 SAPI 语音引擎，无需联网。

### 3) 笔划学习
- 提供准确笔顺
- SVG 路径描红动画
- 交互式描红练习

### 4) 组词学习
- 数据库获取汉字组词
- 可点击播放
- 增强词汇记忆和语境理解

### 5) 学习记录
- 完整层级学习记录
- 按年/月/日组织
- 支持学习进度统计

### 6) 复习功能
- 已学习汉字平铺显示
- 拼音播放与详情查看
- 智能复习提醒

### 7) 考试系统
- 学习到一定数量后自动开放考试
- 智能生成题目（单选/多选/音频识别等）
- 检验学习成果

### 8) 打印功能
- 生成田字格练习纸
- 支持手写笔迹描绘与保存
- 可自定义练习内容

## 数据规模

- **16,863+** 汉字数据（含偏旁部首等）
- 覆盖拼音、组词、笔划等学习字段
- 组词 **11 万条以上**
- 数据库文件约 **88MB**

## 技术架构

- **C++17**
- **Qt 6**（Widgets、Sql）：图形界面与数据访问
- **SQLite3**：汉字数据与学习记录
- **Windows SAPI**：语音朗读

## 适合哪些人群

- 中文初学者，需要从汉字、拼音和笔顺入门
- 国际中文学习者，需要系统化、可持续的学习路径
- 家长/教师，希望有复习、考试、打印练习配套能力
- 自学用户，希望通过记录和复习机制坚持长期学习

## 系统要求

- **操作系统**：Windows 10（1809 及以上）/ Windows 11，64 位
- **磁盘空间**：建议至少 300MB 可用空间

> V1.0.2 目前只提供 Windows 版。

## 运行方式

绿色版，无需安装 Python 或 Qt。

1. 从上方网盘下载发行包并完整解压到可写目录。
2. 运行 `HanziStudio.exe`。

`HanziStudio.exe` 需要和 `advanced_hanzi_learning.db`、`images/` 以及随包的 DLL、插件目录放在一起，请勿单独移动。

## 使用指南

### 基本流程
1. 选择学习文本
2. 学习当前 3 个汉字
3. 左右切换汉字
4. 点击播放读音
5. 进入描红练习
6. 完成学习并保存记录

### 进阶使用
- 使用「复习」巩固已学汉字
- 达到条件后使用「考试」检验成果
- 使用「打印」生成田字格练习纸
- 在「学习记录」中查看长期进展

## 常见问题

**Q1：首次运行需要注意什么？**  
A：请确认 `advanced_hanzi_learning.db` 与程序在同一目录，并且该目录可写。

**Q2：语音播放不工作怎么办？**  
A：先检查系统音量和音频设备，再确认已安装中文语音（设置 → 时间和语言 → 语音）。

**Q3：学习记录在哪里？**  
A：学习记录保存在 SQLite 数据库中（如 `advanced_hanzi_learning.db`），升级前请先备份该文件，不要用新版里的同名文件直接覆盖，否则学习记录会丢失。

**Q4：如何获取新版本？**  
A：打开“关于”窗口，点击“打开官网”访问 <https://www.myzhenai.com.cn/>。

## 技术支持

- 官方网站：<https://www.myzhenai.com.cn/>
- 技术博客：<https://jiayu.mybabya.com/>

---

© 2025-2026 HanziStudio. All rights reserved.


<img width="1202" height="832" alt="_20260423162529_191_24" src="https://github.com/user-attachments/assets/45615301-6a14-4cc4-98d5-0eb649381348" />


<img width="1582" height="1005" alt="_20260423162517_190_24" src="https://github.com/user-attachments/assets/b19c556a-0dc9-4acb-9d9f-b4319b747fe0" />


<img width="1582" height="1005" alt="_20260423162506_189_24" src="https://github.com/user-attachments/assets/c7d3538a-fc4d-4954-8f11-68e61904226a" />


<img width="1582" height="1005" alt="_20260423162452_188_24" src="https://github.com/user-attachments/assets/a37dd02b-348a-42ff-ba81-08080fb95836" />


<img width="1582" height="1005" alt="_20260423162428_186_24" src="https://github.com/user-attachments/assets/f147ca57-9322-4c4c-ab5e-792181a84226" />



