# 默契共鸣（Unspoken Resonance）

[![Platform](https://img.shields.io/badge/Platform-Windows%2064--bit-0078D6)](#下载与运行)
[![Engine](https://img.shields.io/badge/Engine-Godot%204.7-478CBF)](#技术与署名)
[![Release](https://img.shields.io/badge/Release-v0.3.0-2EA44F)](https://github.com/alldnn0721-prog/unspoken-resonance-release/releases/latest)

**《默契共鸣》** 是一款 2D 像素风格双人回合制协作战斗游戏。你与一名接入大语言模型的 AI 法师队友共享生命值，在无法打字、也看不到对方所选符文的限制下，仅依靠 **8 个无预设含义的抽象图标** 与每回合结束后的 **「赞 / 踩」反馈** 建立默契，通过隐藏选招与组合施法共同击败两关 Boss。

---

## 下载与运行

> 前往 [**Releases 最新版本页面**](https://github.com/alldnn0721-prog/unspoken-resonance-release/releases/latest) 下载可运行游戏（无需安装，无需配置运行库）：

| 发布文件 | 体积 | 适用场景 | 直接下载 |
|---|---:|---|---|
| `UnspokenResonance-v0.3.0-Windows-x64.zip` | 约 40 MB | **推荐**：体积更小、下载更快，解压后双击 `默契共鸣.exe` 运行（附带离线说明） | [下载 ZIP](https://github.com/alldnn0721-prog/unspoken-resonance-release/releases/download/v0.3.0/UnspokenResonance-v0.3.0-Windows-x64.zip) |
| `UnspokenResonance-v0.3.0-Windows-x64.exe` | 约 109 MB | 免解压单文件直启版，下载完成后直接双击运行 | [下载 EXE](https://github.com/alldnn0721-prog/unspoken-resonance-release/releases/download/v0.3.0/UnspokenResonance-v0.3.0-Windows-x64.exe) |
| `SHA256SUMS.txt` | < 1 KB | 用于校验上述发布包完整性 | [下载校验文件](https://github.com/alldnn0721-prog/unspoken-resonance-release/releases/download/v0.3.0/SHA256SUMS.txt) |

### 运行环境要求
- **操作系统**：Windows 10 / Windows 11（64 位）
- **显卡**：支持 Direct3D 12 的常见集成显卡或独立显卡
- **网络**：接入大模型 AI 队友需要可访问 OpenAI 兼容接口的网络环境；未配置 API 时也可离线启动并用默认队友体验完整流程

### 首次运行提示（Windows SmartScreen）
由于个人独立作品未购买商业代码签名证书，Windows Defender SmartScreen 首次启动可能弹出“Windows 已保护你的电脑”提示。确认文件来自本仓库 Releases 且 SHA-256 校验一致后，点击 **「更多信息」->「仍要运行」** 即可正常游玩。

---

## 实机画面预览

| 主界面与选关 | 系统与大模型队友设置 |
| :---: | :---: |
| ![标题界面](screenshots/title_1080p.png) | ![系统与队友设置](screenshots/settings_1080p.png) |

| 第 1 关：迷雾林地 · 骷髅领主 | 第 2 关：幽暗菌沼 · 深林菌王 |
| :---: | :---: |
| ![第1关战斗画面](screenshots/battle_1080p.png) | ![第2关战斗画面](screenshots/battle_stage2_1080p.png) |

| 战斗结算与 AI 总评预览 | 战后总评与默契复盘（暗号揭秘与全回合记录） |
| :---: | :---: |
| ![结算界面](screenshots/battle_result_1080p.png) | ![战后默契复盘](screenshots/battle_review_1080p.png) |

---

## 核心玩法与规则速览

### 1. 每回合协作流程
1. **观察 Boss 意图**：Boss 头顶提前公开本回合行动与数值，并按固定四回合循环出招。
2. **10 秒无言沟通与隐藏选招**：在 10 秒倒计时内，可点击左下角 **8 个抽象图标** 与 AI 队友互发气泡信号，同时点击右下角 **5 枚符文（攻 / 防 / 回 / 辅 / 爆）** 隐藏选择出招；双方看不到彼此当前选中的符文。
3. **同时公开与组合施法**：倒计时结束双方同时公开符文，两枚符文按无序组合结算效果并播放对应组合魔法阵与特效。
4. **回合评价与默契演化**：交流与结算阶段均可点击 **像素大拇指「赞 / 踩」图标** 评价本回合配合，回合结束时将反馈随最近 6 轮历史发送给 AI 队友，帮助其理解你的图标习惯并调整后续出招。
5. **AI 固定随机图标体系**：每轮游玩初始化时由程序随机固定一套 AI 图标对应表，整轮对局内（含切关与重玩）保持稳定一致，供玩家逐步破译并与 AI 双向磨合。
6. **战后一次性总评与默契复盘**：战斗过程保持每回合极速响应、零多余文字输出；仅在游戏结束进入结算时后台请求 1 次完整战后总评。在结算面板点击 **「默契复盘」** 即可查看默契评级（`S / A / B / C`）、AI 整体总评、关键回合点评、下局配合建议、**AI 本局固定暗号表揭秘**、玩家暗号归纳与完整逐回合记录（未配置大模型时自动回退本地统计复盘）。

### 2. 双关卡与 Boss 循环
- 我方两名法师共享 **100 点生命上限**；**无回合上限**，击败 Boss 即胜利，我方生命归零即失败。
- 护盾仅在当回合有效，回合结束自动清零；治疗不超过我方生命上限。
- 实际伤害公式：`实际伤害 = max(0, 攻击数值 - 目标护盾)`。

| 关卡 | Boss 名称与生命 | 第 1 回合 | 第 2 回合 | 第 3 回合 | 第 4 回合 |
|---|---|---:|---:|---:|---:|
| 第 1 关 · 迷雾林地 | 骷髅领主（120 HP） | 攻击 18 | 防御 +16 盾 | 攻击 18 | 重击 48 |
| 第 2 关 · 幽暗菌沼 | 深林菌王（150 HP） | 防御 +20 盾 | 攻击 20 | 重击 48 | 攻击 20 |

> Boss 防御回合会在玩家施法前获得护盾，且该回合不攻击；第 5 回合重新从第 1 项循环。

### 3. 15 种无序符文组合表
每次使用 **爆（`burst`）** 会先扣除队伍 **8 点生命（无视护盾）**；若爆扣血直接导致我方生命归零则立即战败。游戏中随时可点击右上角 **「组合」** 按钮暂停查阅。

| 组合（不区分顺序） | 对 Boss 伤害 | 队伍护盾 | 队伍恢复 | 生命消耗 | 说明 |
|---|---:|---:|---:|---:|---|
| 攻 ＋ 攻 | 20 | 0 | 0 | 0 | 基础双攻 |
| 攻 ＋ 防 | 10 | 10 | 0 | 0 | 攻防兼顾 |
| 攻 ＋ 辅 | 30 | 0 | 0 | 0 | 强化输出（无代价） |
| 攻 ＋ 爆 | 40 | 0 | 0 | 8 | 爆发输出 |
| 防 ＋ 防 | 0 | 20 | 0 | 0 | 基础防御 |
| 防 ＋ 回 | 0 | 10 | 8 | 0 | 防御恢复 |
| 防 ＋ 辅 | 0 | 30 | 0 | 0 | 强化防御 |
| 防 ＋ 爆 | 0 | 48 | 0 | 8 | 爆发防御（抵御重击） |
| 回 ＋ 回 | 0 | 0 | 16 | 0 | 基础治疗 |
| 回 ＋ 辅 | 0 | 0 | 24 | 0 | 强化治疗 |
| 攻 ＋ 回 / 辅 ＋ 辅 | 0 | 0 | 0 | 0 | 失败组合（无效果） |
| 回 ＋ 爆 / 辅 ＋ 爆 | 0 | 0 | 0 | 8 | 失败组合（仍扣爆血） |
| 爆 ＋ 爆 | 0 | 0 | 0 | 16 | 失败组合（仍扣双倍爆血） |

---

## 配置大模型 AI 队友

游戏支持任意 **OpenAI Chat Completions 兼容接口**（如 DeepSeek、OpenAI、硅基流动、OpenRouter 或本地 Ollama / vLLM 等）。

1. 启动游戏后，在主界面点击 **「Set」**（或战斗中按 `Esc` 打开暂停菜单点击 **「系统设置」**）。
2. 依次填写三项配置：
   - **API 请求地址（URL）**：例如 `https://api.deepseek.com` 或完整地址 `https://api.openai.com/v1/chat/completions`（程序会自动补全 `/v1/chat/completions`）。
   - **申请模型名称（Model）**：例如 `deepseek-chat`、`gpt-4o-mini` 等响应较快的对话模型。
   - **API Key**：你的对应服务商密钥。
3. 点击 **「测试连接」** 验证连通，提示成功后点击 **「保存配置」** 即可开始对局。

> **隐私与本地存储说明**：API 配置仅保存在你本机目录 `%APPDATA%\Godot\app_userdata\默契共鸣\llm_settings.cfg`，仅用于由你的电脑直接请求你填写的接口地址，不会上传至任何第三方服务器。

---

## 快捷键与画面设置

| 按键 / 入口 | 功能 |
|---|---|
| `F11` 或 `Alt + Enter` | 随时在窗口化与无边框全屏之间切换（主界面、战斗中、暂停时均生效） |
| `Esc` | 战斗中打开/关闭暂停菜单，或关闭当前弹窗与新手教程 |
| 主界面 `Set` / 暂停菜单「系统设置」 | 切换显示模式（窗口化 / 无边框全屏 / 独占全屏）与窗口分辨率预设（支持高 PPI 屏自适应清晰渲染与 16:10 宽屏无黑边） |
| 战斗右上角「组合」 | 暂停并查看完整 15 种组合效果与当前关卡 Boss 循环 |
| 暂停菜单「新手教程」 | 随时重新查看 4 步交互式引导 |

---

## 常见问题

- **不填 API Key 能玩吗？**
  可以。未配置大模型接口时，倒计时结束会自动回退默认队友出招，可用于熟悉界面、符文特效与 Boss 节奏；接入真实大模型后可体验完整的无言图标沟通与赞/踩默契磨合。
- **大模型响应慢怎么办？**
  建议优先选用低延迟非深度思考模型（如 `deepseek-chat`、`gpt-4o-mini`、`gemini-2.5-flash` 等）。游戏默认在请求中关闭思考链并限制输出长度以降低延迟。
- **如何校验下载文件完整性？**
  在 PowerShell 中运行 `Get-FileHash .\UnspokenResonance-v0.3.0-Windows-x64.zip -Algorithm SHA256`，对照 `SHA256SUMS.txt` 中的哈希值即可。

---

## 更新日志

### v0.3.0（2026-12-03）
- 完整实装双关卡与双 Boss：第 1 关「迷雾林地 · 骷髅领主（120 HP）」与第 2 关「幽暗菌沼 · 深林菌王（150 HP）」，支持标题界面选关、通关衔接与全通结算。
- 彻底移除 20 回合上限，仅以击败 Boss 或我方生命归零判定胜负；新增 `56×56` 像素点赞 / 点踩图标反馈按钮并在回合结束传给 AI 队友调整后续策略。
- 新增游戏结束一次性「战后总评与默契复盘」弹窗：战斗中保持极速 64 token 决策不变，战后并发预加载 1 次大模型总评，支持在结算界面预览并点开查看关键回合点评、AI 本局固定暗号表揭秘、玩家暗号归纳与逐回合实际结算记录（离线自动回退本地复盘）。
- 实装 AI 初始化固定随机图标表与“先理解人类、积极使用辅/爆增幅位、再让人类读懂你”的双向协作提示词策略。
- 升级高 PPI 原生 `canvas_items` 清晰渲染、像素中文字体锐化、高分屏窗口自适配、16:10 去黑边舞台布局，以及设置面板画面切换与 `F11` / `Alt+Enter` 快捷全屏。
- 实装首次进入 4 步高亮新手教程、主角与 Boss 像素溶解击败特效及专属应用图标。

---

## 技术与署名

本游戏使用 **Godot Engine 4.7**（MIT License）制作，向以下开源字体与像素美术创作者致谢（完整协议与出处链接见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)）：

- **背景像素画**：Luis Zuno (`@ansimuz`)，CC-BY-3.0
- **符文与交流图标**：Matt Firth (`shikashipx`) & `game-icons.net`，CC-BY-4.0 / CC-BY-3.0
- **UI 像素边框**：Kenney (`UI Pack - Pixel Adventure`)，CC0 1.0
- **法师与 Boss 角色像素动画**：LuizMelo (`Wizard Pack` / `Evil Wizard 3` / `Monsters Creatures Fantasy`)，CC0 1.0
- **魔法阵与法术特效**：Mira Forge (`Free Pixel Spell Effects` / `Free Pixel Magic Circles`)、reodesuxz (`Pixel Spell and Magic FX`)、Willosuna (`Magic Spells VFX Lite`)
- **像素中文字体**：Fusion Pixel Font (`fusion-pixel-12px-proportional-zh_hans`)，SIL OFL 1.1
