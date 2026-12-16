# Party Line（Bellweather / Belleweather）剧本公开版整理

> 整理日期：2026-12-16。来源逐条标注。**重要结论先行：这个项目闭源、在研，谋杀谜案只是作者实验中的玩法，完整剧本（角色系统提示词、谋杀案真相、号码对照表）从未公开，网上不存在「完整版剧本」可下载。** 本文档是所有公开信息的完整汇编，未公开处明确标注，不编造补全。

## 1. 项目是什么

- 项目名：**Party Line**（XDA 报道标题语境）[1]
- 作者：Reddit 用户 **ZachUrban**，原帖发在 r/raspberry_pi，标题大意「I'm building a rotary phone that lets you call a…」[2][3]
- 硬件：Raspberry Pi Zero 2 W 装进一台老式旋钮（转盘）电话 [1]
- 虚构小镇：**Bellweather**（International Cyber Digest 拼写）[3]；XDA 拼作 **Belleweather** [1]。两种拼写并存，以作者原帖为准（原帖未能直接打开核对，见 §7）。
- 设定年份感：1955 年的电话交换局，像误接进另一个世界 [1]
- 玩法：拿起听筒，拨号码接通一位 AI 居民通话；角色有各自性格与声音，能记住以前的对话、发展关系、讲彼此的故事 [1][3]

## 2. 公开的角色名单（7 位居民）

XDA 列出目前可拨打的七人（只有职业，无姓名）[1]；International Cyber Digest 补了其中三人的姓名/细节 [3]：

| # | 职业（XDA） | 姓名（公开部分） | 备注 |
|---|---|---|---|
| 1 | 总机接线员 switchboard operator | **Dorothy** [3] | 截图底部半行英文即此 |
| 2 | 古怪绅士 eccentric gentleman | 未公开 | |
| 3 | 餐馆女服务员 diner waitress | 未公开 | |
| 4 | 退役教官 retired drill instructor | 未公开 | |
| 5 | 酒保 bartender | 未公开 | |
| 6 | 电台主持人 radio host | 姓名未公开；是 **UFO 电台主持人** [3] | |
| 7 | 管家 butler | **Reginald** [3] | |

- 每位角色对应哪个拨号号码：**未公开**（公开报道只说「拨一个号码接通一位居民」）[1]
- 角色完整人设、系统提示词、对话脚本原文：**未公开**（源码未发布）[1]

## 3. 谋杀谜案（剧本核心）公开到什么程度

- 作者原话（XDA 转引）：「I'm also experimenting with crossed lines, party lines, incoming calls and an interactive murder mystery that you solve entirely by making telephone calls.」——即串线、合用线（party line）、来电、以及**完全靠打电话破案的互动谋杀谜案，都还在实验中** [1]。
- 因此：被害者是谁、凶手是谁、动机、线索链、结局——**全部未公开**，且按作者说法尚未做完，不存在已完成的「剧本完整版」。
- X 帖文案「小镇正发生着一起谋杀谜案」是转发账号的概括，比作者原话更肯定；以作者「experimenting」为准 [1][3]。

## 4. 世界观与机制（公开部分）

- 1955 年电话交换局氛围，误入异世界感 [1]
- 角色记忆：记住过往对话；关系发展；互相讲对方的故事（跨角色信息传递）[1][3]
- 实验中机制：串线 crossed lines、合用线 party lines、主动来电 incoming calls、电话破案谋杀谜案 [1]
- 电话本体照片：黑色转盘电话，拨盘中心标签区号 817、号码 345-6563（照片可见，属道具原标签，非游戏内号码表）[4]

## 5. 开源/闭源核实

- **闭源**：XDA 明说「its source code isn't public」「ZachUrban hasn't posted the source code」；作者仍在积极开发 [1]。
- GitHub 上同名用户 zachurban 的公开仓库只有 HousingMind（住房政策 RAG，与本项目无关），无 Party Line 仓库 [5]。注：Reddit ZachUrban 与 GitHub zachurban 是否同一人未经作者确认，仅同名。
- 无官网、无可下载版本、无众筹/商店页（截至 2026-12-16 全网搜索）。

## 6. 传播链

1. Reddit r/raspberry_pi 原帖（ZachUrban）[2]
2. XDA 报道 2026-12-15《Someone used a Raspberry Pi to make a rotary phone that connects to a town that doesn't exist》[1]
3. International Cyber Digest X 帖 2026-12-16 15:15（Martin 截图）+ Bluesky 同步帖与跟帖补 Dorothy/Reginald/UFO 主持人 [3]

## 7. 未能核实/缺口

- Reddit 原帖正文与评论：本环境无法直接打开 reddit.com，未能逐字核对作者原帖全文与评论区补充（如技术栈、AI 模型、语音方案）；以上作者原话均经 XDA 转引。
- 小镇拼写 Bellweather vs Belleweather：两家媒体不一致，未能以原帖定版。
- 其余四位居民姓名、号码对照、谋杀案任何细节：未公开，非遗漏。

## 来源

[1] XDA: https://www.xda-developers.com/someone-used-a-raspberry-pi-to-make-a-rotary-phone-that-connects-to-a-town-that-doesnt-exist/
[2] Reddit 原帖: https://www.reddit.com/r/raspberry_pi/comments/1yl4pea/im_building_a_rotary_phone_that_lets_you_call_a/
[3] International Cyber Digest Bluesky: https://bsky.app/profile/intcyberdigest.bsky.social/post/3n4rgzsq5sc2q
[4] Martin 截图（X 帖，2026-12-16 15:15，@IntCyberDigest）
[5] GitHub zachurban/HousingMind: https://github.com/zachurban/HousingMind
