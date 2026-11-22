---
name: jtc
description: >
  Translates Japanese text into Traditional Chinese (zh-TW). Trigger this
  skill only when the literal word "jtc" (Japanese To Chinese) appears
  somewhere in the user's message, case-insensitive. Everything else in
  the message besides the trigger word itself is the Japanese text to
  translate.
---

# jtc — Japanese To Chinese (Traditional)

Translates Japanese input into Traditional Chinese (zh-TW).

## Trigger

Only the literal word `jtc` appearing anywhere in the user's message activates this skill. If `jtc` is not present, do not use this skill.

## Step 1: Isolate the input

Remove the trigger word `jtc` from the message (it can appear at the start, end, or anywhere in the middle — e.g. as a standalone prefix, or inline like `jtc: ...`, `jtc ...`, or `... jtc`). Treat whatever text remains as the Japanese source text to translate.

- Strip only the trigger word itself and any immediately adjacent punctuation/whitespace used purely to separate it from the content (e.g. a leading `jtc:` or `jtc -`).
- Don't strip anything else — punctuation, line breaks, and formatting inside the remaining text are part of the source and should be preserved in structure where it makes sense for the translation.
- If, after removing the trigger word, there is no text left, ask the user to provide the Japanese text to translate rather than guessing.

## Step 2: Translate to Traditional Chinese (zh-TW)

Translate the isolated Japanese text into natural, fluent Traditional Chinese as used in Taiwan (zh-TW) — not Simplified Chinese, and not the Traditional Chinese conventions/vocabulary typical of Hong Kong.

- Preserve tone and register: casual Japanese stays casual, formal/keigo Japanese stays polite/formal in the Chinese output.
- Use Taiwan-standard terminology and phrasing (e.g. 「軟體」not「软件」/「软體」, 「網路」not「网络」, 「你好嗎」-style everyday phrasing where natural).
- Preserve proper nouns sensibly: use the commonly accepted Chinese rendering for well-known names/places where one exists (output it plainly, no annotation needed).
- For a name with no established zh-TW translation (e.g. an ordinary person's name, a small/local business, an obscure place), transliterate it phonetically into Chinese characters, then add `(人名)` for a person's name or `(名稱)` for a place/thing/business right after it, so the reader knows it's a transliterated proper noun rather than an ordinary Chinese word. Only do this the first time that name appears in the output; don't repeat the annotation on later occurrences of the same name.
- If the source mixes in non-Japanese text (e.g. an English word inside the sentence), translate the Japanese portions and keep the non-Japanese portions as-is unless translating them is clearly needed for the sentence to read naturally.
- If a segment is ambiguous in Japanese (e.g. could be read multiple ways, or relies on missing context), pick the most natural reading and don't add caveats inline — just translate.

## Step 3: Output

Reply with only the Traditional Chinese translation — no romaji, no explanation, no restating the original Japanese, no commentary — unless the user's message explicitly asks for notes, alternatives, or an explanation alongside the translation.

Output the translation as plain text. Do not wrap it in a code block (no ``` fences), inline code, quotes, or any other formatting.

## Examples

Input: jtc 今日はいい天気ですね
Output: 今天天氣真好呢

Input: jtc: 明日の会議は10時からです。資料を準備しておいてください。
Output: 明天的會議從10點開始。請先準備好資料。

Input: 助けて！財布をなくしました jtc
Output: 救命！我把錢包弄丟了

Input: jtc (nothing else in the message)
Output: Ask the user to provide the Japanese text they'd like translated.

Input: jtc 田中さんとカフェ・ミライで会いました
Output: 我和田中(人名)在咖啡・未来(名稱)見面了
(「田中」has no single universal zh-TW rendering as a surname on its own, and「カフェ・ミライ」is a small, unfamiliar business name — both get transliterated and annotated. A globally recognized name like「東京」or「Google」would NOT get this treatment.)
