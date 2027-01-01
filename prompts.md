# Gemini prompts: Ճուտոյի Գաղտնի Ուժը

## How to use

1. Make the three reference pictures first. Regenerate them until you like them, because every page copies them.
2. For each page, start a new Gemini chat, attach the files listed under **Attach**, and paste the whole prompt.
3. Save the full-size result in `originals/` under exactly the name given. The book itself uses smaller copies in `images/` (1600 px) and `images/thumbs/` (420 px), which must be made again from the new picture.
4. The names end in `.jpg`. If Gemini gives you a PNG, export it as JPG instead of only changing the ending.
5. Compare each picture with the references before moving on.

If only the dog is wrong, attach that picture and `reference-kuchi.jpg`, and paste:

```
Edit the first picture. Replace the dog with the exact dog from the second picture: same even golden-yellow fur, floppy ears and face, no collar and no dark patches. Keep the dog's pose, position and size. Do not change anything else.
```

## Still to fix

These three need Gemini. Attach the picture from `originals/` and the references listed for that page below, then paste the prompt. Save the result in `originals/` under the same name.

### Page 22: `22-pendant.jpg`

```
Edit the first picture. Remove the large shoe and the blue trouser leg at the left and fill the space with forest floor. Show the pendant lying just beside Giruk's own brown sneaker. Keep everything else exactly the same.
```

### Page 15: `15-river-bend.jpg`

```
Redraw the first picture so that the seven children and the dog run TOWARDS the river. Show them from the side, moving from left to right, with the wide glittering river bend ahead of them at the right. Tatev is in front, with a worried face. Keep the characters, the three thought-clouds and the style exactly the same.
```

### Page 2: `02-chuto-room.jpg`

```
Edit the first picture. Replace the girl's shoes with plain white socks. Keep everything else exactly the same, including the pencil and its lettering.
```

## Step 1: reference pictures

Save these in `references/`, not in `images/`. The book does not show them.

### Kuchi

**Save as:** `references/reference-kuchi.jpg`  
**Attach:** `images/10-clearing.jpg`

```
Create a character reference sheet of the dog in the attached picture, on a plain white background. Show the same dog five times: standing from the front, standing from the side, sitting, running, and lying asleep. It must be identical in every pose.

KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached picture. Landscape, 4:3. No captions, no watermark, no text.
```

### The seven children

**Save as:** `references/reference-children.jpg`  
**Attach:** `images/10-clearing.jpg`

```
Create a character reference sheet on a plain white background, in the style of the attached picture. Show exactly seven children, 9 to 10 years old, standing in one row from left to right, full body, facing the viewer, in the order listed below. Six of them are in the attached picture: keep their faces. The seventh child is new. Every child wears their backpack.

- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.

No animals.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached picture. Landscape, 4:3. No captions, no watermark, no text.
```

### Chuto

**Save as:** `references/reference-chuto.jpg`  
**Attach:** `images/10-clearing.jpg`

```
Create a character reference sheet of the small yellow parrot in the attached picture, on a plain white background. Show the same parrot four times: perched from the front, perched from the side, flying, and puffed up in fright with its feathers on end. It must be identical in every pose.

CHUTO (the parrot): one small budgie-sized parrot, lemon-yellow with a light green tint, small orange beak, black eyes, long thin tail. No blue, no red, no white face.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached picture. Landscape, 4:3. No captions, no watermark, no text.
```

## Step 2: the pages

### Page 1: camp

**Save as:** `originals/01-camp.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Sunny early morning at a summer camp with wooden cabins among green trees. In the foreground Tatev sits on a red-and-white checked blanket, happily solving a crossword in a puzzle magazine with a pencil; beside her are her teal backpack, a small music speaker and a notebook with a little yellow parrot on the cover. Her sun hat lies on the blanket. Kuchi sits next to her. Behind her, Dani blows a bugle, Giruk and Levon do morning exercises, Karina and Elen wash their faces at an outdoor washstand, and a friendly adult squad leader calls everyone. A banner between two trees reads exactly «Մանուշակ».

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly six children appear, each only once. The only parrot is the drawing on the notebook; no live parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark, no text except the Armenian word given above.
```

### Page 2: chuto-room

**Save as:** `originals/02-chuto-room.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-chuto.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Tatev at home in her cosy bedroom, without her hat and backpack, sitting on her bed and playing with Chuto. Chuto perches on her finger with his beak open, as if speaking in a human voice; Tatev looks amazed. On the bed lie a notebook with a little yellow parrot on the cover and a pencil engraved with exactly «Ճուտո». Warm light through the window.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- CHUTO (the parrot): one small budgie-sized parrot, lemon-yellow with a light green tint, small orange beak, black eyes, long thin tail. No blue, no red, no white face.

Important: No dog. No other parrots, toys or parrot posters.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark, no text except the Armenian word given above.
```

### Page 3: chuto-magic

**Save as:** `originals/03-chuto-magic.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-chuto.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A sunny summer camp with wooden cabins. Chuto shrieks from a branch of a mulberry tree with dark ripe berries. Under the tree stands Tatev, surprised, squeezing her pencil in her hand, as a swirl of sparkling rainbow-coloured stars and soft magical mist wraps around her like a veil. At the edge of the mist the camp begins to melt into dense green jungle.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- CHUTO (the parrot): one small budgie-sized parrot, lemon-yellow with a light green tint, small orange beak, black eyes, long thin tail. No blue, no red, no white face.

Important: No dog. No other children.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 4: arrival

**Save as:** `originals/04-arrival.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A dense, misty jungle with damp, leafy ground. Tatev has just woken up, sitting on the ground, confused; her sun hat lies beside her. Kuchi licks her hand. Around her the six other children sit or kneel, bewildered, rubbing their eyes and looking about, their backpacks beside them. A few last rainbow-coloured stars fade in the air.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 5: no-signal

**Save as:** `originals/05-no-signal.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: The seven children stand close together in a dense jungle, worried, holding smartphones. Dani stretches his phone high to look for a signal; Tatev frowns at her screen; Karina and Elen look at one phone together; Giruk sits on a root with his hands spread helplessly. Kuchi sits at Tatev's feet and looks up at her.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. Phone screens show no readable text. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 6: search-party

**Save as:** `originals/06-search-party.jpg`  
**Attach:** `images/10-clearing.jpg` (for style only)

```
Create one illustration in the style of the attached picture. Use it only for style; do not copy its characters.

Scene: Evening at the edge of a forest near a summer camp with wooden cabins. Police officers, hunters and villagers have gathered to search for missing children. In the foreground they lean over a large map; others hold torches and a radio and set off towards the trees. Two police cars with flashing lights stand on the road. Worried but hopeful mood. A banner at the camp gate reads exactly «Մանուշակ».

Important: Adults only: no children. No dogs. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark, no text except the Armenian word given above.
```

### Page 7: bonfire-memory

**Save as:** `originals/07-bonfire-memory.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A happy memory of the evening before: a starry night at the summer camp, a big bonfire, strings of warm lights and wooden cabins. In the foreground the seven children dance the kochari, an Armenian line dance, side by side in one row with their hands on each other's shoulders, laughing. None of them wears a backpack, and Tatev is without her hat. Kuchi jumps happily beside them. In the background two adult camp leaders clap and play a drum.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No other children. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 8: setting-off

**Save as:** `originals/08-setting-off.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: The seven children set off through a dense, damp, shadowy jungle, walking in a line with wooden walking sticks and backpacks, trying to hide their fear. Tatev walks first with Kuchi beside her. Giruk, in the middle of the line, squints and talks with a worried face. Elen glances nervously over her shoulder.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 9: dark-forest

**Save as:** `originals/09-dark-forest.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A dark, frightening jungle with bent thousand-year-old trees, huge roots and fine spiderwebs. Tangled lianas throw shadows that look like dragon silhouettes. The seven children walk in a line over the roots, led by Tatev. Kuchi runs ahead of everyone, ears pricked, barking encouragingly. Levon snaps a branch to mark the way.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. The dragons are only shadows, not real creatures. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 10: clearing

**Save as:** `originals/10-clearing.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A sunny open clearing in the jungle; sun rays stream through sparse treetops. The tired children rest on the green grass, using their backpacks as pillows, eating cookies and drinking juice. Tatev sits in the middle with Kuchi lying beside her. Levon and Giruk have just stood up, ready to go exploring, and Levon points towards the trees.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 11: giruk-runs

**Save as:** `originals/11-giruk-runs.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Giruk comes running out of the jungle into a grassy clearing, panting and shouting, pointing back at the edge of a steep, thorny ravine. Tatev, Karina, Elen and the seventh child jump up in alarm, leaving their backpacks on the grass. Kuchi leaps up with pricked ears. Dani, half sitting, tries to climb down the slope through tall grass and thorny bushes.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly six children appear, each only once. Levon has fallen into the ravine and is NOT visible. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 12: ravine

**Save as:** `originals/12-ravine.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A steep, thorny ravine in the jungle, the dry bed of an ancient river. Levon, a little scratched but unhurt, climbs up the slope holding a rope made of knotted liana stems. At the top, Tatev, Dani, Giruk, Karina, Elen and the seventh child pull the rope together with all their strength. Kuchi stands safely at the edge, watching Levon.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. Nobody wears a backpack. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 13: tadpoles

**Save as:** `originals/13-tadpoles.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Dusk in the jungle with a red sunset glow. The seven children crouch around a small puddle beside the path, lighting it with their smartphone torches and laughing. Little tadpoles swim in the water and round ripples spread. Karina points at the puddle. Kuchi stands at the water's edge with his tail wagging.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 14: night

**Save as:** `originals/14-night.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A peaceful night in the jungle under a starry sky. The children have put up a simple tent of branches, leaves and blankets, with their backpacks neatly beside it. Dani and Karina keep watch by a small campfire; Tatev, Giruk, Levon, Elen and the seventh child rest or sleep close by, wrapped in blankets. Kuchi sleeps curled up next to Tatev.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 15: river-bend

**Save as:** `originals/15-river-bend.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Morning. The jungle thins out into open land dotted with small lakes. In the distance a wide river bend glitters. The children hurry towards it with Kuchi running beside them. Tatev walks in front with a thoughtful, worried face; above her float small, dreamy thought-clouds showing swamps and her worried parents searching.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 16: hedgehog

**Save as:** `originals/16-hedgehog.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Open grassy land with scattered bushes. Kuchi barks stubbornly at a small hedgehog in a bush, front paws down and tail up. The seven children, wearing their backpacks, stand around and laugh. Far in the distance a line of trees can be seen.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. Exactly one hedgehog. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 17: hill

**Save as:** `originals/17-hill.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: The children sit in a circle on the grass a little away from a wide, roaring river, talking things over, with Kuchi lying among them. Across the river, above the treetops, rises the green top of a hill. Levon and Dani point at the hill at the same time.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 18: lifering

**Save as:** `originals/18-lifering.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: On a riverbank the children work together. Tatev pours juice into one shared bottle. Karina and Elen tie empty plastic bottles together with shoelaces to make a little life ring. Levon, Dani, Giruk and the seventh child knot liana stems and old pieces of rope into one long, strong rope. Kuchi watches curiously.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No labels on the bottles. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 19: river-crossing

**Save as:** `originals/19-river-crossing.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A wide river with a strong current. On the far bank, at the right, Tatev stands beside a tree to which the rope is tied; her clothes are wet. The rope stretches across the river. In the water Dani holds on to the rope with one hand and guides Kuchi with the other; Kuchi swims in a life ring made of empty plastic bottles tied with shoelaces. On the near bank, at the left, Giruk, Levon, Karina, Elen and the seventh child hold the other end of the rope and cheer.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No backpack on Tatev or Dani. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 20: rest-after-river

**Save as:** `originals/20-rest-after-river.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: The far bank of the river on a bright sunny day. The happy children lie stretched out on soft green grass, laughing. Kuchi rolls playfully on his back. Around them are little swamps and narrow streams; ahead stand a fir grove and a hill.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 21: old-campfire

**Save as:** `originals/21-old-campfire.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A fir forest with few trees. On the ground is the blackened remains of an old campfire: burnt wood in a ring of stones, no flames. The seven children are overjoyed: they hold hands and dance in a circle around it, jumping. Karina cheers the loudest. Kuchi runs around them happily.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No pendant or other object on the ground. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 22: pendant

**Save as:** `originals/22-pendant.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: Ground-level close-up in a fir grove: a rusty, round, coin-sized pendant on a blue silicone strap rolls out from under Giruk's brown sneaker, large and sharp in the foreground. Behind it, in soft focus, Giruk, Tatev, Levon and Karina lean in with excited faces, and Kuchi sniffs towards the pendant.

Characters:
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly four children appear, each only once. The pendant is plain rusty metal without any writing. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 23: chuto-lands

**Save as:** `originals/23-chuto-lands.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`, `references/reference-chuto.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: In the jungle, Kuchi barks at thick bushes, a red squirrel leaps across the branches, and a flock of colourful wild parrots rises screeching from the treetops in the background. Chuto lands right on top of Tatev's sun hat. Dani points at him and shouts with joy; the other children look up, amazed.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.
- CHUTO (the parrot): one small budgie-sized parrot, lemon-yellow with a light green tint, small orange beak, black eyes, long thin tail. No blue, no red, no white face.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. Chuto is clearly smaller than the wild parrots and is the only yellow one.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 24: birthday

**Save as:** `originals/24-birthday.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-chuto.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A warm, dreamy memory with soft, blurred edges: Tatev's birthday party in her cosy room, with balloons and a cake. Chuto flies freely around the room. The children stand waiting for their turn with raised shoulders, hoping he will land on them. Tatev laughs. Nobody wears a backpack, and Tatev is without her hat.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- CHUTO (the parrot): one small budgie-sized parrot, lemon-yellow with a light green tint, small orange beak, black eyes, long thin tail. No blue, no red, no white face.

Important: Of the squad, exactly seven children appear, each only once. No writing on the cake. No dog.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 25: chuto-flies-away

**Save as:** `originals/25-chuto-flies-away.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`, `references/reference-chuto.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: At the edge of the jungle, with the outlines of camp buildings in the distance. The children squeal with joy, arms in the air. Chuto is frightened: he is puffed up and looks bigger than usual, his feathers stand on end, and he shrieks as he flies off towards the forest, leaving a trail of rainbow-coloured stars. Tatev reaches a hand out after him. Kuchi looks up at him.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.
- CHUTO (the parrot): one small budgie-sized parrot, lemon-yellow with a light green tint, small orange beak, black eyes, long thin tail. No blue, no red, no white face.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. Chuto keeps his lemon-yellow colour even when puffed up.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 26: back-at-camp

**Save as:** `originals/26-back-at-camp.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A summer camp with wooden cabins in calm, ethereal afternoon light. In the foreground Tatev has just opened her eyes and stands holding her backpack, blinking in confusion. Behind her the other six children wait by the road with their backpacks, and Kuchi sits beside them. In the distance cars approach. A banner reads exactly «Մանուշակ».

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- GIRUK: chubby boy, short brown hair, yellow-and-orange striped T-shirt, brown shorts, brown sneakers, blue backpack with a rolled mat on top.
- DANI: athletic boy, deeply tanned skin, short wavy black hair, plain beige T-shirt, blue denim shorts, brown sneakers, orange backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KARINA: girl with round blue glasses, brown hair in a low ponytail, plain purple T-shirt, blue jeans, purple backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- SEVENTH CHILD: girl with short black bobbed hair, plain sky-blue T-shirt, grey trousers, white sneakers, grey backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly seven children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark, no text except the Armenian word given above.
```

### Page 27: mother-hug

**Save as:** `originals/27-mother-hug.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A summer camp with wooden cabins and parked cars, in warm afternoon light. In the foreground Tatev hugs her mother tightly; the mother, a gentle woman with wavy brown hair, a dark pink T-shirt and jeans, kneels and holds her with closed eyes. Tatev's teal backpack has fallen on the grass beside them. Kuchi sits near them, wagging his tail. In the blurred background Levon and Elen greet their own parents.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- ELEN: girl with long straight loose brown hair and a pink headband, plain coral-pink T-shirt, denim shorts, red sneakers, dark blue backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly three children appear, each only once. No pendant on any backpack. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```

### Page 28: final

**Save as:** `originals/28-final.jpg`  
**Attach:** `references/reference-children.jpg`, `references/reference-kuchi.jpg`

```
Create one illustration. Copy the characters exactly from the attached reference pictures: same faces, hair, clothes, colours and fur.

Scene: A quiet, warm, magical ending at the summer camp. In the foreground, large and sharp, is Levon's brown backpack seen from behind on his back, with a rusty, round, coin-sized pendant on a blue silicone strap hanging from it. Further back, Tatev, without her backpack, stands with her parents and turns her head to look at the pendant, smiling in wonder; a faint rainbow-coloured sparkle slides over her hair. Kuchi sits at her side.

Characters:
- TATEV: 9-year-old girl, big brown eyes, long curly reddish-brown hair, straw sun hat with a blue band, plain white T-shirt, pink trousers, blue-grey sneakers, teal backpack.
- LEVON: slim boy, light skin, short straight brown hair, plain green T-shirt, brown shorts, red sneakers, brown backpack.
- KUCHI (the dog): one small golden-retriever-type puppy, knee-high to the children. Fluffy coat in ONE even golden-yellow colour, slightly paler chest, long floppy ears, black nose, dark brown eyes, feathery tail. No black or dark brown patches, no beard, no wiry fur, no collar, no tag.

Important: Exactly one dog. Of the squad, exactly two children appear, each only once. No parrot.

Style: warm, richly detailed children's picture-book illustration, hand-painted digital look, clean dark outlines, soft light, rounded friendly faces with big eyes, the same style as the attached pictures. Landscape, 4:3. No captions, no watermark.
```
