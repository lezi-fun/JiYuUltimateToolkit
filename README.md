# 🛠️ JiYu Ultimate Toolkit (JUT) —— 极域万能工具箱

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%20%7C%20Python%20%7C%20Java-blue.svg" alt="Languages">
  <img src="https://img.shields.io/badge/Platform-Windows-lightgrey.svg" alt="Platform">
  <img src="https://img.shields.io/badge/Status-Developing-yellow.svg" alt="Status">
  <img alt="GitHub License" src="https://img.shields.io/github/license/lezi-fun/JiYuUltimateToolkit">
  <img alt="GitHub Downloads (all assets, latest release)" src="https://img.shields.io/github/downloads/lezi-fun/JiYuUltimateToolkit/latest/total">
  <img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/lezi-fun/JiYuUltimateToolkit">
</p>

**JiYu Ultimate Toolkit (JUT)** 是一款专为机房环境设计的极域综合辅助工具。它整合了**生存、隐形、联动、对抗**四大模块。通过 C++ 底层 Hook、Python 协议逆向以及 Java 盟友联动网络，构建一个老师看不见的“影子局域网”。

---

## 🔗 快速开始 (Quick Links)

- **仓库地址**: [https://github.com/lezi-fun/JiYuUltimateToolkit/](https://github.com/lezi-fun/JiYuUltimateToolkit/)
- **直接下载**: 请前往 [Releases 页面](https://github.com/lezi-fun/JiYuUltimateToolkit/releases) 下载最新打包好的 **`JiYuUltimateToolkit.exe`**。

---

## 🚀 核心功能亮点 (Highlight Features)

- 🖥️ **混合交互架构 (Hybrid UI)**：同时支持 **Native 应用窗口**、独特的**四角鼠标快捷组合键**（参考 MythwareKiller 交互逻辑）以及通过本地端口访问的 **HTML5 远程看板**。
- 🖼️ **桌面伪装屏障 (Smart Shield)**：反监视功能升级，老师截屏时看到的将是“你在努力学习”的预设桌面图像，而非黑屏。
- 🛡️ **键盘锁防护 (Anti-KBDLock)**：集成专门的守护程序，通过对抗极域的键盘钩子，确保在被锁定时依然能使用快捷键 (参考 MythwareKiller)。
- 🌐 **盟友网格 (Ally Mesh)**：自动发现局域网战友，实现状态共享、私密加密聊天与代为解锁救援。

---

## 📅 开发功能清单 (Checklist)

### 🔹 第一阶段：生存核心 (Survival Core)
- [ ] **窗口化广播**：拦截全屏 API，将强制全屏转为普通窗口 (参考 JiYuTrainer/**MythwareKiller**)
- [ ] **驱动终结者**：一键停止 `TDNetFilter` / `TDFileFilter` 驱动 (参考 MythwareToolkit)
- [ ] **增强型静默挂起**：整合 `pssuspend` 逻辑，精准挂起极域主进程 (参考 **MythwareKiller**)
- [ ] **键盘锁防御**：运行子程序对抗极域的键盘锁定逻辑 (参考 **MythwareKiller**)

### 🔹 第二阶段：隐形与防御 (Stealth & Defense)
- [ ] **桌面伪装屏障**：反监视功能，老师截屏时显示预设的“正常桌面” (自研改良)
- [ ] **鼠标四角快捷键**：鼠标在屏幕四角按下组合键执行对应的隐藏/解控操作 (参考 **MythwareKiller**)
- [ ] **一键老板键**：全局热键响应，瞬间切回“普通学生”状态 (自研)

### 🔹 第三阶段：盟友网格 (Ally Mesh Discovery)
- [ ] **UDP 自动探测**：自动发现局域网内的在线盟友 (自研 P2P 协议)
- [ ] **战友状态雷达**：Java UI 实时显示盟友 IP、是否被控、心跳状态
- [ ] **影子通讯隧道**：端到端 AES 加密聊天，绕过极域过滤

### 🔹 第四阶段：联动作战 (Collaborative Ops)
- [ ] **远程紧急救援**：盟友被锁时，远程向其 IP 发送伪造教师解锁包 (参考 Jiyu_udp_attack)
- [ ] **分布式 IP 扫描**：分担扫描任务，极速锁定教师端 IP
- [ ] **同步指令分发**：群体同步操作（如一键集体退出广播）

### 🔹 第五阶段：超级资源工具箱 (Ultimate Extensions)
- [ ] **极域密码探测**：自动读取并计算极域解控密码 (参考 JiYuTrainer/MythwareToolkit/**MythwareKiller**)
- [ ] **P2P 文件高速传**：盟友间点对点绕过 U 盘锁定极速互传文件 (自研)
- [ ] **下课一键归位**：快速清理所有工具运行痕迹并还原驱动/服务状态

---

## 🛠️ 安装说明 (Usage)

1. **下载**: 从仓库 **[Releases](https://github.com/lezi-fun/JiYuUltimateToolkit/releases)** 下载 `.exe` 文件。
2. **三模交互**: 
    - **Native**: 操作主程序窗口。
    - **Quick-Shot**: 鼠标移至屏幕四角并按下左右键执行紧急任务。
    - **Web-Remote**: 手机或本机访问 `http://127.0.0.1:58210`。
3. **协作**: 运行后，你的“盟友看板”将自动搜索局域网战友。

---

## ⚖️ 免责声明 (Disclaimer)

本项目仅用于 **计算机网络安全教学与软件兼容性研究**。严禁将其用于非法用途、物理攻击或恶意破坏正常教学秩序。使用者需承担因私自使用本工具引起的一切法律及纪律责任。

---

## 📄 许可证 (License)

本项目采用 [Apache-2.0 license](LICENSE) 开源协议。
