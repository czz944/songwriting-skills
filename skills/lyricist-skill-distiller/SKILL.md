---
name: lyricist-skill-distiller
description: Research and distill a lyricist's or song lyric's creative inspiration, writing techniques, rhetorical devices, imagery systems, and clever wordplay (创作灵感、创作手法、创作巧思) into a reusable SKILL.md. Use only when the user explicitly asks to distill, create, or save a reusable lyricist skill (from a lyricist name such as 方文山, 林夕, 黄伟文, 李宗盛, 黄俊郎, or from a representative song such as 发如雪, 青花瓷, 富士山下). For ordinary lyric analysis or writing in an existing lyricist's style, use that lyricist's skill instead, not this distiller.
---

# lyricist-skill-distiller

A meta-skill that researches a lyricist or signature song's lyric craft, extracts verified inspiration, structural habits, imagery, and micro-craft details, and packages the result into a reusable lyricist skill.

## When to Use

- The user names a lyricist (e.g., 方文山, 林夕, 黄伟文, 李宗盛) and wants to distill their lyric-writing style into a skill
- The user names a specific song (e.g., 《发如雪》, 《青花瓷》, 《晴天》) and wants its lyric inspiration, techniques, and wordplay distilled into a reusable skill
- The user asks to build a "skill about writing lyrics like X" or save the breakdown so other agents can reuse it

## Workflow

### Step 1: Check Existing Skills, Then Identify Scope & Target Name

Before drafting, check the skills that already exist in the target collection (for example the `skills/` directory of the songwriting-skills repository). Decide up front whether this is a new skill, an update to an existing lyricist skill, or material to merge into one. If a song-anchored request belongs to a lyricist who already has a skill, prefer updating that skill over creating a near-duplicate, and say which route you chose.

Determine whether the input is:
- **Lyricist-wide**: Distill recurring signatures across 4 to 6 representative songs.
- **Song-anchored**: Deep-dive the named song first (exact inspiration, structure, key lines, rhyme, hidden callbacks), then extract transferable rules for that lyricist or sub-style.

Choose a clean kebab-case skill name (`<lyricist-pinyin-or-english>-lyrics` or `<song-slug>-lyrics`, e.g., `vincent-fang-lyrics` or `fa-ru-xue-lyrics`). Keep it 1 to 5 words, lowercase a-z, 0-9, and hyphens only.

### Step 2: Research Verified Sources

Run focused web searches before drafting. Gather concrete, attributed facts across four dimensions:
- **Creative inspiration & backstory (创作灵感与背景)**: Real-life stories, literary/historical allusions (典故/化用), visual/film references, or brief context from the composer/singer.
- **Structural & rhythmic craft (结构、韵脚与断句)**: Verse/chorus contrast, rhyme scheme (押韵与破韵), enjambment, syllable density, and how lyrics lock into the melody's stress and breaths.
- **Imagery & rhetoric system (意象与修辞手法)**: Recurring motifs (color, weather, objects, time), montage/jump-cut framing (蒙太奇画面感), juxtaposition (反差), personification, classical-modern phrasing (古今融汇/文白夹杂).
- **Clever details & wordplay (创作巧思与彩蛋)**: Double entendres (双关), homophones (谐音), acrostics or shape formatting, self-referential callbacks to earlier works, restrained omissions, or final-line twists.

Use short, targeted search queries such as:
- `<lyricist or song> 作词 创作灵感 采访 解析`
- `<song> 歌词 典故 修辞 手法 押韵 彩蛋`
- `<lyricist> 写词 特点 意象 蒙太奇 习惯`

### Step 3: Draft the Distilled SKILL.md

Structure the generated skill cleanly (under 500 lines, imperative voice, no em-dashes or en-dashes, blank line before every list):

1. **Frontmatter**: `name` and trigger-rich `description` mentioning both Chinese and English names, signature songs, and lyric-writing/analysis trigger phrases.
2. **When to Use**: Bullet list of analysis and lyric-generation scenarios.
3. **Inspiration & Worldview**: Brief summary of core emotional themes, literary/cultural sources, and recurring narrative point of view.
4. **Core Lyric Techniques**: Concrete, actionable rules grouped by Imagery/Montage, Rhetoric/Allusion, Structure/Rhyme, and Melody Fit. Cite exact short lines only when illustrating a verified technique.
5. **Signature Micro-Craft & Clever Details (小巧思)**: Bullet list of verified examples linking the exact lyric trick to the emotional effect it produces ("why it works").
6. **Analysis & Generation Workflow**: A repeatable 3 to 4 step checklist for analyzing a song in this style or writing fresh lyrics using the distilled rules.
7. **Gotchas**: Common clichés to avoid when imitating this lyricist (for example, piling up archaic words without a story spine or forcing rhymes that break natural speech).

### Step 4: Save or Deliver

- Save the generated skill directly via the skill-saving tool unless the user asked only for preview text.
- If a skill with the chosen name already exists (`already_exists`), do not overwrite automatically. Tell the user and ask whether to update the existing skill or pick a new name.
- If the user also wants to share the skill with other agents or upload it to GitHub, provide the complete `SKILL.md` in a clean Markdown code block (path convention: `skills/<skill-name>/SKILL.md`).
- Before finishing, validate the result: frontmatter `name` matches the directory name, the `description` triggers on the intended requests without colliding with existing lyricist skills, no section is empty, and lyric craft stays separated from composition and arrangement. When the skill lands in a repository, update the README index in the same change.

## Gotchas

- **Cantonese lyrics use written register, not spoken transcription**: Cantopop convention writes lyrics in standard written Chinese and sings them in Cantonese. Never write 嘅 (use 的), 咗 (了), 喺 (在), 佢 (他), 系 (是, 系咪 becomes 是否), 而家 (现在), 仲 (还), 乜 (什么), 啲/咁 (点/这样), 哋 (我们), 嚟 (来), or sentence-final particles 喇/晒. A page full of spoken characters reads like a chat log, not a lyric. A few identity characters may appear sparingly for flavor (唔, 冇, 谂, 嗰, 瞓, 攰), never densely. Check every Cantonese draft against this list before delivering.
- **Verify allusions and origin stories**: Fan analyses often over-interpret or invent historical allusions. Only state backstories or literary citations supported by interviews, liner notes, or reliable commentary; label debatable readings as common interpretations.
- **Avoid quoting full copyrighted lyrics**: Quote only brief illustrative phrases (a single line or a few words) needed to explain a technique, never full songs.
- **Distill transferable craft, not just trivia**: Every biography fact or song anecdote should connect to a concrete writing rule another agent can apply when analyzing or drafting new lyrics.
- **Respect lyricist vs. composer roles**: Separate pure lyric choices (wordplay, allusion, rhyme twist) from music/production tricks (string counterpoint, panning, reverb), noting synergy when both cooperate.

## 蒸馏深度标准 (2026-12-30 用户定)

蒸馏一个歌手或作词人, 必须对他足够了解, 不能只靠作品列表和二手乐评拼凑。成稿前必须查齐四类材料, 缺哪类在报告里明说:

1. **本人访谈/讲座/自述**: 创作流程、心得、技巧、信条 (如林夕书展讲座、方文山盛典访谈)。本人原话优先于乐评转述。
2. **代表作深挖**: 至少 4-6 首, 拆手法不只列歌名; 单曲蒸馏拆调性/速度/核心乐器/人声位置/亮点。
3. **合作者与 credit 分层**: 词/曲/编/制作分开, 不把搭档的手艺算到本人头上。
4. **人生与时代语境**: 出道、转折、低谷、时代位置, 只写已证实的, 传闻标注未证实。

查不到访谈的艺人, 技能里写明材料边界, 不编造心得。用户提供抖音/访谈链接时, 先解析核对字幕再入技能, 注明来源。
