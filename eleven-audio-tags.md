# ElevenLabs Eleven v4 Audio Tags —— Skill 1 的标签白名单与停顿规则

> 来源：ElevenLabs 官方博客三篇（`什么是 Audio Tags？情感 TTS 完整指南 (v3-audiotags)`；`Eleven v4 的 ElevenLabs Audio Tags 列表，含 50+ 个示例`，2026-09-30；`如何在 Eleven v4 中为 AI 旁白添加停顿`，2026-10-02 更新），并结合本频道真实 IVC 音色实测经验修订。
> 更新日期：2026-12-07。**S1 只允许使用本文件列出的标签，以及本文件规定的自然语言造词法。**

---

## 零、前置前提：IVC 克隆音色样本与默认参数（实测铁律）

- **克隆音色底子决定情绪上限**：使用 Instant Voice Clone（IVC）克隆音色时，**参考样本本身必须包含丰富的语调起伏与情绪张力**。若参考样本平直、像新闻播报，即便写满情绪标签或调低稳定性，模型仍会受限于原样本基调而发平。
- **推荐默认参数**：在拥有高表现力 IVC 样本的前提下，`Eleven v4` 直接使用**官方默认参数（稳定性 `0.5`、相似度 `0.75`、语言 `自动`）**即可同时兼顾声线稳定度与高情绪爆发力，无需刻意拉低稳定性。
- **专有名词防拼读**：遇到非英文全大写专有名词（如 `INGKA`），在 TTS 直出稿中统一改为首字母大写（`Ingka`），避免模型逐字母拼读（`I-N-G-K-A`）；直出稿须提前清除 `[Visual: ...]` 与 Markdown 星号（`**`/`*`）。

---

## 一、机制要点（写 Skill 前必须内化）

**标签是方括号内的自然语言提示**，模型把它当表演指示读取，改变其后文字的演绎方式。

四条机制规则：

1. **标签放在它影响的文字之前**。`[shouts] I can't believe you said that` 会让整句都用喊的。
2. **情绪会持续**，直到下一个标签出现。所以只在需要**改变**演绎时才加新标签，不必每句都标。
3. **组合用逗号**，同一组方括号内：`[whispering, playful]`、`[tense, cautious]`。
4. **标签与标点、大写、换行配合**。标签管情绪与演绎，标点与文本结构管节奏与重音：省略号 `...` 制造自然犹豫与停顿、破折号 `—` 制造打断、感叹号 `!` 强化情绪出口、**全大写单词（ALL CAPS）强调关键重音**（官方示例：`"I want it right NOW."` / `PURE MAGIC`），且短句制造利落感。

**一个分句一个标签。** 同一段文字里堆对比鲜明的标签，会让表演变得模糊。要换情绪就在换的位置插新标签。

**v4 不支持 SSML。** `<break time="2.0s" />` 这类语法在 v4 无效，必须改用停顿标签（见第三节）。

**Eleven v4 的 "v4 Enhance" 按钮可以自动加标签**——但那不是本流水线的做法，我们要的是可控、可审、有成片感的标注，所以 S1 手工标注并输出可审阅的稿子。

---

## 二、标签白名单

### 2.1 情绪（Emotions）

| 分组 | 标签 |
|---|---|
| 高能量 | `[excited]` `[playful]` `[amazed]` `[powerful]` `[proud]` `[optimistic]` `[startled]` |
| 激烈 | `[mad]` `[aggressive]` `[bitter]` `[critical]` `[repelled]` |
| 紧张 | `[anxious]` `[stressed]` `[scared]` `[threatened]` `[vulnerable]` `[confused]` `[busy]` |
| 低能量 | `[tired]` `[bored]` `[distant]` `[despair]` `[let down]` |
| 平静而沉思 | `[peaceful]` `[content]` `[curious]` `[thoughtful]` `[trusting]` |

官方示例中出现、但不在转盘分组里的可用情绪（自然语言造词，同样有效）：
`[sarcastic]` `[sarcastically]` `[mischievous]` `[mischievously]` `[smug]` `[intrigued]` `[puzzled]` `[disgusted]` `[frazzled]` `[hopeful]` `[nervous]` `[triumphant]` `[jittery]` `[disbelief]` `[hushed]` `[reverent]` `[barely containing excitement]` `[dismissive]` `[cheeky]` `[awe]`

**本频道的主力情绪**（讽刺财经/科普频道调性所需）：`[sarcastic]` `[mischievous]` `[smug]` `[dismissive]` `[cheeky]` `[puzzled]` `[disbelief]` `[triumphant]` `[bitter]` `[let down]`
> ⚠️ **慎用中性重置标签**：`[thoughtful]`、`[curious]`、`[intrigued]` 在稳健旁白音色上接近“无标签平读”。严禁在每段开头用 `[thoughtful]` 垫底，否则会反复把情绪拉回平淡播音腔；正常叙述句直接**裸文本平铺**即可。

### 2.2 演绎和音量（Delivery direction）

控制响度与强度，不受情绪影响。可与情绪标签叠加。

`[whispers]` `[shouts]` `[softly]` `[quietly]` `[hushed]` `[barely audible]` `[booming]` `[low, threatening]`

### 2.3 节奏（Pacing）

改变语速与时机。

`[slowly]` `[rushed]` `[pause]` `[long pause]` `[drawn out]` `[snappy]` `[speedy]` `[slightly pause]`

### 2.4 拟人反应（Human reactions）

给句子加入笑声、喘气、哭泣、咳嗽、叹气。

`[laughs]` `[laughing]` `[chuckles]` `[big laugh]` `[sighs]` `[sighing]` `[gasps]` `[clears throat]` `[crying]` `[starts crying]` `[gulp]`

### 2.5 口音和角色（Accent & character）

`[British accent]` `[French accent]` `[Australian accent]` `[Irish accent]` `[pirate voice]`

> ⚠️ 本频道是单人旁白叙述体，**默认不使用**这一类，除非某一章需要扮演角色念虚构对话。使用时必须与该章的人设一致。

### 2.6 音效（Sound effects）

**默认不使用。** 音效走后期音效轨，不由 TTS 生成。理由：TTS 内嵌音效不可单独调整、无法与画面卡点对齐，而本流水线的 beat 表已经规定了每个音效的精确落点。

保留此清单仅供特殊情况下参考：`[thunder rumbling]` `[footsteps]` `[door creaking]` `[clapping]` `[owl hooting]` `[twig snapping]` `[many footsteps]` `[zipper opening]` `[dog barking]` `[phone buzzing]` `[light rain]`

### 2.7 禁用清单

- ❌ `[applause]` —— 旁白频道出现掌声是廉价的煽动，且 Crayon 从不做观众号召式的调动
- ❌ 任何音效标签（见 2.6）
- ❌ 任何口音标签（见 2.5）
- ❌ 组合超过 3 个标签 —— 官方建议叠加以求精细，但旁白需要稳定，超过 3 个会漂

---

## 三、停顿：v4 的三种控制方式

**核心事实：Eleven v4 不支持 SSML `<break>` 标签。** 停顿时长由模型按语境自行决定，不是机械的固定静默。

| 方式 | 写法 | 效果 | 用在哪 |
|---|---|---|---|
| 短停顿 | `[pause]` | 约一次呼吸的节拍 | 铺垫句之后、两个想法之间、需要强调的短语之后、仅用句号感觉太急的地方 |
| 长停顿 | `[long pause]` | 刻意的静默时刻 | 营造戏剧张力、场景之间、揭晓之前、强调沉默 |
| 标点 | `...` / `—` / `--` / 短句 | 自然改变句子节奏 | 犹豫（省略号放慢）、打断（破折号）、利落（短句） |

官方示例说明时长差异：同一句话用 `[pause]` 是 4 秒，不用是 6 秒——**停顿是加时长，不是替换时长**。这一点影响 S2 的时间码估算：加标签后音频会变长，所以原始文案里的估算时间戳必定漂移，必须等真实 srt 回流后重对齐。

### 停顿使用纪律（写进 S1 的硬约束）

1. **全篇采用一致的停顿策略。** 官方明确警告：前 1,500 字符只用标点、最后 1,000 字符突然开始加 `[long pause]`，输出会听起来不自然。S1 要么全篇用标签，要么全篇只用标点，**不许中途换策略**。本流水线默认：**全篇使用标签**，因为需要可控。
2. **停顿放在真人自然会停的地方。** 不要为了凑时长而插停顿。
3. **不要把停顿当句号用。** 句号已经是停顿了。`[pause]` 只加在需要**额外**一个节拍的地方。
4. **`[pause]` 必须写在段落行内，严禁放段尾换行前或紧挨情绪标签。** 实测表明：把 `[pause]` 放在段尾换行前（如 `...giant. [pause]\n\n`）或与下一个情绪标签紧贴（如 `[pause] [sarcastic]`），在 `Eleven v4` 中极易导致停顿被吞掉或情绪标签失效。正确写法是将 `[pause]` 放在同一段落的句中行内、紧接纯文本（如 `...giant. [pause] You are not.`）。
5. **用“主动换行”制造宽气口，不叠 `[pause]`。** 当需要在情绪大转折前留出比 `[pause]` 更宽、起手更稳的舞台气口时，可直接将带情绪标签的新句另起一段（前段末尾不加 `[pause]`）。
6. `[long pause]` 每 1000 词不超过 3 次，否则张力被稀释。

---

## 四、本频道的标签风格约定

Crayon Capital 的旁白特征是**戏谑、松弛、带讽刺**。据此定 S1 的默认倾向：

- **讽刺不靠标签堆砌**，靠文案本身的反讽 + 偶尔一个 `[sarcastic]` 或 `[smug]` 点破。标签用得越少越准，效果越好。
- **松弛感来自节奏标签**，不是情绪标签。多用 `[slowly]` 在关键数字前后制造从容，用 `[rushed]` 在荒诞堆叠处制造失控感。
- **不要在每句话都加标签，靠“裸文本 → 强情绪”制造落差。** 大部分客观叙述句保持裸露（严禁用 `[thoughtful]` 填满段首），只在转折点、反讽点、数据冲击点突袭强标签或拟人反应（如 `[chuckles]`、`[laughs]`、`[sarcastic]`、`[disbelief]`）。这个留白与节制本身就是"松弛"与反差的来源。
- **紧凑段落优先**：将 2–4 句同一节拍的台词放在同一自然段内，让模型在同一上下文窗口里完成“铺垫 → `[pause]` → 抖包袱”的完整韵律，避免每句硬拆成孤立单行。
- **关键重音善用全大写与标点**：除情绪标签外，可在单个高能关键词上适度使用全大写（如 `ZERO`、`NOW`）或省略号 `...` 强化听觉重音（全篇克制使用，不可整句大写）。
- **数据冲击点用行内停顿强化**：`Nvidia loses $589 billion in a single day. [pause] The largest one-day wipeout in market history.`
- **反讽点用 `[sarcastic]`、`[dismissive]` 或 `[mischievous]`**，且只在该句确实反讽时使用。
- **荒诞堆叠处可用 `[rushed]`**，模拟说话人自己都被这套逻辑逗到的失控。

**目标比例参考**：**全篇及每一个独立章节/开场 Hook** 均控制在 **每 100 词 3–6 个标签**。低于 3 个说明标注不足；局部或全篇高于 6–8 个说明在过度指挥，反而失去自然感。

---

## 五、标签使用正反例

**正面**（稀疏、精准、服务讽刺）：

```
[pause] $5.6 million to train. [sarcastic] OpenAI spent over $100 million on GPT-4.
[pause] You did this with lunch money?
```

**正面**（节奏变化制造荒诞）：

```
[rushed] Wait, wait, wait — hold the countdown, someone left their coffee on the console.
[snappy] Can you get that out of here?
[long pause] [drawn out] Okaaay, thank you. It's been moved.
```

**反面**（每句都标，表演变模糊）：

```
[excited] January 27th, 2025. [dramatic] Nvidia loses $589 billion. [shocked] In a single day.
[awe] The largest one-day wipeout in market history.
```

问题：四个标签互相争夺，模型不知道整体基调是兴奋还是震惊，结果是不自然的均匀用力。

**反面**（标签与文案矛盾）：

```
[sarcastic] 1985, Zhanjiang, Guangdong Province.
```

问题：这句是客观陈述，没有讽刺对象。标签会强行扭曲语气，听起来像在嘲笑这个地点本身——这不是我们想传达的东西。

---

## 六、S1 自检清单

- [ ] 标签全部来自本白名单，或符合本文件的自然语言造词法
- [ ] 无 SSML 语法残留（`<break>` 等）
- [ ] 每个分句至多一个标签组；同组内不超过 3 个标签
- [ ] 全篇停顿策略一致（本流水线默认全篇用标签）
- [ ] `[long pause]` 每千词 ≤3 次
- [ ] 全篇及各章节（尤其 Hook）标签密度均在 3–6 个/100 词，无局部超标
- [ ] 所有 `[pause]` 均位于段落行内句中，无段尾换行前 `[pause]`，无 `[pause] [情绪]` 紧贴连写
- [ ] 客观叙述句默认裸文本，未滥用 `[thoughtful]` / `[curious]` / `[intrigued]` 稀释对比度
- [ ] 无音效标签、无口音标签、无 `[applause]`
- [ ] 交付 TTS 直出稿已清除 `[Visual: ...]` 与 Markdown 星号（`**`/`*`），且无易误拼的全大写外语专名（如 `INGKA` → `Ingka`）
- [ ] **核心口播词句一字未篡改**（仅允许为防误读做纯拼写/格式净化，不增删事实或改语义）
- [ ] 反讽标签只标在真正反讽的句子上
