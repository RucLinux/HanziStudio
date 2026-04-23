# HanziStudio 汉字学习软件

HanziStudio 是一款支持 **Windows / Linux** 的汉字学习软件，聚焦「学字-拼音-笔顺-复习-考试-打印」完整闭环，适合长期系统学习中文。

## 基本信息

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
- 语音朗读（本地 + 在线可选）

集成了 Windows SAPI（Windows）与在线语音方案（可选），支持自动降级。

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
- 数据库文件约 **68MB**

## 技术架构

### 主要技术
- **Python**
- **PyQt5**：主图形界面与交互框架
- **SQLite3**：学习数据存储
- **pypinyin**：拼音转换

### 可选与平台相关能力
- **Windows SAPI / pywin32**：Windows 语音与系统集成
- **gTTS（可选）**：在线语音支持
- **cryptography（可选）**：数据加密相关能力

## 适合哪些人群

- 中文初学者，需要从汉字、拼音和笔顺入门
- 国际中文学习者，需要系统化、可持续的学习路径
- 家长/教师，希望有复习、考试、打印练习配套能力
- 自学用户，希望通过记录和复习机制坚持长期学习

## 系统要求

- **操作系统**：Windows 7/10/11、Linux（主流发行版）
- **Python 版本**：建议 Python 3.8+
- **磁盘空间**：建议至少 100MB 可用空间

## 双系统支持说明

- **Windows**：提供完整功能体验（含 Windows 语音相关能力）
- **Linux**：支持核心学习功能（汉字/拼音/笔顺/复习/考试/记录/打印）
- 同一套学习数据可持续使用，适合双系统环境下长期学习

## 运行方式

### Windows系统：直接运行绿色版（推荐）
1. 从上方网盘下载发行包并解压。  
2. 进入对应平台目录（Windows 或 Linux）。  
3. 运行主程序 `HanziStudio.exe` 即可。  

### Linux系统：双击运行

> Linux 版本已打包完成，解压后将 `Hanzi Studio` 修改成 `HanziStudio` 即可。

1) 安装依赖

```bash
pip install PyQt5 pypinyin
```

可选依赖（按需）：

```bash
pip install cryptography gtts pillow pywin32
```

> 说明：`pywin32` 和 Windows SAPI 仅在 Windows 下使用；Linux 下建议优先使用已打包的 `HanziStudio` 可执行程序。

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
A：首次运行会创建或初始化本地数据库，请确保程序目录可写且磁盘空间充足。

**Q2：语音播放不工作怎么办？**  
A：先检查系统音频设备；Windows 下请确认系统语音组件可用。在线语音不可用时，程序会降级处理。

**Q3：学习记录在哪里？**  
A：学习记录保存在 SQLite 数据库中（如 `advanced_hanzi_learning.db`），升级前建议先备份该文件。

## 技术支持

- 官方网站：<https://www.myzhenai.com.cn/>
- 技术博客：<https://jiayu.mybabya.com/>

---

© 2025 HanziStudio. All rights reserved.


<img width="1202" height="832" alt="_20260423162529_191_24" src="https://github.com/user-attachments/assets/45615301-6a14-4cc4-98d5-0eb649381348" />


<img width="1582" height="1005" alt="_20260423162517_190_24" src="https://github.com/user-attachments/assets/b19c556a-0dc9-4acb-9d9f-b4319b747fe0" />


<img width="1582" height="1005" alt="_20260423162506_189_24" src="https://github.com/user-attachments/assets/c7d3538a-fc4d-4954-8f11-68e61904226a" />


<img width="1582" height="1005" alt="_20260423162452_188_24" src="https://github.com/user-attachments/assets/a37dd02b-348a-42ff-ba81-08080fb95836" />


<img width="1582" height="1005" alt="_20260423162428_186_24" src="https://github.com/user-attachments/assets/f147ca57-9322-4c4c-ab5e-792181a84226" />

