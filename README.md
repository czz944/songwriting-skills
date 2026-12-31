# songwriting-skills

歌曲创作与编曲分析 Skills 集合。把歌手、作词人的可迁移手艺蒸馏成 agent 能直接加载的 `SKILL.md`：音色与唱法、作曲与和声、编曲配器、写歌小巧思，以及可直接套用的 AI 音乐 `Style:` / `Vocal:` prompt 模板。

学的是手艺，不是冒充本人。所有技能都遵守三条：词、曲、唱、编曲的 credit 分开算；未证实的彩蛋和乐理说法标注为传闻或不用；不整段引用受版权保护的歌词，AI 音乐 prompt 用具体的音色描述而不是直接写艺人名。

## 技能一览

### 创作 / 演唱

| 技能 | 对象 | 侧重 |
| --- | --- | --- |
| `jay-chou-songwriting` | 周杰伦 | 和声习惯、弱起副歌、中国风、编曲彩蛋、AI 音乐 prompt |
| `jj-lin-songwriting` | 林俊杰 | 轻机能混声、钢琴弦乐抒情、人头录音 |
| `jonathan-lee-songwriting` | 李宗盛（创作） | 念唱、吉他主导、副歌后段释放 |
| `eason-chan-style` | 陈奕迅 | 低喉位胸声混声、隐藏技巧的情绪表达、钢琴弦乐 |
| `richie-jen-style` | 任贤齐 | 温暖真诚的音色、大合唱副歌、江湖气编曲 |
| `miyuki-nakajima-style` | 中岛美雪 | 胸声中音、跨语言改编、濑尾一三式管弦编曲 |
| `the-weeknd-style` | The Weeknd（盆栽哥） | 有重量的假声、暗黑小调 R&B、80 年代合成器流行、电影感混响 |
| `justin-bieber-style` | Justin Bieber（贾斯汀·比伯） | 轻抒情男高音、气声 R&B 咬字、胸声假声无缝翻转、四和弦循环 |
| `bruno-mars-style` | Bruno Mars（火星哥） | 明亮高音男高音、律动优先的 funk、现场乐队 pocket、复古灵魂乐 |
| `james-blunt-style` | James Blunt（詹姆斯·布朗特） | 高男高音脆弱破音、气声叙事主歌、钢琴民谣流行、无解式结尾 |
| `chris-brown-style` | Chris Brown（克里斯·布朗） | 轻抒情男高音、假声当主声区、五声音阶转音、舞蹈型 R&B |
| `ed-sheeran-style` | Ed Sheeran（黄老板） | 温暖轻男高音、说唱密度主歌、民谣圣歌副歌、loop pedal 一人乐队 |
| `charlie-puth-style` | Charlie Puth（断眉） | 轻男高音无缝假声翻转、绝对音感人声堆叠、爵士和声进流行、anti-drop 副歌 |
| `ne-yo-style` | Ne-Yo | 轻男高音旋律优先、绅士叙述者、Stargate 竖琴拍手制作、单一隐喻贯穿（锚定 Because of You） |
| `lil-nas-x-style` | Lil Nas X | country trap 类型碰撞、meme 先行、短歌钩子（锚定 Old Town Road） |
| `giveon-style` | Giveon | 深男中音 R&B、故事先行、日期锚点（锚定 Heartbreak Anniversary） |

### 作词

| 技能 | 对象 | 侧重 |
| --- | --- | --- |
| `vincent-fang-lyrics` | 方文山 | 意象系统、转品、古今融汇、韵脚 |
| `lin-xi-lyrics` | 林夕 | 执念与无常、日常物件、情绪克制 |
| `wyman-wong-lyrics` | 黄伟文 | 城市表面、物件隐喻、系列写作、残酷劝慰与末句破功 |
| `huang-junlang-lyrics` | 黄俊郎 | 哥特叙事、悬疑反转、艺术史引用 |
| `jonathan-lee-lyrics` | 李宗盛（作词） | 小人物视角、中年直白、生活化比喻 |

### 蒸馏工具

| 技能 | 用途 |
| --- | --- |
| `singer-skill-distiller` | 把一位歌手或一首代表作蒸馏成新的歌手技能 |
| `lyricist-skill-distiller` | 把一位作词人或一首歌的歌词手艺蒸馏成新的作词技能 |
| `lyric-review` | 歌词审查：口水味、AI 味、粤语口语字、可唱性，交付新词前必审 |

两个蒸馏器只在明确要求蒸馏、新建或保存技能时触发；普通分析和写歌直接用已有的艺人技能。

## 怎么组合

一首歌拆成三层，各选一个技能叠加，不要让 agent 随机挑：

- **作词层**：方文山 / 林夕 / 黄伟文 / 黄俊郎 / 李宗盛（作词）
- **作曲演唱层**：周杰伦 / 林俊杰 / 李宗盛（创作）/ 陈奕迅 / 任贤齐 / 中岛美雪 / The Weeknd / Justin Bieber / Bruno Mars / James Blunt / Chris Brown / Ed Sheeran / Charlie Puth / Ne-Yo / Lil Nas X / Giveon
- **编曲层**：跟随作曲演唱层技能里的编曲小节

例如：方文山式意象写词 + 周杰伦式和声与编曲；林夕式克制写词 + 陈奕迅式演唱处理。分析已有歌曲时同理，先分清哪一层是谁的，再下结论。

## 安装

每个技能是一个目录，里面只有一份 `SKILL.md`。把需要的目录拷到你的 agent 技能目录即可，例如：

```bash
git clone https://github.com/czz944/songwriting-skills.git
cp -r songwriting-skills/skills/jay-chou-songwriting ~/.claude/skills/
cp -r songwriting-skills/skills/vincent-fang-lyrics ~/.codex/skills/
```

具体路径以你用的 agent 为准。装好后正常说话就行，技能靠 `description` 里的触发词自动匹配，也可以点名让 agent 用某个技能。

## 继续蒸馏

想新增歌手、作词人或单曲时，用两个蒸馏器：先查已有技能，决定新建、更新还是合并；再按五维（音色唱法、作曲和声、编曲配器、小巧思、AI prompt 描述）或作词四维（灵感背景、结构韵脚、意象修辞、创作巧思）做有出处的调研；最后按统一结构成稿，并同步更新本 README 的一览表。
