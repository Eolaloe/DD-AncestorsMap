[English](../../README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · **中文**

# Ancestor's Map — DD Field Guide

**在游戏画面上，直接查看《暗黑地牢》隐藏的数值与信息。**

这是一款《暗黑地牢》一代的游戏内叠加显示工具。它从游戏内存和存档中读取当前状态，结合已启用的DLC与模组数据，按照游戏本身的公式计算各项数值。

[![Release](https://img.shields.io/github/v/release/Eolaloe/DD-AncestorsMap)](https://github.com/Eolaloe/DD-AncestorsMap/releases/latest) [![Downloads](https://img.shields.io/github/downloads/Eolaloe/DD-AncestorsMap/total)](https://github.com/Eolaloe/DD-AncestorsMap/releases) [![License](https://img.shields.io/badge/license-custom-blue)](../../LICENSE)

[![下载最新版本](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-blue?style=for-the-badge)](https://github.com/Eolaloe/DD-AncestorsMap/releases/latest)

[完整功能列表](#完整功能列表) · [使用指南](guide.md) · [更新日志](CHANGELOG.md)

个人使用免费 · 支持模组 · 不直接修改游戏文件。内存读写范围与操作辅助功能详见[安全说明](#安全说明)。

<!-- SHOT S1: 오버레이 전투 움짤 8 ~ 10초(영어 · 1600×900) — 기술을 바꿀 때마다 적 머리 위 값이 바뀌는 장면. 찍으면 같은 이름으로 덮어쓰기 -->
<img src="../../images/overlay_hero.webp" width="100%" alt="游戏画面上的叠加显示——敌人头顶的伤害、命中、暴击概率与行动顺序">

- **集中查看当前启用的模组内容。** 自动合并已启用模组的数据，在一处查看模组新增或修改的敌人、技能、饰品、怪癖等详细信息。
- **出手前，先比较目标。** 根据当前装备、增益和目标抗性，预览对各个目标的伤害，以及命中、暴击和施加效果的概率。
- **进入下一间房前，先看地图。** 查看敌人阵容、奇物交互结果和陷阱。全图、敌人信息和饥饿格子的显示可以分别开关。
- **用保存的配置准备出征。** 载入队伍预设，为全队一键装备饰品，再按补给推荐表自动购买。

> 本工具在AI（Claude、Codex）的协助下开发。策划、游戏内测试和最终决策均由作者负责。

## 完整功能列表

<table>
<tr>
<td valign="top" width="380">
<b>通用</b>
<ul>
<li><b>独立窗口模式</b><br><sub>在一个窗口集中查看信息；不再新增功能</sub></li>
<li><b>叠加显示模式</b><br><sub>在游戏画面对应位置显示信息</sub></li>
<li><b>模组与DLC支持</b><br><sub>采用已启用模组与DLC的实际数值</sub></li>
<li><b>图鉴</b><br><sub>搜索敌人、饰品、特质、疾病</sub></li>
<li><b>支持四种语言</b><br><sub>沿用游戏官方术语</sub></li>
<li><b>皮肤骨骼分离</b><br><sub>同一职业可同时使用骨骼不同的皮肤模组</sub></li>
<li><b>选择上一个皮肤</b><br><sub>右键单击英雄窗口中的皮肤按钮</sub></li>
<li><b>高分辨率皮肤</b><br><sub>提升皮肤分辨率，减轻锯齿</sub></li>
<li><b>英雄选择范围</b><br><sub>使用大型皮肤时，高亮、左键和右键也作用于同一英雄</sub></li>
<li><b>背包堆积量</b><br><sub>调整原版与模组物品的堆叠数量</sub></li>
<li><b>跳过旁白</b><br><sub>首领与剧情任务中跳过等待先祖旁白的加载画面</sub></li>
</ul>
</td>
<td valign="top" width="380">
<b>城镇</b>
<ul>
<li><b>综合统计</b><br><sub>比较全体英雄的累计记录</sub></li>
<li><b>建筑升级规划</b><br><sub>对比升级费用与现有资源</sub></li>
<li><b>建筑窗口切换</b><br><sub>按Q、E切换到上一个或下一个建筑</sub></li>
<li><b>隐藏屠夫赛场</b><br><sub>在城镇设置中选择是否显示图标</sub></li>
<li><b>禁用庭院城镇事件</b><br><sub>阻止覆盖其他城镇事件的重复压力事件</sub></li>
<li><b>队伍预设</b><br><sub>按存档保存，可载入上次使用的队伍</sub></li>
<li><b>饰品预设</b><br><sub>每个职业可存10套，全队一键装备</sub></li>
<li><b>饰品排序</b><br><sub>按属性排序存放的饰品・职业专属饰品头像</sub></li>
<li><b>随机组队</b></li>
<li><b>补给推荐与自动购买</b><br><sub>按推荐数量补齐，多余物品卖回商店</sub></li>
<li><b>名册快速导航</b><br><sub>名册旁的滚动条・Home・End・Page Up・Page Down・按等级或职业排序时显示刻度</sub></li>
</ul>
</td>
</tr>
<tr>
<td valign="top" width="380">
<b>远征</b>
<ul>
<li><b>速度设置（倍速模式）</b><br><sub>分别调整前进、后退、战斗、侦察和房间切换速度</sub></li>
<li><b>自动隐藏地图要素统计</b><br><sub>鼠标在叠加地图左下角停留0.5秒后显示地图要素统计和补给统计</sub></li>
<li><b>详细地牢地图</b><br><sub>显示每个格子的奇物、陷阱和敌人阵容</sub></li>
<li><b>全图显示</b><br><sub>提前查看未探索区域</sub></li>
<li><b>防剧透设置</b><br><sub>仅显示已知区域、隐藏敌人信息</sub></li>
<li><b>任务进度与路线指引</b><br><sub>通往目标、钥匙和首领房间的路线</sub></li>
<li><b>地图要素统计</b><br><sub>剩余战斗、奇物和陷阱的数量；关闭叠加地图后也会显示在原版地图下方</sub></li>
<li><b>特殊遭遇</b><br><sub>出现概率与已确认的位置</sub></li>
<li><b>点击地图前往房间</b></li>
<li><b>对象信息与交互卡片</b><br><sub>比较结果与概率，直接在卡片上选择操作</sub></li>
<li><b>补给品使用地点汇总</b><br><sub>列出各补给品的可用地点，并统计地点数量</sub></li>
<li><b>陷阱前自动停步</b></li>
<li><b>奇物前自动切换英雄</b><br><sub>自动选择古董商人</sub></li>
<li><b>自动使用火炬</b><br><sub>维持所选亮度，也可保持全黑；Shift + T 降低亮度，Shift + Ctrl + T 熄灭</sub></li>
<li><b>锁定画面色调</b><br><sub>无论火炬亮度如何，都保持最高亮度的色调</sub></li>
<li><b>侦察与夜袭概率</b></li>
<li><b>物品栏自动整理与售价</b><br><sub>合并物品堆叠并重新排序</sub></li>
<li><b>自动收集日记</b><br><sub>日记作为战利品出现时立即登记</sub></li>
<li><b>远征等级限制</b><br><sub>默认・放宽・解除</sub></li>
<li><b>单手操作</b><br><sub>远征中的大部分操作可用键盘完成（W・A・S・D・Q・E・Space），可与鼠标操作同时使用</sub></li>
<li><b>活动日志与统计</b><br><sub>最近10次远征的战斗、探索统计及各英雄的贡献</sub></li>
</ul>
</td>
<td valign="top" width="380">
<b>战斗</b>
<ul>
<li><b>行动顺序</b><br><sub>已确定的顺序与下一个行动的概率</sub></li>
<li><b>伤害与概率预览</b><br><sub>对各目标的伤害、命中率与暴击率</sub></li>
<li><b>当前状态效果</b><br><sub>剩余持续时间与下次行动时的持续伤害</sub></li>
<li><b>拖延警告</b><br><sub>增援风险、阻止增援的行动</sub></li>
<li><b>撤退概率与结果</b></li>
<li><b>恢复默认阵型</b><br><sub>战斗后自动恢复，也可按Caps Lock恢复</sub></li>
<li><b>美德 : 痛苦比例</b><br><sub>以 5 为单位调整压力判定的基础痛苦概率</sub></li>
</ul>
</td>
</tr>
</table>

<table>
<tr>
<!-- SHOT S2: 오버레이 지도 — 전체 지도 공개 · 보스방까지 길 안내 (영어 · 1600×900) -->
<td width="380" align="center"><img src="../../images/overlay_map.webp" alt="全图显示"><br><sub>全图显示</sub></td>
<!-- SHOT S3: 함정 · 골동품 앞 게임 화면 가운데 상호작용 카드 (영어 · 1600×900) -->
<td width="380" align="center"><img src="../../images/overlay_card.webp" alt="对象信息与交互卡片"><br><sub>对象信息与交互卡片</sub></td>
</tr>
<tr>
<!-- SHOT S4: 원정대 프리셋 판 (영어 · 1600×900) -->
<td width="380" align="center"><img src="../../images/overlay_preset.webp" alt="队伍预设"><br><sub>队伍预设</sub></td>
<!-- SHOT S5: 보급품 구입 화면 추천 표 · 자동 구매 (영어 · 1600×900) -->
<td width="380" align="center"><img src="../../images/overlay_supplies.webp" alt="补给推荐与自动购买"><br><sub>补给推荐与自动购买</sub></td>
</tr>
<tr>
<td width="380" align="center"><img src="../../images/overlay_skin_spine.webp" alt="皮肤骨骼分离"><br><sub>皮肤骨骼分离</sub></td>
<td width="380" align="center"><img src="../../images/overlay_stacking.en.webp" alt="背包堆积量"><br><sub>背包堆积量</sub></td>
</tr>
</table>

详细用法请参阅[使用指南](guide.md)。

## 三步上手

1. 从[最新发行版](https://github.com/Eolaloe/DD-AncestorsMap/releases/latest)下载`AncestorsMap.zip`。
2. 将zip解压到任意文件夹。
3. 在游戏中载入存档后，运行`AncestorsMap.exe`。如果缺少所需的运行时，程序会提示安装。

首次使用请参阅[使用指南](guide.md)。

每个版本还附带 `DD1MM_LanguagePack_0.9.22-r1.zip`：这是将《极暗地牢》官方模组管理器（DD1 Mod Manager）翻译为韩语、简体中文和日语的非官方翻译。它与 Ancestor's Map 相互独立，解压后运行 `Setup.bat` 即可安装。

### 系统要求与兼容性

- 需要Windows 10/11、[.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)，并已安装《暗黑地牢》一代。

- 实时信息与操作辅助功能需要受支持的**64位**游戏版本。
  支持Steam版、无DRM版（`_windowsnosteam`）和GOG版。
  对于32位或无法识别的游戏版本，工具不会读取内存，只提供基于存档的功能，并在日志状态栏说明原因。

- 请保持游戏的垂直同步开启（《暗黑地牢》默认开启）。
  如果在显卡设置或Steam启动选项中强制关闭，游戏会占满GPU，叠加层可能严重卡顿。
  游戏在无垂直同步状态下运行时，工具会显示提示。

- 会读取启用的DLC、模组及其加载顺序。
  已测试的地牢模组包括Courtyard Plus、Farmstead Plus、The Sunward Isles、Vermintide和The Fiend Festival，并非所有模组都经过验证。

- 支持한국어、English、日本語和简体中文。
  首次启动跟随游戏语言，此后使用你在工具中选择的语言。

## 安全说明

| 内存访问 | 范围 |
|---|---|
| **读取** | 读取当前游戏状态，用于地图、战斗信息等功能。 |
| **写入** | 只修改各功能需要的值：速度设置・隐藏屠夫赛场・禁用庭院城镇事件・自动收集日记・远征等级限制・背包堆积量・美德 : 痛苦比例・跳过旁白。修改前记录原始值，关闭该功能或正常退出工具时恢复（跳过旁白修改的是游戏每次加载都会重设的值，无需恢复）。名册快速导航会修改名册的滚动位置，以及名册边框和箭头在屏幕上的位置。这些是不会写入存档的界面数值，游戏重新打开城镇界面时边框和箭头会回到原位。选择上一个皮肤仅在右键单击皮肤按钮时将该英雄的皮肤编号减一，使游戏的“下一个皮肤”切换到上一个皮肤。 |
| **挂钩（Hook）** | 向运行中的游戏载入模块，仅做以下操作。皮肤骨骼分离：只选择每位英雄使用的骨骼与特效，不会写入存档，关闭游戏后即消失。饰品排序：按所选属性顺序执行游戏自身的饰品栏排序，与游戏的排序按钮一样，只改变存放饰品的顺序。皮肤显示：更清晰地绘制英雄皮肤；开启“锁定画面色调”时，仅将地牢色调选为最高亮度档位。英雄选择范围：将英雄高亮与右键单击的响应范围对齐到左键单击的格子，关闭游戏后即消失。不会改变火炬亮度等游戏数值。 |

- 不直接修改游戏文件或存档。
  工具设置与远征记录另行保存。

- 操作辅助会向游戏发送实际的点击、按键和拖拽操作。
  陷阱前自动停步与战斗后自动恢复阵型默认开启，可以分别关闭。
  将鼠标移到背包上时，工具也可能发送打开物品栏的操作。
  这些操作的结果可能随游戏的正常保存写入存档。

- 自动购买或整理期间，请勿移动鼠标或按住`[Shift]`。
  工具会连接GitHub检查更新，无需账号或API密钥，也不会上传游戏记录。
  杀毒软件可能误报。你可以使用发布页面提供的SHA-256哈希值核对下载的文件。

有关安全与操作辅助功能的详细说明，请参阅[使用指南](guide.md)。

## 各版本系列新增内容

| 系列 | 主要新增功能 |
|---|---|
| 1.0 (1.0.2 ~ 1.0.8) | 地牢地图、战斗卡片、日志与统计，房间移动，补给推荐与自动购买。 |
| 1.1 (1.1.0 ~ 1.1.4) | 战斗界面、在探索卡片上选择操作、陷阱前停步、物品整理、反击与自动使用火炬。 |
| 1.2 (1.2.0) | 叠加显示模式：在游戏界面的对应位置显示信息。 |
| 1.3 (1.3.0 ~ 1.3.6) | 队伍与饰品预设、行动顺序概率预测、叠加显示设置、建筑窗口切换、奇物前自动切换英雄、速度设置（倍速模式）。 |
| 1.4 (1.4.0) | 支持新游戏版本28385（Steam与无DRM版本），反映模组更新新增的战斗规则。 |
| 1.5 (1.5.0 ~ 1.5.3) | 支持GOG版本，战斗数值更精确（大部分近似值改为精确值），濒死死亡几率，无帧率限制提示。 |
| 1.6 (1.6.0 ~ 1.6.2) | 皮肤骨骼分离（同一职业可同时使用骨骼不同的皮肤模组）、背包堆积量、禁用庭院城镇事件、自动收集日记、远征等级限制、美德 : 痛苦比例。 |
| 1.7 (1.7.0 ~ 1.7.4) | 饰品排序、职业专属饰品头像、跳过旁白。 |
| 1.8 (1.8.0 ~ 1.8.5) | 单手操作、名册快速导航、常驻火炬快捷键、选择上一个皮肤、锁定画面色调、高分辨率皮肤。 |
| 1.9 (1.9.0 ~ 1.9.3) | 原版风格界面、自动选择目标、奇物物品顺序、游戏启动按钮、英雄选择范围。 |

各版本的详细内容请参阅[完整更新日志](CHANGELOG.md)和[发布页面](https://github.com/Eolaloe/DD-AncestorsMap/releases)。

## 已知限制

- 工具也会显示游戏原本隐藏的信息，包括敌人阵容、饥饿格子、行动顺序和撤退结果。
  请按需要启用。
- 补给推荐参考了Wiki、攻略和地牢生成规则，模组地牢的推荐数量中也包含通过计算得出的估算值。
  请根据队伍与探索计划调整。
- 叠加显示模式已在16:9画面上测试。
  画面比例不同时，或游戏以窗口模式运行时，显示位置可能会偏移。

## 问题反馈

请在[Issues](https://github.com/Eolaloe/DD-AncestorsMap/issues)中说明工具版本（点击署名查看）、游戏版本（Steam版／无DRM版／GOG版）、启用的模组，以及在哪个界面进行了什么操作。
方便的话，请附上截图和工具显示的通知文字。

## 许可与致谢

[LICENSE](../../LICENSE) — 可供个人自由使用；请通过官方仓库链接分享（重新上传文件或发布修改版请先联系作者）；禁止售卖。
《暗黑地牢》（Darkest Dungeon）是 Red Hook Studios 的游戏。

韩语助词处理规则参考了[es-hangul](https://github.com/toss/es-hangul)（toss，MIT）和kohangul（MIT）。

[使用指南](guide.md) · [下载最新版本](https://github.com/Eolaloe/DD-AncestorsMap/releases/latest)
