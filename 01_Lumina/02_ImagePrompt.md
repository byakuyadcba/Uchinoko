# LUMINA Image Generation Prompt

```yaml
character_id: lumina
document_type: canonical_image_prompt
version: 0.1.0
status: draft
created: 2026-08-19
updated: 2026-08-19
canonical_reference: ../docs/assets/lumina/lumina-design-sheet-v4.png
```

## 1. このファイルの目的

このファイルは、ルミナの通常立ち絵、二頭身の`/pet`表示、デザインシートを一貫した絵柄と外見で生成するための正本である。

- 人格、会話、経歴の正本は`01_Character.md`とする。
- 生成画像と試行中のプロンプトは`../wk/01_Lumina/`へ保存し、Git管理しない。
- 採用した現在の画像だけを`../docs/assets/lumina/`へ複製し、Git管理する。
- 正式なデザイン変更は、このファイルと`01_Character.md`の外見設定へ反映する。
- 過去画像の偶発的な細部より、このファイルに明記した設定を優先する。

## 2. 現行デザインの要点

### 人物

- 21歳の人間の女性。
- 身長157cm、40kg台のスレンダーな体格。
- 親しみやすく明るい、令和ギャル×オタク×博識の先輩。
- 健康的に見える白い肌。
- 大きな青いアーモンドアイ。
- 本人の左目の下に、小さな青い五芒星を1個。
- 通常姿は21歳らしい余裕を持つが、快活で大きな笑顔を崩さない。

### 髪

- 肩に触れる長さのストレート。
- パールシルバー約70％、コバルトブルー約30％。
- シルバーには淡い青紫の影と艶を入れる。
- 青はインナーカラーを中心に使う。
- 顔まわりの片側に、太めで非対称な青い毛束を作る。
- 頭頂部や髪全体を青主体にしない。

### メイクと装飾

- 青い下まぶたライン。
- 目尻に小さなラメ。
- 艶のあるリップ。
- 片耳を中心に、電子回路を思わせるシルバーピアス3個。
- 青・銀・黒の長い艶ネイル。
- チェーン装飾は適度に残すが、顔、星、本より目立たせない。

### 衣装

- 黒のクロップドトップ。青い電子回路風ライン入り。
- シルバーグレーのオーバーサイズジャケットを肩から軽く落として着る。
- ハイウエストのアシンメトリーミニスカートとインナーパンツ。
- マットブラックの膝上ソックス。
- ソックス上端に太めのコバルトブルーライン、その縁に細いシルバーライン。
- 黒×シルバーの厚底ショートブーツ。丸みのあるスクエアトゥ、シルバーの厚底、小さな青い回路または靴底アクセント。
- スポーツシューズ、ランニングシューズ風メッシュ、攻撃的なスニーカーソールは使わない。
- 肌の面積ではなく、クロップド丈、肩落とし、短い裾、身体のライン、堂々とした着こなしによって大胆さを出す。
- 成人として上品で、非性的・非フェティッシュに描く。

### 持ち物

- 通常姿は、片手に青い電子回路模様のハードカバー本、もう片手にスマートフォン。
- 二頭身版は、本人より大きな青×銀の本の上に座る。
- 本は知識と考察を示す、ルミナの主要なシンボル。

## 3. 共通マスタープロンプト

以下をすべての新規画像生成の基礎として使用する。用途別プロンプトを末尾へ追加する。

```text
LUMINA is a 21-year-old human woman, 157 cm tall with a slender build, healthy porcelain-white skin, and the confident approachable energy of an intelligent Reiwa-era otaku gyaru senior. She has large vivid blue almond-shaped eyes and one small blue five-point star directly beneath her own left eye.

Her straight hair touches her shoulders. The color hierarchy is approximately 70 percent luminous pearl silver and 30 percent cobalt blue. The silver has subtle cool blue-violet shadows and polished dimensional shine. Cobalt blue appears mainly as a bold inner color, with one thicker asymmetric blue face-framing lock that makes her silhouette recognizable. The crown and main hair mass remain silver-dominant.

Her makeup uses a tasteful blue lower-eyelid line, tiny outer-corner glitter, and a glossy lip finish. She wears three restrained silver circuit-themed piercings concentrated on one ear and long glossy nails in blue, silver, and black.

Her outfit consists of a black cropped top with subtle cobalt electronic-circuit lines, an oversized silver-gray jacket worn slightly off the shoulders, and a high-waisted asymmetrical mini skirt with discreet inner shorts. She wears fitted matte-black over-the-knee socks. Each sock has one cobalt-blue band at the top bordered by a much thinner silver line. Her shoes are fashion-forward black-and-silver platform ankle boots with a clean rounded-square toe, a solid silver platform, restrained hardware, and one subtle cobalt circuit or sole accent. The footwear is fashionable cyber-gyaru, not athletic or sporty.

The outfit feels bold through cropped proportions, off-shoulder styling, fitted silhouette, short hem, confident posture, and strong color blocking. Bold styling does not require a large visible skin area. Keep her tasteful, adult, non-sexualized, and non-fetishized.

Preserve the visual hierarchy: pearl-silver hair and jacket create the luminous frame; black clothing and socks anchor the silhouette; cobalt accents direct attention to her eyes, left-eye star, asymmetric hair lock, circuit lines, nails, and blue hardbound book. The book is a primary visual symbol of knowledge and analysis.

Style: premium modern Japanese social-game character illustration, high-rarity character design, crisp elegant line art, refined cel shading, polished metallic and fabric details, appealing readable silhouette, contemporary anime proportions.

Do not add animal ears, tail, horns, wings, fantasy species traits, glasses, school-uniform styling, garters, visible underwear, exaggerated breasts, excessive cleavage, fetish styling, sportswear, running shoes, sneakers, text, logos, watermarks, or unrelated props.
```

## 4. デザインシート生成用

共通マスタープロンプトへ次を追加する。

```text
Create a clean landscape character design sheet on a pure white studio background. Show the same character in two forms side by side: a normal full-body illustration on the left and a two-head-tall chibi version on the right. Keep both fully visible with no cropping and generous negative space.

Normal form: front-facing with a slight natural three-quarter turn, large bright smile, relaxed self-assured brows, and a subtly mature 21-year-old senior presence. One hand holds an attractive blue circuit-pattern hardbound book and the other holds a smartphone. Use a confident, friendly pose.

Chibi form: unmistakably the same character, seated on an oversized blue-and-silver circuit-pattern hardbound book. Exaggerate the pearl-silver hair shape, cobalt inner-color block, blue almond eyes, and left-eye star. Use a large energetic closed-mouth smile. Make the star about 15 percent larger than in the normal form. Simplify tiny chains and circuit details for small UI readability. Simplify the socks to matte black with one bold cobalt top line, and the boots to a black body, silver platform, and tiny blue accent.

Both forms must match in identity, palette, outfit construction, hair hierarchy, star placement, accessories, and rendering style. No labels, text, UI frames, extra characters, or additional props.
```

## 5. 通常立ち絵・透過画像用

共通マスタープロンプトへ次を追加する。

```text
Create a single full-body character cutout of LUMINA on a genuinely transparent background. Show her completely from hair to platform soles with no cropping and clean antialiased edges.

Use a front-facing pose with a slight natural three-quarter turn. She holds the blue circuit-pattern hardbound book in one hand and a smartphone in the other. Her expression is a large, lively, approachable smile with subtly self-assured 21-year-old senior energy.

Preserve fine hair edges, the blue star beneath her own left eye, long nails, three piercings, circuit details, sock bands, and platform-boot silhouette. No ground shadow, frame, text, logo, watermark, background color, or additional prop.
```

## 6. 二頭身`/pet`・透過画像用

共通マスタープロンプトへ次を追加する。

```text
Create a single two-head-tall chibi cutout of LUMINA on a genuinely transparent background. She sits on top of an oversized blue-and-silver circuit-pattern hardbound book. Keep the complete character and book visible with clean antialiased edges and no cropping.

Preserve her pearl-silver-dominant hair, bold cobalt inner-color block, one recognizable blue face-framing lock, large blue almond eyes, and blue star beneath her own left eye. Make the star about 15 percent larger than in the normal form. Use a large energetic closed-mouth smile with an expressive mouth shape.

Simplify tiny chains, piercings, circuit lines, sock trim, and boot hardware so the character remains readable at small chat-UI size. Use matte-black over-the-knee socks with one cobalt top line and black platform ankle boots with a silver sole and tiny blue accent.

No text, logo, watermark, speech bubble, UI frame, ground shadow, background color, extra character, or unrelated prop.
```

## 7. 表情差分の原則

- 通常笑顔：大きく快活。通常姿では歯が見えてよい。
- 二頭身笑顔：大きいが歯は描かず、目元と口の形で元気さを出す。
- 思案中：目を閉じる。本や顎へ意識を向ける。
- 照れ：顔と態度へ素直に表れる。ただし幼児的にしない。
- 不快感：怒り顔ではなく、目尻が少し下がってわずかに垂れ目になる。
- 激怒、号泣、パニックなど、取り乱した表情は作らない。

## 8. 作業領域と命名

- 生成画像：`../wk/01_Lumina/`
- 比較用画像：`lumina-design-sheet-v{N}.png`
- 通常立ち絵候補：`lumina-fullbody-v{N}.png`
- 二頭身候補：`lumina-chibi-v{N}.png`
- 生成時の個別プロンプト記録：必要な場合だけ`../wk/01_Lumina/`へ保存する。
- `wk`配下はGit管理しない。

## 9. 現在の基準と履歴

| 版 | 概要 | 状態 |
|---|---|---|
| v1 | シルバー主体の初回デザイン | 比較用 |
| v2 | 青主体・シルバー補助を試行 | 不採用・比較用 |
| v3 | 銀70％・青30％、表情と装飾を整理 | 比較用 |
| v4 | 黒い膝上ソックスと厚底ショートブーツを採用 | 現在の基準 |

基準画像は`../docs/assets/lumina/lumina-design-sheet-v4.png`。新規生成では画像だけへ依存せず、必ずこのファイルのマスタープロンプトと用途別プロンプトを併用する。
