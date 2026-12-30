---
name: singer-skill-distiller
description: Research and distill a singer's or singer-songwriter's vocal timbre, singing habits, songwriting/harmony style, arrangement signatures, and musical easter eggs (音色唱法、作曲和声、编曲配器、写歌小巧思) into a reusable SKILL.md, including AI music prompt templates. Use only when the user explicitly asks to distill, create, or save a reusable singer skill (from a singer name such as 周杰伦, 林俊杰, 陈奕迅, 陶喆, 王菲, 邓紫棋, or from a representative song). For ordinary song analysis, songwriting, or AI music prompts in an existing artist's style, use that artist's skill instead, not this distiller.
---
# singer-skill-distiller

A meta-skill that researches a singer or singer-songwriter's vocal identity, composition habits, arrangement signatures, and hidden musical details, and packages them into a reusable skill (including AI music prompt building blocks).

## When to Use

- The user names a singer or singer-songwriter (e.g., 周杰伦, 林俊杰, 陈奕迅, 陶喆, 王菲) and wants to distill their musical and vocal style into a skill
- The user names a representative song and wants its vocal delivery, harmony, instrumentation, and easter eggs distilled into a reusable skill
- The user asks to build a "skill for writing/producing/generating songs in the style of X" (including for AI music tools like Flow Music)

## Workflow

### Step 1: Check Existing Skills, Then Identify Scope & Target Name

Before drafting, check the skills that already exist in the target collection (for example the `skills/` directory of the songwriting-skills repository). Decide up front whether this is a new skill, an update to an existing artist skill, or material to merge into one. If a song-anchored request belongs to an artist or lyricist who already has a skill, prefer updating that skill over creating a near-duplicate, and say which route you chose.

Determine whether the input is:
- **Artist-wide**: Distill recurring vocal, composition, and arrangement signatures across 4 to 6 representative tracks.
- **Song-anchored**: Deep-dive the named song first (key, tempo, core instruments, vocal placement, standout details), then extract transferable rules.

Choose a clean kebab-case skill name (`<artist-pinyin-or-english>-style` or `<artist>-songwriting`, e.g., `david-tao-style` or `jj-lin-songwriting`). Keep it 1 to 5 words, lowercase a-z, 0-9, and hyphens only.

### Step 2: Research Verified Sources

Run focused web searches before drafting. Gather concrete, verified facts across five dimensions:
- **Vocal timbre & delivery (音色与唱法特征)**: Vocal range/register, resonance (chest, nasal, airy head voice), articulation (crisp vs. relaxed/slurred consonants), vibrato/runs (R&B 转音/哭腔/气泡音), falsetto transitions, and verse-to-chorus dynamic contrast.
- **Harmony & melody habits (作曲与和声习惯)**: Preferred scales/modes (pentatonic, major/minor, blues, Dorian), signature chord progressions, borrowed chords, secondary dominants, anticipation notes, weak-beat entries, and phrasing density.
- **Arrangement & instrumentation (编曲配器与空间感)**: Recurring lead instruments, traditional/classical crossovers, drum groove feel (boom-bap, R&B pocket, organic live band, electronic), stereo/reverb narrative (dry close-mic verse vs. wide chorus), and credited frequent arrangers.
- **Signature micro-craft & easter eggs (小巧思与彩蛋)**: Verifiable lyric-music interplay such as instrumental call-and-response, word-painting silences, panning gags, reversed audio, field recordings, or cross-album callbacks.
- **AI music prompt descriptors**: Convert technical vocal and arrangement findings into concise, concrete English timbre and production phrases suitable for AI music generators (describing acoustic traits rather than simply pasting the singer's name).

Use short, targeted search queries such as:
- `<artist> 唱腔 音色 咬字 技巧 分析`
- `<artist> 作曲 和声 编曲 习惯 乐理 总结`
- `<song> 编曲 乐器 彩蛋 细节 解析`

### Step 3: Draft the Distilled SKILL.md

Structure the generated skill cleanly (under 500 lines, imperative voice, no em-dashes or en-dashes, blank line before every list):

1. **Frontmatter**: `name` and trigger-rich `description` listing Chinese/English artist names, signature tracks, and analysis/creation/prompt trigger phrases.
2. **When to Use**: Bullet list of song analysis, composition blueprint, vocal direction, and AI music prompt scenarios.
3. **Vocal Identity & Delivery**: Actionable breakdown of timbre, articulation, falsetto/head-voice habits, and emotional phrasing (plus a ready-to-paste English `Vocal:` descriptor block).
4. **Core Songwriting & Harmony**: Verified chord progression habits, scale choices, rhythmic feel, and melody contour rules.
5. **Arrangement, Instruments & Space**: Core instrument palette, drum groove, reverb/space progression, and notable frequent arrangers if applicable.
6. **Signature Micro-Craft & Easter Eggs (小巧思)**: Bullet list of verified examples linking each detail to the emotional or narrative effect it creates ("why it works").
7. **Analysis & Prompt Blueprint Workflow**: A repeatable 3 to 4 step workflow for either tearing down an existing song or assembling a complete AI music prompt (`Title` / `Style` / `Vocal` / `Lyrics`).
8. **Gotchas**: Common pitfalls (for example, over-stacking every trick into one song, misattributing arranger/lyricist work to the singer, or inventing unverified easter eggs).

### Step 4: Save or Deliver

- Save the generated skill directly via the skill-saving tool unless the user only asked for preview text.
- If a skill with the chosen name already exists (`already_exists`), do not overwrite automatically. Tell the user and ask whether to update the existing skill or pick a new name.
- If the user also wants to share the skill with other agents or upload it to GitHub, provide the complete `SKILL.md` in a clean Markdown code block (path convention: `skills/<skill-name>/SKILL.md`).
- Before finishing, validate the result: frontmatter `name` matches the directory name, the `description` triggers on the intended requests without colliding with existing artist skills, no section is empty, and credits stay separated. When the skill lands in a repository, update the README index in the same change.

## Gotchas

- **Separate artist, arranger, and lyricist credits**: Clarify when signature textures come from frequent arrangers (for example, Michael Lin, Baby Chung, Terdsak) or lyricists rather than the singer alone.
- **Verify music theory and easter eggs**: Fan lore contains many unverified claims about timestamps, chords, and hidden audio. Only include confirmed details, or label debated readings clearly.
- **Describe vocal traits, not just names**: For AI music prompts, concrete descriptors (husky, slightly nasal, airy falsetto, relaxed phrasing, close-mic dry verse) produce better results and avoid platform artist-name filters.
- **Avoid quoting full copyrighted lyrics**: Reference only brief phrases when illustrating vocal delivery or lyric-music interplay.

## 蒸馏深度标准 (2026-12-30 用户定)

蒸馏一个歌手或作词人, 必须对他足够了解, 不能只靠作品列表和二手乐评拼凑。成稿前必须查齐四类材料, 缺哪类在报告里明说:

1. **本人访谈/讲座/自述**: 创作流程、心得、技巧、信条 (如林夕书展讲座、方文山盛典访谈)。本人原话优先于乐评转述。
2. **代表作深挖**: 至少 4-6 首, 拆手法不只列歌名; 单曲蒸馏拆调性/速度/核心乐器/人声位置/亮点。
3. **合作者与 credit 分层**: 词/曲/编/制作分开, 不把搭档的手艺算到本人头上。
4. **人生与时代语境**: 出道、转折、低谷、时代位置, 只写已证实的, 传闻标注未证实。

查不到访谈的艺人, 技能里写明材料边界, 不编造心得。用户提供抖音/访谈链接时, 先解析核对字幕再入技能, 注明来源。
