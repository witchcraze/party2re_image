# sunflower 段1 施設・町の背景 — 2026-12-31

- 作者: witchcraze
- 道具: ChatGPTのdot付属 image_gen（OpenAIのgpt-image、版は応答に表示なし）
- 参照: packs/sunflower/concept.jpg（画風）
- ライセンス: LicenseRef-OpenAI-Image-Output
- 出力: 1672×941 RGB → LANCZOS 1344×756、JPEG品質85、色補正・切り抜きなし。
- 選定: 施設別の道具、暖色の昼光、下40%の静かな地面、既存人物40pxとの視認性を確認。

## 共通指示文

```text
One wide 16:9 picture, opaque from edge to edge: an empty stage in the shapes and flat colouring of the reference, with nobody and no creature in it: <場所>, seen straight from the side at eye level.
A cheerful, sunny day with warm light, as in the reference. <屋内: Bright sunlight enters through windows.> This is scenery behind figures, so it stays quieter than they are: thin soft lines slightly darker than the colour beside them instead of thick dark outlines, and gentle contrast.
Everything important lies in the horizontal band between 35 and 90 percent of the height, because the rest is cropped. The plain ground or floor fills the lower 40 percent, is a mid-tone <色> clearly darker than the walls, and is very low in detail.
Style, the same for every picture of this set: a cheerful daylight storybook look; one very thick, even, dark brown outline (#3B1A0A) around every subject and thinner lines of the same colour inside; large flat areas of clear, bright colour with a single soft shadow tone; one light from the upper left; no texture, gradients, blur or pixel art. Few and large details.
Proportions: people are two heads tall with a very large head, a simple friendly face, big eyes and short sturdy limbs. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

## 各ID

- `bg_accessory`: a small jewelry and accessory shop, with a wooden display cabinet of bright rings and pendants and a simple velvet display cushion; pale apricot plaster walls; floor: warm tawny wood; indoors.
- `bg_alchemy`: an alchemist's cottage workshop, with a copper distillation vessel, shelves of colorful potion bottles and a simple workbench; cream walls; floor: muted warm brown stone; indoors.
- `bg_antlion`: a sunny sandy desert with a shallow wide bowl-shaped sand pit, a few pale sandstone cliffs and sparse scrub in the distance; floor: ochre sand; outdoors.
- `bg_auction`: a village auction hall with an empty wooden auctioneer's stand, a small low display pedestal and rows of wooden benches against the walls; floor: muted terracotta tile; indoors.
- `bg_bar`: a cozy daytime village tavern with a wooden counter, a few casks and pewter mugs on the far wall; floor: warm honey-brown planks; indoors.

- `bg_black_market`: a discreet back-alley shop beneath a striped canopy, wooden shelves of unmarked sacks and unusual trinkets, bright daylight from the open front; floor: muted reddish-brown cobbles; indoors.
- `bg_burn`: a fiery wilderness of orange volcanic ridges with a few distant ribbons of lava under a clear warm sky; safe broad bare rocky foreground; floor: warm russet stone; outdoors.
- `bg_casino`: an ornate medieval fantasy gaming hall with a large unmarked dice table, tokens and festive lanterns, pale walls with gold trim; floor: muted warm crimson carpet; indoors.
- `bg_chapel`: a tiny chapel with tall arched windows, an arched altar and simple floral carvings in cream stone; floor: warm tan flagstones; indoors.
- `bg_cosmic`: a whimsical sunlit cosmic landscape with an airy clear blue sky, large distant pastel planets and stars, a quiet flat floating stone platform; floor: muted dusty lilac stone; outdoors.
- `bg_darkness`: an otherworldly empty dark-space void, not a building or temple: a vast smooth deep purple and indigo backdrop with a few soft floating black silhouettes of rocks, a broad quiet floating floor under warm ambient light; no blue sky, no architectural arches; floor: muted lavender-gray stone; outdoors.
  - bg_darkness: 初稿は建築物に寄ったため1回再生成。遠景を暗紫の空間、前景は暖光の当たる石床とした。

- `bg_den`: an eerie haunted cave of smooth old stone and a few pale spectral lanterns, warm daylight through a large opening, no ghosts or creatures; floor: muted slate-brown stone; indoors.
- `bg_event`: a cheerful festival square with a floral arch, colorful bunting and a striped canopy near a round fountain; floor: warm tan cobblestones; outdoors.
- `bg_event1`: a small traveling merchant market in a broad leafy village square, one open striped market stall with crates and baskets, stone houses in the distance; floor: warm tan cobblestones; outdoors.
- `bg_event2`: the same traveling merchant market square shown in the second reference, keeping the architecture and well, adding a third purple-striped stall with folded cloth, a fourth stall with pottery and a single string of pennants; no people; floor: warm tan cobblestones; outdoors.
- `bg_event3`: the same traveling merchant market square shown in the second reference at its busiest: five varied colorful striped stalls with baskets and fabrics and festive pennants, all along the back edge leaving a broad quiet front; no people; floor: warm tan cobblestones; outdoors.
- `bg_exile`: a ceremonial judicial hall for the decision of exile, an empty raised carved wooden seat, balanced scales and two plain banners against pale sandstone walls; floor: warm reddish-brown stone; indoors.
- `bg_farm`: a pastoral monster boarding ranch with an empty fenced green paddock and low red-roof barn, a trough and a few rounded hills; floor: muted olive-green grass; outdoors.
- `bg_fortress`: a formidable but sunny stone fortress courtyard, thick battlements, closed heavy wooden gates and plain muted red banners; floor: warm gray-brown flagstones; outdoors.
- `bg_free`: a casual open-air flea market, with scattered mismatched low tables of used pots and folded blankets, no people, village garden walls in the distance; floor: warm muted dusty ochre paving; outdoors.
  - bg_event2/3: 2枚目に今回の bg_event1.jpg を参照。追加指示: The first reference sets the style. The second shows the same market square. Keep the same location and change only the specified number and variety of stalls and festivities.

- `bg_gem_store`: a gemstone shop with a glass case displaying large uncut ruby, sapphire and emerald, and a jeweler's magnifying lens on a small wooden counter; pastel cream walls; floor: muted chestnut wooden floor; indoors.
- `bg_god`: a radiant temple among soft white clouds, cream columns, golden sun disk and pale blue open sky; wide flat platform; floor: warm pale ochre stone; outdoors.
- `bg_goods`: a cozy furniture and general goods store with an upholstered chair, small wooden cabinet and shelf of pots; muted pastel walls; floor: warm tawny wood; indoors.
- `bg_grave`: a quiet garden cemetery with several smooth unlettered gravestones, a stone gate and leafy trees in the background; no people; floor: muted moss-green grass; outdoors.
- `bg_helper`: a friendly help-request reception desk in a village hall with shelves, a brass service bell and neatly rolled blank papers; floor: muted terracotta floor tiles; indoors.
- `bg_join_guild`: an adventurers' guild reception room with a welcoming counter and several plain colored pennants, a large wooden door and a neatly stacked chest; floor: warm medium-brown floorboards; indoors.
- `bg_library`: an old library reading hall with two tall bookshelves, a book resting open on a lectern and high arched windows, pale ochre walls; floor: muted walnut floorboards; indoors.
- `bg_lot`: a village raffle booth, with a wooden revolving lottery drum for colored balls, a small tray of colored wooden balls and a striped awning, no numerals; floor: warm tan cobblestones; outdoors.
- `bg_medal`: a small royal exchange chamber, a modest golden throne at the back, shelves of simple gold medallions and a plain red curtain; floor: muted burnt-orange tiles; indoors.
- `bg_name_change`: a fortune teller's little shop for changing names, a crystal sphere on a side table, purple fabric curtains, blank parchment rolls and a window; floor: warm muted plum-brown wood; indoors.
- `bg_none`: an entirely empty simple room, a plain warm cream plaster wall and a quiet flat wood plank floor, no furnishings, no windows or markings; floor: muted tan wood; outdoors.
- `bg_phantom`: an ethereal phantom realm terrace, airy pale lavender arches and floating pale translucent shapes on distant platforms with warm sunlight, no beings; floor: muted lilac-gray stone; outdoors.

- `bg_photo`: a charming fantasy photography studio, plain rolled pale blue backdrop cloth, a wooden bellows camera on a tripod and a tall simple reflector lamp at the far edge, no people; floor: warm muted cinnamon planks; indoors.
- `bg_plantation`: a sunny orderly vegetable garden with crops in distant beds and a small glass greenhouse, broad empty dirt foreground; floor: warm mid-tone earth; outdoors.
- `bg_reborn`: a peaceful reincarnation chamber with a tall softly luminous golden column and a circular altar at the rear, clean cream walls without text; floor: warm beige stone; indoors.
- `bg_sanctuary`: a white-cloud sanctuary above the world, broad open quiet marble terrace, rounded clouds and a few delicate pale pillars, golden midday sunlight; floor: muted peach-gray stone; outdoors.
- `bg_sealed`: a magical sealed boundary in a sunlit stone clearing, a single pale gold ring of light suspended above a simple circular plinth in the middle distance, distant green hills; floor: muted sage stone; outdoors.
- `bg_snow`: a serene snowfield at a warm golden late-afternoon hour, soft snow-covered hills and a few rounded fir trees in the distance, broad level pale-blue snow foreground darker than the distant lit snow; floor: muted cool blue-gray snow; outdoors.
- `bg_sp_change`: a goddess's spring, a small tranquil stone fountain with clear aquamarine water and a shell-shaped stone ornament framed by flowering trees and pale stone arches, no statue of a person; floor: muted green-gray stone; outdoors.
- `bg_takarakuzi`: a tiny village lottery-ticket booth, a wooden counter displaying colorful blank paper slips in neat trays and a locked wooden prize chest, a blue striped canopy, no text or numbers; floor: warm taupe cobblestone; outdoors.

全40枚を既存背景11枚と並べ、40pxサムネイル・実際の人物40px重ねで確認。背景は人物の輪郭より薄い線、広い前景。暗黒空間のみ題材に合わせて暗紫、その他の明るい昼との一貫性を維持。スキップなし。
