# 丰川祥子表情包 · Sakiko Meme Pack（语义增强版）

面向 [AstrBot 表情包管理器（meme_manager）](https://github.com/anka-afk/astrbot_plugin_meme_manager) 的纯动态表情包，共 **314 张 GIF**，按聊天语义（情绪/用途）分为 **20 类**，并附带 **314 条逐图中文语义描述**（不含本机向量）。

## 内容

- 版本：v1.6.0（按用户最新人工标注整理；已移除空分类与 `other` 类别）
- 数量：**314 张，全部为 GIF 动态表情**
- 分类：20 个实际使用的语义类别
- 已移除：`food`、`work` 两个空分类；`other` 类别及其 11 张主题图（海报/Logo/名单/插画等）不再包含在表情包内，移至 `_backup_original/excluded_other/` 留档
- 逐图语义元数据：`semantic_metadata.json`，模式版本 `"2.0"`，共 314 条 `caption_status: done`
- 另未收录：圣诞祥子、新春祥子、新年方舟祥子等节日特殊版本；生日贺图
- 本仓库不分发本机向量索引；语义检索前请在插件中用当前向量模型重建索引

| 分类键 | 数量 | 适用场景 |
| --- | ---: | --- |
| `happy` | 46 | 用于开心、大笑、庆祝、兴奋、积极明朗的回应，或明显愉快的正向情绪。 |
| `cheer` | 18 | 用于应援、加油、鼓掌、点赞、竖大拇指、举“100”满分牌、认同或夸奖对方。 |
| `affection` | 25 | 用于喜欢、比心、爱心眼、飞吻、摸头贴贴、感谢、撒娇示爱等亲密友好的表达。 |
| `shy` | 7 | 用于害羞、脸红、扭捏、被夸奖、不好意思或含蓄地期待。 |
| `teasing` | 24 | 用于调侃、坏笑、吐舌、装傻、小丑、拿着刀开玩笑、调皮捉弄等轻松吐槽；不用于恶意攻击。 |
| `cool` | 18 | 用于得意、装酷、戴墨镜、自信炫耀或中二气场全开。 |
| `angry` | 18 | 用于生气、抗议、怒气符号、鼓腮、喊叫或夸张的玩笑式威胁；避免用于真实冲突。 |
| `refusal` | 11 | 用于拒绝、禁止、制止、不行、不想听、嫌弃或伸手说“停”。 |
| `sad` | 24 | 用于难过、哭泣、委屈、被打击、阴暗低落、求收养、坐牢等受挫情绪。 |
| `panic` | 22 | 用于慌张、冒冷汗、紧张、害怕、尴尬到发慌等场景。 |
| `surprised` | 22 | 用于震惊、瞪大眼睛、意外、突然发现、张口结舌或惊喜。 |
| `confused` | 19 | 用于疑问、没听懂、思考中、满头问号、好奇或求知。 |
| `dazed` | 23 | 用于发呆、宕机、无语、无奈、死鱼眼、脑子转不动或彻底放空。 |
| `sleep` | 2 | 用于困、累、睡觉、打盹、躺平休息或准备下线。 |
| `chill` | 5 | 用于摸鱼、喝茶喝咖啡、悠闲放松、休息等与工作相对的惬意时刻。 |
| `fun` | 10 | 用于唱歌、跳舞、音乐、打游戏、拍照、开车、看戏、施魔法等娱乐活动。 |
| `money` | 7 | 用于钱、红包、付款、余额、发财、撒钱或与金钱奖励相关的玩笑。 |
| `greeting` | 1 | 用于打招呼、挥手、问好、HELLO、冒泡出现、上线报到。 |
| `peek` | 5 | 用于偷看、探头、从墙后门后或帘子后悄悄冒出来。 |
| `reply` | 7 | 用于普通对话回应、说话、提醒、举牌回复、点头或没有强烈情绪的中性互动。 |

## 目录结构

```text
manifest.json           # 表情包清单（schema_version=1，含 extensions.semantic）
memes_data.json         # 分类键 → 分类描述（仅 20 类）
semantic_metadata.json  # 逐图语义描述（schema_version="2.0"，314 条）
memes/<分类键>/*.gif    # 314 张动态表情，20 个分类目录全部非空
previews/cover.jpg      # 封面预览
previews/overview.jpg   # 20 类分类总览预览
README.md
LICENSE-ASSETS.md       # 素材来源与版权声明
```

## 语义扩展与安装

- `manifest.json` 声明 `extensions.semantic = {"version": 1, "file": "semantic_metadata.json"}`。
- 每条记录含 `entry_id`（`SHA-256(content_sha256 + NUL + category + NUL + relative_path)`）、`content_sha256`、`relative_path`、`category`、`caption`、`caption_status:"done"`、`tags`、`provenance`。
- 在 AstrBot WebUI → 表情包管理器 → 资源广场 →「从 GitHub 安装」填写仓库与分支即可；安装后到「设置中心 → 使用规则」选择本包。语义检索需在插件中配置模型并重建索引。

## 分类说明

分类完全以用户在 `classifier.html` 中最新导出的人工标注为准。最终保留 20 个实际使用的类别共 314 张动图；`food`、`work` 因空分类被移除；`other` 类别按用户要求整体移出表情包，相关 11 张图不在 `memes/`、清单、语义元数据、总览或分类器中。`_backup_original/semantic_labels_by_id.json`、`final_labels_by_id.json`、`excluded_other_items.json` 与 `user_tweaks_round3.json` 记录了分类依据与用户原始导出。

## 许可与来源

本仓库仅为群内同人表情的非商业整理归档，不主张原始素材版权。素材版权归原画师及各约稿人所有，详见 LICENSE-ASSETS.md。如有侵权或不愿被转载，请联系删除。请勿用于商业用途。
