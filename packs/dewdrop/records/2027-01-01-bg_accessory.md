# dewdrop 段3（Issue #60）

- 日付: 2027-01-01
- 作り方: OpenAIの付属画像生成、Lanczosで縮小。人物・品物・家160×160 RGBA、敵320×320 RGBA、背景1344×756 JPEG（品質85）。
- 道具とモデル: ChatGPTのdot付属 image_gen、gpt-image（個別版は応答に表示されない）。
- 参照画像: packs/dewdrop/concept.jpg（画風のみ）。系列は該当する最初の採用画像を2枚目に指定。
- 作者: witchcraze
- ライセンス: LicenseRef-OpenAI-Image-Output
- 選んだ理由: 題材・向き・朝の光と輪郭を確認、40px（品物・家32px）の明暗比較。背景は場所の違い、画風と静かな床を確認。

## 指示文の型

```text
Square picture on a genuinely transparent background (PNG with alpha), with no shadow, ground, glow or scenery. One single subject, complete, nearly filling the picture: leave about 4 percent of the height empty below its feet or base and a thin clear margin on the other sides, so that no outline touches the edge.
Subject, in exactly the style of the reference: <見た目>
系列: The first reference sets the style. The second reference shows a related subject of the same set. Draw the same design as the second reference, changed only in this way: <見た目>
人物: Its head and body are turned towards the right side of the picture, in three-quarter view.
敵: Its head and body are turned towards the left side of the picture, in three-quarter view, not facing the viewer.
品物・家: It is seen in three-quarter view from the front, slightly from above, as one compact object. Nobody is in the picture.
Style, the same for every picture of this set: modern high-definition pixel art, finely crafted from small, deliberate square pixels; clear, fresh colours with rich shading in three or four steps; a continuous dark warm-brown outline (#2E1A17) around every subject, a little thicker than the lines inside; fresh early-morning light from the upper left with a thin pale-gold rim there and soft cool shadows; crisp edges without blur or dithering. Few and large details.
Proportions: people are two and a half heads tall with a large head, big bright eyes, a lively face and short sturdy limbs. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

背景:
```text
One wide 16:9 picture, opaque from edge to edge: an empty stage in the shapes and technique of the reference, with nobody and no creature in it, not even in windows or far away: <場所>, seen straight from the side at eye level.
Early morning just after sunrise, as in the reference: a pale gold and rose sky, long soft light from the upper left and a little mist; indoors, low morning sunbeams fall through the windows. This is scenery behind figures, so it stays quieter than they are: paler, with thin soft lines slightly darker than the colour beside them instead of dark outlines, and gentle contrast. Take the technique and the light from the reference, not its gate, castle, banners, flowers or framing branches.
Everything important lies in the horizontal band between 35 and 90 percent of the height, because the rest is cropped. The plain ground or floor fills the lower 40 percent, is <地面の色>, and is very low in detail.
Style, the same for every picture of this set: modern high-definition pixel art, finely crafted from small, deliberate square pixels; clear, fresh colours with rich shading in three or four steps; a continuous dark warm-brown outline (#2E1A17) around every subject, a little thicker than the lines inside; fresh early-morning light from the upper left with a thin pale-gold rim there and soft cool shadows; crisp edges without blur or dithering. Few and large details.
Proportions: people are two and a half heads tall with a large head, big bright eyes, a lively face and short sturdy limbs. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

## 見た目

- `bg_accessory`: a small jewelry and accessory shop interior, glass-fronted wooden cases of necklaces, rings and brooches, pale cream plaster walls, a tall side window / 地面: muted honey-brown wood
- `bg_alchemy`: a quiet alchemist workshop with a stone workbench, a few large colored glass flasks and a brass alembic, high window and herbs on a shelf / 地面: muted lavender-grey flagstones
- `bg_antlion`: a wide sunken dune basin shaped like an antlion sand funnel, sandy slopes with wind-carved sandstone ridges behind, pale sunrise over desert / 地面: warm muted ochre sand
- `bg_armor`: an armorer shop interior with two empty stands displaying breastplates and a shield rack, one bench and low sunrise from a side window, no mannequins resembling people / 地面: warm muted mid-tone wood
- `bg_auction`: a small auction hall with an empty podium, simple tiered wooden benches and a closed display chest, dawn entering through tall windows / 地面: muted warm grey-brown wood
- `bg_bank`: a stone bank interior with a polished wooden teller counter, an iron-bound vault door and a small set of brass scales, early morning through clear windows / 地面: muted gray marble
- `bg_bar`: an inviting rustic tavern room, curved wooden bar, mugs and barrels on shelves, two simple tables pushed to edges, early light through small shutters / 地面: warm brown wood planks
- `bg_black_market`: a discreet back-alley market stall beneath a plain canvas awning, a closed chest, a few unlabeled bottles and cloth parcels on a counter, distant morning light between brick walls / 地面: muted grey-brown cobbled pavement
- `bg_burn`: a scorched volcanic plain with distant cliffs and winding lava streams in the background, pale warm sunrise through ash haze, quiet flat foreground / 地面: muted dark warm-lilac volcanic stone
- `bg_casino`: an opulent but empty gaming salon, one green felt card table toward the back, carved wooden roulette wheel and elegant teal curtains, early golden sunlight / 地面: muted wine-brown polished parquet
- `bg_chapel`: a humble stone chapel with a small sunburst emblem above a simple altar, plain wooden pews at the edges, translucent pale stained glass catches sunrise / 地面: muted cream-grey stone tiles
- `bg_cosmic`: an ethereal outer-space arena with pale lavender cosmic mist, a distant crescent world and subtle stars, light of a rising sun at the left horizon, a quiet solid astral platform / 地面: muted blue-lilac smooth stone
- `bg_darkness`: a vast abstract dark void with layered faint purple shadows and sparse pale amber glints like dawn filtering through thick mist, a simple neutral platform with no buildings / 地面: muted dark violet-grey flat surface
- `bg_den`: an underground cursed cavern with jagged purplish rock, faint ghostly wisps of morning light finding cracks in the roof, a few weathered stones and no figures / 地面: soft muted grey-purple rocky floor
- `bg_depot`: a timber warehouse with crates, sacks and barrels on broad shelves and a large shuttered window casting low morning beams; uncluttered floor / 地面: mid-tone muted wooden boards
- `bg_event`: a festive town square, an empty decorated performance platform, colorful garlands and two striped booths in the background, dawn mist; no fortified gate or castle / 地面: warm muted tan stone paving
- `bg_event1`: an outdoor traveling merchants' market with two plain cloth stalls, one displaying pottery and the other baskets, open rural valley beyond, fresh sunrise, no town gate, walls, flags or foreground flowers / 地面: muted ochre packed earth
- `bg_exile`: a weighty circular court hall with a raised empty adjudicator's chair and two symmetrical benches, pale warm light entering through austere high windows / 地面: muted warm gray stone floor
- `bg_event2`: the same rural traveling merchants' market as the second reference, changed only by adding a third cloth stall displaying folded textiles, slightly more goods, same valley and dawn light / 2枚目: bg_event1.jpg / 地面: muted ochre packed earth
- `bg_event3`: the same rural traveling merchants' market as the second reference, changed only by adding several more stalls with colorful fabrics and cookware, a fuller market but nobody present, same valley and dawn light / 2枚目: bg_event1.jpg / 地面: muted ochre packed earth
- `bg_farm`: an empty farm pasture with low wooden fences, a small stable and distant green hills, early morning mist over grass, no animals / 地面: muted pale olive grass
- `bg_fortress`: the interior courtyard of a remote rugged military fortress, solid stone parapets, a plain wooden supply rack and iron portcullis far to one side, no twin-tower gate or palace / 地面: mid-tone muted gray stone
- `bg_free`: an open flea market clearing with a few simple low cloth-covered tables holding assorted used pots, tools and baskets, dawn across a quiet grove, no flags or buildings / 地面: muted light brown earth
- `bg_gem_store`: a refined gem merchant interior with small glass cases of colorful cut stones, polishing tools and a scale, cream walls and clear morning light / 地面: muted rose-grey tile
- `bg_god`: a celestial cloud temple, graceful ivory columns supporting a small open shrine, soft sunrise above a sea of clouds, faint gold architectural accents and no palace / 地面: pale muted ivory-blue stone
- `bg_goods`: a home furnishing and household goods shop, one chair, folded rugs and pottery displayed on wooden shelving, warm morning window / 地面: mid-tone honey wood
- `bg_grave`: a quiet old cemetery with a few weathered blank gravestones and a low stone wall in mist, sparse cypress trees, pale dawn / 地面: muted gray-green grass and earth
- `bg_helper`: a modest adventurer help-desk room, low wooden reception counter with a small brass service bell, plain shelf with closed boxes, morning light / 地面: muted warm grey planks
- `bg_item`: a small general item shop with shelves of corked potions, folded cloth, jars and sacks, wooden counter at back, plain morning sunlit interior / 地面: warm muted oak floor
- `bg_job_change`: a guild training chamber containing a weapon rack, practice dummy made of simple bound straw without a face, small robe stand and bare floor, morning light / 地面: muted beige-gray flagstones
- `bg_join_guild`: a warm guild reception hall with a substantial empty counter, a noticeboard with blank papers, two plain unmarked banners and benches at the far edges, morning light / 地面: muted rosy-brown wood
- `bg_library`: an ancient library interior with tall dark wooden shelves, a reading desk and a large round window, shafts of low dawn light / 地面: warm muted brown planks
- `bg_lot`: a cheerful lottery stand interior, wooden hand-cranked spherical raffle drum with a small tray of colored balls on a counter, no lettering or numbers / 地面: warm muted light wood floor
- `bg_medal`: a small royal chamber with a compact empty throne, a display cabinet of metal medallions and a blue velvet curtain, no markings or numbers / 地面: mid-tone lilac-gray marble
- `bg_name_change`: a mystical fortune teller's room, round table with a clear crystal ball and two closed scrolls, mauve drapes, gentle morning sun through a side aperture / 地面: muted rose-brown wood
- `bg_none`: a completely empty neutral simple room with a plain cream-lilac plaster wall, a low indistinct light from an off-screen window, no props, no decoration / 地面: muted warm grey wood
- `bg_phantom`: a mysterious spectral dance hall, translucent pale-lilac hanging veils and ghostly reflections on a quiet floor, faint gold dawn light from high unseen openings, no apparitions or people / 地面: muted lavender-grey polished stone
- `bg_photo`: an empty old-fashioned fantasy portrait studio, a plain soft blue cloth backdrop, a tripod camera with bellows, simple wooden stool pushed beside it and a window diffuser / 地面: warm muted brown wood
- `bg_plantation`: a calm cultivated farm field and glass greenhouse behind rows of leafy crops, open sunrise through soft morning mist, no characters / 地面: muted brown packed soil
- `bg_quest`: an adventurer quest reception room, one service desk with a large noticeboard of blank parchment panels and a rolled map, quiet wooden interior, dawn window / 地面: muted warm brown wood

