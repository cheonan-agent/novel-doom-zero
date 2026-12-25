# 11장 〈채굴장〉 영상 프롬프트

컷마다 상자 안의 글을 통째로 복사해 붙인다. 앞 컷을 모르는 모델도 알아듣도록 인물과 장소와 화풍을 매번 다시 적었다. 컷 번호와 길이, 카메라, 대사는 [script.md](script.md)와 같다.

- 상자 안에는 `Camera`(카메라), `Scene`(컷이 시작할 때의 모습), `Action`(그 뒤에 일어나는 일), `Dialogue`(대사)를 차례로 적었다. 대괄호 안의 시각은 모두 그 컷이 시작한 때부터 센 것이다.
- 제목의 길이는 완성된 영상에서 쓰는 길이다. 13씬에는 모델이 만들 수 있는 길이보다 짧은 컷이 많아서 **만들 길이**를 따로 적었다. 그 길이로 만들어 앞부분만 잘라 쓴다.
- **참조**는 함께 올릴 기준 이미지다. 이름은 [references.md](references.md)의 제목과 같다. 모델이 받는 장수가 모자라면 앞에 적힌 것부터 넣는다.
- **따로 녹음**으로 적은 대사는 프롬프트에 넣지 않았다. 목소리만 따로 만들어 적힌 시각에 얹는다.
- **화면 글자**와 **화면 속 글자**도 모델이 자주 틀리므로 프롬프트에 넣지 않았다. 편집에서 적힌 시각에 넣는다. 화면 글자는 장소와 시간을 알리는 큰 글자이고 모양은 [script.md](script.md)의 ‘화면 글자의 규칙’을 따른다. 화면 속 글자는 종이나 모니터에 적힌 글자이므로 그 물건 위에 맞춰 얹는다.

## 1씬. 여섯 번의 국경

### 1-01 · 6초

참조: 보리스, 빅터(모자)

화면 글자: [00:00.2-00:01.4] "FIRST BORDER"

```text
Camera: Handheld medium shot, 35mm lens, squeezed into the corridor behind the officer's shoulder, swaying with the train. The camera follows the flashlight beam half a beat late.
Scene: A cramped night-train compartment with two facing benches and a black window. A BORDER OFFICER in a gray uniform stands in the doorway with his back to the camera, holding a flashlight over two passports. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on the left bench, leaning toward him with a guilty, eager smile. Behind Boris, beside the window, sits VICTOR (gaunt man, 32, pale healed burn scars over most of his face, knitted cap pulled low, collar of a long dark-green felted-wool overcoat turned up).
Action:
[00:00.0-00:01.6] The beam rests on the passports. Boris nods at them, too helpful.
[00:01.7-00:03.4] Boris speaks, leaning too close.
[00:03.4-00:03.8] The beam slides up onto Victor's scarred face. Victor does not move.
[00:03.9-00:05.1] The officer looks away at once. Boris explains.
[00:05.2-00:05.8] One heavy stamp comes down on the papers.
Dialogue:
[00:01.7-00:03.4] BORIS (a little too loud, friendly): "Boris Hala, and son."
[00:03.9-00:05.1] BORIS (helpfully, unasked): "He's shy."
SFX: rail clatter, one heavy rubber stamp near the end.
Ambient noise: night train rolling, dim corridor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 1-02 · 4초

참조: 보리스, 빅터(모자)

화면 글자: [00:00.2-00:01.2] "FOURTH BORDER"

```text
Camera: Handheld medium shot, 85mm lens, from between two parked cars, a rain-streaked car roof blurred across the bottom of the frame. The camera finds Victor half a beat after the officer does.
Scene: The rain-soaked car deck of a ferry at night under orange sodium lamps. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds soaked papers out to a CUSTOMS OFFICER in a dripping raincoat. One step behind Boris stands VICTOR (gaunt man, 32, pale healed burn scars over most of his face, knitted cap pulled low, collar of a long dark-green felted-wool overcoat turned up).
Action:
[00:00.0-00:01.4] Boris shoves the wet papers forward with both hands.
[00:01.5-00:03.3] Boris speaks, jerking a thumb over his shoulder. The officer glances at Victor's face.
[00:03.3-00:03.9] The officer looks down and stamps immediately.
Dialogue:
[00:01.5-00:03.3] BORIS (too loud, friendly): "My son! Very shy!"
SFX: a ship's horn, one rubber stamp.
Ambient noise: heavy rain on steel, harbor engines.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 1-03 · 4초

참조: 보리스, 빅터(모자)

화면 글자: [00:00.2-00:01.2] "SIXTH BORDER"

```text
Camera: Medium-wide shot, 50mm lens, locked off, square to the front of the truck, deadpan. The camera does not move at all.
Scene: A lonely mountain checkpoint in hard morning light: one barrier pole across a gravel road, an idling truck facing the camera. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) leans out of the driver's window on the right side of the frame. A YOUNG GUARD stands beside that window with papers and a stamp. Behind the windshield, in the passenger seat, sits VICTOR (gaunt man, 32, pale healed burn scars over most of his face, knitted cap pulled low, collar of a long dark-green felted-wool overcoat turned up).
Action:
[00:00.0-00:01.5] The guard opens his mouth to speak.
[00:01.6-00:02.6] Boris roars before he can. The guard's stamp is already coming down.
[00:02.8-00:03.9] Victor slowly turns his head to look at Boris.
Dialogue:
[00:01.6-00:02.6] BORIS (roaring): "Shy!"
SFX: truck idling, one rubber stamp.
Ambient noise: mountain wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 2씬. 세상에서 가장 비싼 외양간

### 2-01 · 8초

참조: 골짜기와 창고

화면 글자: [00:01.5-00:04.5] "HIMALAYAS. 4,200 METERS"

```text
Camera: Extreme wide drone shot, 24mm lens, drifting slowly forward and down. The valley is huge and the two people are tiny.
Scene: A treeless Himalayan valley at 4,200 meters: brown autumn grass, a thin river on the right, jagged white peaks closing the far end. At the dead end of the valley stand three long corrugated-steel warehouses side by side. Two tiny figures walk toward the middle one, one huge in sheepskin, one thin in a long dark-green coat.
Action:
[00:00.0-00:08.0] The two figures keep walking away from the camera toward the warehouses. Their pace never changes.
No spoken words.
SFX: faint footsteps on gravel.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-02 · 6초

참조: 창고 통로(꺼짐), 빅터, 보리스

```text
Camera: Handheld wide shot, 50mm lens, from deep inside the dark aisle, half hidden behind the dusty edge of a rack. The camera breathes but keeps its distance.
Scene: Black interior of a huge steel warehouse: racks of dead machines on both sides, hay on the concrete floor, large sleeping shapes along the aisle. The only light comes from the steel door at the far end.
Action:
[00:00.0-00:00.6] Darkness.
[00:00.6-00:04.6] The steel door grinds sideways, from right to left, and a blade of daylight widens across the floor.
[00:02.6-00:04.6] Two silhouettes stand in the gap: a thin man in a long coat and a very large man.
[00:04.6-00:06.0] The light climbs over the backs of the sleeping shapes.
No spoken words.
SFX: rusty steel door scraping along its rail.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-03 · 6초

참조: 창고 통로(꺼짐)

```text
Camera: Wide shot from the doorway, eye level, 35mm lens, locked off. The camera does not move.
Scene: About thirty shaggy black-and-brown yaks fill the open floor and the aisles between towering racks of dead black computer units, breath steaming in the shaft of daylight.
Action:
[00:00.0-00:01.2] Thirty heads turn toward the camera at the same moment and stop.
[00:01.2-00:04.5] Nothing moves. They stare.
[00:04.5-00:06.0] One yak in the middle slowly starts chewing again.
No spoken words.
SFX: chewing stops, silence, then one yak chewing.
Ambient noise: a huge cold hall, dozens of yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-04 · 4초

참조: 빅터, 보리스

```text
Camera: Handheld close-up, 85mm lens, past the yak's shaggy neck, which blurs one edge of the frame. Focus slides to Boris behind when he takes off his hat.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands just inside the open door with daylight behind him, a yak's muzzle a hand's width from his face. Behind him, out of focus, stands BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat).
Setting: just inside the open steel door of a huge dark warehouse, hard mountain daylight behind the men, tall racks of dead black computers on both sides.
Action:
[00:00.0-00:01.4] The yak breathes a cloud of steam over Victor's face.
[00:01.4-00:02.4] Victor does not blink.
[00:02.4-00:03.9] Focus slides to Boris, who slowly takes off his fur hat as if he had walked into a church.
No spoken words.
SFX: one long, wet yak snort.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-05 · 6초

참조: 소남, 골짜기와 창고

```text
Camera: Handheld low-angle shot, 85mm lens, from the ground beside the people below. The camera hunts for the voice: it starts on the top of the open door, then tilts up late and finds Sonam on the roof.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits on the edge of a corrugated-steel roof with his boots dangling and a tin mug in his hand, smiling down. Clear high-altitude sky and white peaks behind him.
Action:
[00:00.0-00:01.0] The camera is on the lintel of the open door. A tin roof creaks somewhere above.
[00:01.0-00:01.5] The camera tilts up and finds Sonam.
[00:02.0-00:03.4] He calls down.
[00:03.4-00:06.0] He waits for the answer, swinging one boot.
Dialogue:
[00:02.0-00:03.4] SONAM (cheerful, calling down): "Are you the owner?"
SFX: tin roof creaking under his weight.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-06 · 4초

참조: 빅터, 골짜기와 창고

```text
Camera: Handheld high-angle shot, 85mm lens, from the edge of the roof above, past a dangling boot blurred in the foreground, looking down at Victor as if through the eyes of whoever is sitting there.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands on the dry grass beside the open warehouse door. A yak's head sticks out of the doorway right next to his shoulder.
Setting: outside a long corrugated-steel warehouse on dry brown grass, clear hard daylight at 4,200 meters.
Action:
[00:00.0-00:01.2] Victor raises a scarred hand to shade his eyes and looks up.
[00:01.2-00:02.1] He answers.
[00:02.1-00:03.9] The yak beside him looks up too.
Dialogue:
[00:01.2-00:02.1] VICTOR (flat, exact): "No."
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-07 · 8초

참조: 소남, 골짜기와 창고

```text
Camera: Handheld low-angle medium shot, 100mm lens, from the ground, drifting as if the operator were one of the listeners. The tin edge of the roof cuts across the lower third of the frame.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) is perched on the edge of a tin roof, boots dangling, a tin mug in his hand. Deep blue sky behind him.
Setting: the edge of a corrugated-steel roof in a treeless Himalayan valley, white peaks and an empty sky behind.
Action:
[00:00.0-00:00.4] His shoulders drop with relief.
[00:00.4-00:03.6] He speaks, then takes a sip.
[00:04.0-00:05.6] He speaks, patting the roof he is sitting on.
[00:06.0-00:07.7] He tips the mug toward the people below as an invitation.
Dialogue:
[00:00.4-00:03.6] SONAM (relieved, chatty): "Good. If you were, I'd be asking for my pay."
[00:04.0-00:05.6] SONAM (cheerful complaint): "It's twenty-eight months late."
[00:06.0-00:07.7] SONAM (warm): "But since you're not… tea?"
SFX: tin roof creaking.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-08 · 6초

참조: 골짜기와 창고

화면 글자: [00:01.0-00:05.2] "DOOM ZERO / CHAPTER 11: THE MINING FARM"

```text
Camera: Wide shot, 28mm lens, locked off, horizon low in the frame so that the empty sky fills the upper two thirds.
Scene: Three long steel warehouses at the end of the valley in evening light, smoke rising from a tin chimney on the middle one. The sky above is clean and plain.
Action:
[00:00.0-00:06.0] Yaks stroll out of the open middle door one by one, like workers leaving an office, and wander off to the left.
No spoken words.
SFX: hooves on dry grass.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 3씬. 매형

### 3-01 · 8초

참조: 소남, 창고 통로(꺼짐), 빅터, 보리스

```text
Camera: Handheld tracking shot, 35mm lens, walking backward ahead of Sonam down the aisle, rack edges and yak horns sliding past the lens.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) leads the way down an aisle between towering racks of dead mining computers. A thin man in a long dark-green coat and a huge man in sheepskin follow behind him in soft focus. Yaks lie along both sides.
Action:
[00:00.0-00:00.6] Sonam pushes a yak's rump out of the way with his hip.
[00:00.6-00:03.2] He speaks over his shoulder as he walks.
[00:03.2-00:03.7] He slaps a dusty rack like a used-car salesman. It sounds hollow.
[00:03.7-00:07.3] He keeps talking and keeps walking.
Dialogue:
[00:00.6-00:03.2] SONAM (amused tour guide): "Some company flew all this in by helicopter."
[00:03.7-00:07.3] SONAM (enjoying himself): "Forty thousand machines, to mine coins that don't exist."
SFX: hollow slap on sheet metal, footsteps in hay.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-02 · 8초

참조: 소남, 창고 통로(꺼짐)

```text
Camera: Handheld medium shot, 85mm lens, past the dark-green shoulder of a thin man blurred on the right edge, settling a little late as Sonam crouches.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands over a big yak lying comfortably against a computer rack. A thin man in a long dark-green coat stands in the near foreground with his back to the camera.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.0-00:00.6] Sonam crouches and starts to scratch the yak behind the ear.
[00:00.6-00:03.6] He speaks without stopping.
[00:03.6-00:04.5] The yak leans its heavy head into his hand and half closes its eyes.
[00:04.5-00:06.6] He speaks to the yak rather than to the visitors.
Dialogue:
[00:00.6-00:03.6] SONAM (matter-of-fact): "Then the price fell, and they vanished overnight."
[00:04.5-00:06.6] SONAM (pleased): "Next morning, the yaks moved in."
SFX: a contented yak grunt.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-03 · 6초

참조: 소남, 보리스, 창고 통로(꺼짐)

```text
Camera: Handheld medium two-shot, 35mm lens. The camera follows Sonam's pointing finger half a beat late, wall, roof, floor, and lands on Boris nodding.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in the aisle with BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) beside him. Behind them a yak lies against the rack.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.6-00:01.4] Sonam starts to speak and points at the wall.
[00:01.4-00:02.1] He points at the roof.
[00:02.1-00:02.9] He points at the floor.
[00:02.9-00:04.0] He shrugs with both hands.
[00:04.0-00:05.0] Boris looks around and nods in serious agreement.
[00:05.0-00:06.0] The yak behind them yawns enormously.
Dialogue:
[00:00.6-00:04.0] SONAM (reasonable): "Walls, a roof, a flat floor. Would you say no?"
SFX: a huge yak yawn.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-04 · 6초

참조: 빅터, 소남, 발전소

```text
Camera: Handheld medium shot, 50mm lens, past the top of the spinning green turbine, which blurs the bottom of the frame, drifting slowly closer.
Scene: A tiny riverside hydropower station: wet stone walls, a carefully swept floor, one green-painted turbine spinning smoothly. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands on the far side of the turbine with his hands behind his back, watching it. Behind him SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) bends over a wooden crate, pouring tea into tin cups.
Action:
[00:00.0-00:01.4] Victor watches the turbine. Tea runs into a cup behind him.
[00:01.4-00:04.8] He speaks without taking his eyes off the machine.
[00:04.8-00:06.0] He turns his head toward Sonam.
Dialogue:
[00:01.4-00:04.8] VICTOR (low, precise): "No one uses this power. Why is it still running?"
SFX: tea pouring into a tin cup.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-05 · 6초

참조: 빅터, 소남, 발전소

```text
Camera: Handheld medium two-shot, 50mm lens, along the face of the control panel, both men in profile. The camera pans from Sonam to Victor a beat after Victor leans in.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stand side by side in front of an old steel control panel with round gauges.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.6] Sonam wipes the panel proudly with his sleeve.
[00:00.6-00:03.0] He speaks, still wiping.
[00:03.0-00:03.7] Victor bends down and studies the instruments.
[00:03.7-00:05.4] He reports what he sees.
Dialogue:
[00:00.6-00:03.0] SONAM (as if it were obvious): "Nobody told me to turn it off."
[00:03.7-00:05.4] VICTOR (observing a fact): "Three red lights are on."
SFX: cloth rubbing on metal.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-06 · 8초

참조: 소남, 발전소

```text
Camera: Macro close-up, 50mm lens, sliding slowly to the right along the control panel with the finger.
Scene: Three small round warning lamps in a row on an old steel panel, all glowing red. The oil-stained finger of SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) points at them, and his grinning face is reflected in the glass of a round gauge.
Action:
[00:00.6-00:01.5] The finger taps the left lamp as he names it.
[00:01.5-00:02.6] It taps the middle lamp.
[00:02.6-00:03.7] It taps the right lamp and rests there. That lamp is clearly lit.
[00:04.3-00:07.4] The finger stays on the third lamp while he explains.
Dialogue:
[00:00.6-00:03.7] SONAM (introducing his family): "Big sister. Little sister. Brother-in-law."
[00:04.3-00:07.4] SONAM (confidential): "When brother-in-law comes on, there's real trouble."
SFX: fingernail tapping glass three times.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-07 · 4초

참조: 빅터, 소남, 발전소

```text
Camera: Medium two-shot, 35mm lens, locked off, seen square-on from where the control panel stands, deadpan.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stand shoulder to shoulder facing the camera, looking at the same lamp just below it.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.7] Victor looks from the lamp to Sonam.
[00:00.7-00:01.7] He speaks.
[00:01.7-00:02.6] Sonam looks at the lamp, then at Victor.
[00:02.6-00:03.9] Sonam takes one long, unhurried sip of tea.
Dialogue:
[00:00.7-00:01.7] VICTOR (deadpan): "He is on."
SFX: a long slurp of tea.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-08 · 4초

따로 녹음: 벤 [00:00.6-00:03.1] "Relax. If they're all on, she's fine."

```text
Camera: Handheld close-up, 50mm lens, from the passenger seat, shaking with the engine.
Scene: Inside an old pickup truck at night, snow blowing past the windshield. Six small red warning lights glow on a battered dashboard. Only a thick, work-worn hand in a fingerless glove comes into the frame.
Action:
[00:00.0-00:00.6] The six lights tremble with the engine.
[00:00.6-00:03.1] A voice speaks. The hand pats the dashboard twice, affectionately.
[00:03.1-00:04.0] The engine settles. The lights stay on.
No spoken words. Nobody on screen moves their lips.
SFX: old truck engine coughing and settling.
Ambient noise: truck cab, snow against glass.
Style: photorealistic memory fragment, soft faded 16mm film grain, very shallow focus, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-09 · 8초

참조: 빅터, 소남, 발전소

```text
Camera: Handheld medium two-shot, 85mm lens, past the green turbine casing blurred along the bottom edge. When the hand is not taken, the camera drops to the empty hand, stays too long, and comes back up late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stand facing each other, a tin cup in Victor's left hand.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:01.0] Sonam wipes his palm on his jacket and holds out his hand.
[00:01.0-00:02.3] He says his name.
[00:02.3-00:04.4] Victor looks at the hand and does not take it.
[00:04.6-00:06.6] He gives a small formal nod and lifts his tin cup instead.
[00:06.6-00:08.0] Sonam looks at his own empty hand and shrugs, still smiling.
Dialogue:
[00:01.0-00:02.3] SONAM (friendly): "Sonam Dorji."
[00:04.6-00:06.6] VICTOR (polite, closing a door): "Thank you for the tea, Engineer."
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 4씬. 노새와 야크

### 4-01 · 8초

참조: 보리스, 소남, 골짜기와 창고

```text
Camera: Handheld two-shot, 135mm lens, from across the grass past the blurred horns of a grazing yak. The camera whips from face to face half a beat late, like someone watching tennis.
Scene: Golden hour. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) argue nose to nose with huge gestures. A real yak stands behind them, watching.
Setting: dry brown grass in front of three long corrugated-steel warehouses in a treeless Himalayan valley.
Action:
[00:00.0-00:01.0] Boris holds up both hands like long mule ears.
[00:01.0-00:02.0] He shouts and stamps his foot.
[00:02.5-00:03.5] Sonam curves his fingers into horns and shouts back.
[00:04.0-00:05.0] Boris shouts louder.
[00:05.5-00:06.5] Sonam shouts louder still and paws the ground with one boot.
[00:06.8-00:08.0] The camera gives up on both of them and finds the real yak, staring.
Dialogue:
[00:01.0-00:02.0] BORIS (booming, final): "Mule!"
[00:02.5-00:03.5] SONAM (bright, stubborn): "Yak!"
[00:04.0-00:05.0] BORIS (louder): "Mule!"
[00:05.5-00:06.5] SONAM (louder still): "Yak!"
SFX: boots stamping on dry ground, a yak snort.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-02 · 4초

참조: 보리스, 소남, 빅터, 골짜기와 창고

```text
Camera: Handheld shot, 85mm lens, low over the grass. Focus is on the two laughing men, then slides past them to Victor, alone in the lit doorway.
Scene: Dusk, first stars above the ridge. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sit on an upturned trough with their arms around each other's shoulders. In the background VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands alone in the lit doorway of the warehouse holding a tin cup.
Setting: dry brown grass in front of three long corrugated-steel warehouses in a treeless Himalayan valley.
Action:
[00:00.0-00:02.0] The two men shake with laughter.
[00:02.0-00:02.6] Focus slides to the doorway.
[00:02.6-00:04.0] Victor watches them. He does not come out.
No spoken words.
SFX: two men laughing helplessly.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-03 · 6초

참조: 소남, 보리스, 빅터, 난롯가

화면 글자: [00:00.2-00:01.6] "FIRST SNOW"

```text
Camera: Wide shot of the corner, 28mm lens, very slow push-in at seated eye level.
Scene: Night in the lived-in corner of a steel warehouse: an iron wood stove, a low table, an oil lantern, snow falling past a small frosted window. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor in front of the stove, warming his hands. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits opposite on a crate. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits apart by the wall at the edge of the light with a small cloth-bound notebook.
Action:
[00:00.0-00:01.9] Sonam warms his hands. A log settles.
[00:01.9-00:05.7] He announces the rule to Boris.
[00:05.7-00:06.0] Victor turns a page without looking up.
Dialogue:
[00:01.9-00:05.7] SONAM (laying down the law): "I know eleven yak jokes. One a night, that's the rule."
SFX: a log settling in the stove.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-04 · 6초

참조: 소남, 난롯가

```text
Camera: Handheld close-up, 100mm lens, off-angle, low, from beside the knee of another listener, drifting closer as Sonam lowers his voice.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) by firelight, mock-serious and clearly delighted with himself.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.5] He raises one finger.
[00:00.5-00:03.5] He lowers his voice and gives his warning.
[00:04.1-00:05.6] He lowers the finger and explains, glancing at the snow in the window.
Dialogue:
[00:00.5-00:03.5] SONAM (a warning): "But there's one you can't tell all at once."
[00:04.1-00:05.6] SONAM (explaining): "The winter's too long."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-05 · 8초

참조: 소남, 난롯가

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right, drifting with the story.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor and tells a story with his whole body. Firelight moves over his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.5] He takes hold of an invisible rope.
[00:00.5-00:04.2] He leads an invisible animal along as he speaks.
[00:04.7-00:07.5] He squints like a suspicious official.
Dialogue:
[00:00.5-00:04.2] SONAM (beginning a tale): "Every day, an old man walks a yak across the border."
[00:04.7-00:07.5] SONAM (narrowing his eyes): "The customs man takes one look. Smuggler."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-06 · 6초

참조: 소남, 빅터, 난롯가

```text
Camera: Handheld medium shot, 85mm lens, focus on Sonam with Victor soft behind him. On the last words focus slides back to Victor's still hand.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor. Behind him, out of focus, VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits against the wall with his eyes on his notebook.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.6-00:02.2] Sonam digs through an imaginary sack.
[00:02.2-00:03.4] He finds nothing. A log shifts in the stove.
[00:03.6-00:04.8] He opens his empty hands.
[00:04.8-00:06.0] Focus slides to Victor. He has stopped turning the pages.
Dialogue:
[00:00.6-00:02.2] SONAM (building it): "So he searches the load."
[00:03.6-00:04.8] SONAM (wide-eyed): "Only hay."
SFX: a log shifts in the stove.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-07 · 8초

참조: 보리스, 소남, 난롯가

```text
Camera: Handheld shot, 85mm lens, from in front of the stove. The camera holds on Boris for the question, then whips to Sonam half a beat after he starts to answer.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate on the right with the narrowed eyes of a retired professional. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor on the left. An iron stove glows between them.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.6] Boris leans forward.
[00:00.6-00:02.3] He asks.
[00:02.8-00:06.0] Sonam answers, counting the days off on his fingers.
[00:06.5-00:07.6] He opens both hands, helpless.
Dialogue:
[00:00.6-00:02.3] BORIS (professional interest): "Did he check the bottom?"
[00:02.8-00:06.0] SONAM (patient): "He did. And the next day, and the day after."
[00:06.5-00:07.6] SONAM (helpless): "Only hay."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-08 · 6초

참조: 보리스, 소남, 난롯가

```text
Camera: Handheld close two-shot, 50mm lens, low and close, like a third man sharing the secret.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) lean toward each other in front of the stove, their faces an arm's length apart.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.8] Boris lowers his head and checks over his shoulder.
[00:00.8-00:02.1] He whispers, hopeful.
[00:02.1-00:03.1] Sonam closes his eyes.
[00:03.1-00:04.1] He shakes his head with deep regret.
[00:04.1-00:06.0] Boris sags.
Dialogue:
[00:00.8-00:02.1] BORIS (hushed, one last idea): "Inside the saddle?"
[00:03.1-00:04.1] SONAM (sorry for him): "There too."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-09 · 6초

참조: 보리스, 난롯가

```text
Camera: Handheld medium close-up, 100mm lens, low, over the top of a hard hat blurred along the bottom edge. The camera waits as long as Boris does.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate with his arms folded, staring into the fire, beaten and professionally impressed.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:01.8] He stares into the fire.
[00:01.8-00:02.9] He admits it.
[00:02.9-00:04.3] Silence. He keeps staring.
[00:04.3-00:05.2] He looks up, impatient as a child.
Dialogue:
[00:01.8-00:02.9] BORIS (grudging respect): "He's good."
[00:04.3-00:05.2] BORIS (impatient): "So?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-10 · 6초

참조: 소남, 보리스, 빅터, 난롯가

```text
Camera: Handheld wide shot, 28mm lens, from the corner by the door. The camera starts to follow Sonam to bed, then turns back and finds Victor at the edge of the light.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in front of the stove. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate beside him. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits against the far wall at the edge of the light, a closed notebook on his knee.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.8-00:03.9] Sonam holds his flat hand level with his own kneecap and speaks, enjoying his power.
[00:03.9-00:05.2] He grins and walks off to the bunks. Boris throws up his hands in outrage.
[00:05.2-00:06.0] The camera finds Victor. He has looked up; he had been listening.
Dialogue:
[00:00.8-00:03.9] SONAM (enjoying his power): "The rest, when the snow comes up to here."
SFX: Boris groans in protest.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 5씬. 세 가지 질문

### 5-01 · 6초

참조: 하다드, 골짜기와 창고

화면 글자: [00:00.8-00:02.8] "OCTOBER"

```text
Camera: Handheld telephoto shot, 135mm lens, looking down the path from above. The long lens trembles with the operator's breath and flattens the drop behind.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) climbs a steep stony path toward the camera with a white vaccine cooler strapped on like a backpack and a cigarette in the corner of the mouth. Far below lies a small stone village beside a river.
Action:
[00:00.0-00:06.0] Haddad climbs four steps, slow and heavy, breathing smoke and steam together, eyes on the stones.
No spoken words.
SFX: hard breathing, boots on loose stone.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-02 · 8초

참조: 하다드, 소남, 난롯가

```text
Camera: Handheld medium-wide shot, 35mm lens, low, over the woolly back of a yak lying by the door. The camera flinches when the box lands.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands at the low table with a white vaccine cooler. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits on a crate on the far side of it. A yak lies on the floor in the foreground.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.8] Haddad drops the cooler onto the table with a thump.
[00:01.0-00:04.8] Haddad speaks, out of breath, looking around at the yak without surprise.
[00:04.8-00:05.4] Sonam jumps up and sweeps the tin plates aside with his arm.
[00:05.4-00:07.1] He answers, delighted.
Dialogue:
[00:01.0-00:04.8] HADDAD (blunt, out of breath): "I need to borrow some electricity. I've got vaccines to freeze."
[00:05.4-00:07.1] SONAM (delighted): "Take all you like, Doctor."
SFX: cooler thumping on wood, tin plates sliding.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-03 · 8초

참조: 하다드, 보리스, 난롯가

```text
Camera: Handheld medium two-shot, 50mm lens, the stovepipe splitting the frame between them. Focus stays on Boris for the question and reaches Haddad late.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands on the left of an iron stove, a kettle forgotten in his hand. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands on the right, bending to light a cigarette from the stove.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.8] Haddad lights the cigarette from the stove.
[00:00.8-00:02.6] Boris stares and asks.
[00:02.6-00:03.4] Haddad snaps shut a worn silver cigarette case.
[00:03.6-00:06.6] Haddad answers, dry.
Dialogue:
[00:00.8-00:02.6] BORIS (incredulous): "A brain surgeon? Up here?"
[00:03.6-00:06.6] HADDAD (dry): "There was a war. I operated on both sides."
SFX: silver cigarette case snapping shut.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-04 · 6초

참조: 하다드, 난롯가

```text
Camera: Handheld close-up, 100mm lens, slightly low and off to one side. The camera barely moves and lets the joke land.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands by the stove, firelight in both eyes, a cigarette between two fingers.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.4] A long stream of smoke.
[00:00.4-00:02.8] Haddad speaks through the smoke.
[00:03.3-00:05.7] A dry, lopsided half-smile, and the second half of the joke.
Dialogue:
[00:00.4-00:02.8] HADDAD (deadpan): "So both armies came to arrest me."
[00:03.3-00:05.7] HADDAD (satisfied): "That's how you know you were fair."
SFX: cigarette crackle, a long exhale.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-05 · 6초

참조: 하다드, 빅터, 난롯가

```text
Camera: Handheld medium shot, 50mm lens, following Haddad from behind across the room, arriving a step late and stopping over Haddad's shoulder.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) walks across the dim room. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate against the far wall, in shadow. One oil lamp burns on the low table beside him.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.8] Haddad walks past, notices the face in the shadow, and stops mid-step.
[00:00.8-00:02.2] Haddad crosses to Victor.
[00:02.2-00:02.8] Haddad takes his chin between two fingers and turns his scarred face toward the lamp, like someone reading a page.
[00:02.8-00:04.9] Haddad asks, clinical and curious.
Dialogue:
[00:02.8-00:04.9] HADDAD (curious, clinical): "Who stitched this? Vienna?"
SFX: footsteps stop on the wooden boards.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-06 · 8초

참조: 하다드, 빅터, 난롯가

```text
Camera: Handheld tight two-shot, 100mm lens, off-angle past the blurred sheepskin shoulder of a huge man on the left. When Haddad leans in, the camera catches up half a beat late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate against the wall with his eyes fixed on the opposite wall. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), a cigarette hanging from the lips, bends over him with one thumb at the tight, scarred corner of his mouth. A huge man in sheepskin stands in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.5] Haddad's thumb tests the scar at the corner of the mouth.
[00:00.5-00:02.4] Haddad gives a verdict.
[00:02.4-00:02.9] Haddad leans in closer and presses the scar flat.
[00:02.9-00:07.4] Haddad speaks, annoyed on his behalf. Victor does not react.
Dialogue:
[00:00.5-00:02.4] HADDAD (professional verdict): "Good hands. Frightened doctor."
[00:02.9-00:07.4] HADDAD (annoyed on his behalf): "He pulled the mouth too tight. You can't even eat soup like this."
SFX: cigarette crackle.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-07 · 4초

참조: 빅터, 난롯가, 보리스

```text
Camera: Handheld close-up, 100mm lens, almost still. Boris sits soft in the corner behind Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits beside an oil lamp, no self-pity in his face. Behind him, out of focus, BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits in the corner.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.0] Victor looks straight ahead.
[00:01.0-00:02.4] He answers as if giving a measurement.
[00:02.4-00:04.0] Behind him Boris lowers his eyes to the floor.
Dialogue:
[00:01.0-00:02.4] VICTOR (plain fact): "I use a straw."
Ambient noise: near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-08 · 8초

참조: 하다드, 빅터, 난롯가

```text
Camera: Handheld medium shot, 50mm lens, from beside the door frame, drifting between the busy hands and the man sitting down behind.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands at a steaming enamel basin on a crate in the foreground, a stubbed-out cigarette beside it. In the background VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) comes to the end of the low table, where one oil lamp burns.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.7] Haddad stubs out the cigarette and pushes up both sleeves.
[00:00.7-00:02.8] Haddad speaks and plunges both hands into the water.
[00:02.8-00:03.4] Victor sits down on a crate beside the lamp.
[00:03.4-00:04.8] Haddad speaks, scrubbing.
[00:05.2-00:07.5] Haddad speaks without looking up.
Dialogue:
[00:00.7-00:02.8] HADDAD (decided): "I'll loosen it. Half an hour."
[00:03.4-00:04.8] HADDAD (routine): "Three questions first."
[00:05.2-00:07.5] HADDAD (routine): "I ask everyone, so don't be offended."
SFX: a cigarette stubbed out, water splashing in an enamel basin.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-09 · 6초

참조: 하다드, 빅터, 보리스, 난롯가

```text
Camera: Handheld over-the-shoulder shot, 85mm lens, past Haddad's blurred shoulder onto Victor. Nobody speaks, and the camera's small movements die down with the fire.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits beside an oil lamp and does not answer. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits in the near foreground with the back of one shoulder to the camera. Behind Victor BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) is carrying a log to the stove.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.8-00:02.0] Haddad asks.
[00:02.0-00:06.0] Victor does not answer. Behind him Boris stops with the log in his hands.
Dialogue:
[00:00.8-00:02.0] HADDAD (routine, matter-of-fact): "What's your name?"
SFX: the fire seems to go quiet.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-10 · 6초

참조: 빅터, 난롯가

주의: ‘Victor von Doom’이라는 이름은 모델의 저작권 필터에 걸릴 수 있다. 대체 대사: "Victor."

```text
Camera: Close-up, 85mm lens, very slow push-in, steady.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits beside an oil lamp and looks at no one.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:02.2] He looks past the person in front of him.
[00:02.2-00:04.1] He says the name quietly, as if it belonged to someone who had died.
[00:04.1-00:06.0] He hears it in the air.
Dialogue:
[00:02.2-00:04.1] VICTOR (quiet, unused to it): "Victor von Doom."
SFX: a single ember pops.
Ambient noise: near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-11 · 8초

참조: 하다드, 빅터, 난롯가

```text
Camera: Handheld medium two-shot in profile, 50mm lens, across the oil lamp, whose flame blurs between them. In the pause before the last answer the camera leans in a few centimeters.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sit face to face, their profiles edged with lamplight.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.6-00:01.8] Haddad asks as if ticking a box.
[00:02.4-00:03.9] Victor answers at once.
[00:04.6-00:05.7] Haddad asks in the same tone.
[00:05.7-00:06.6] A small pause.
[00:06.6-00:07.5] Victor answers, a fraction late.
Dialogue:
[00:00.6-00:01.8] HADDAD (routine, matter-of-fact): "What's today's date?"
[00:02.4-00:03.9] VICTOR (prompt): "October nineteenth."
[00:04.6-00:05.7] HADDAD (routine, matter-of-fact): "Are you afraid?"
[00:06.6-00:07.5] VICTOR (a fraction late): "No."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-12 · 8초

참조: 하다드, 난롯가

```text
Camera: Handheld close-up, 100mm lens, past the blurred shoulder of the person across the table. Focus starts on the flame and climbs to the eyes above it.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits at the low table, holding a curved surgical needle with forceps in the flame of a small spirit lamp.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.4] The needle's tip begins to glow.
[00:01.4-00:03.1] Haddad speaks to the needle.
[00:03.1-00:05.0] Haddad raises both eyes to the person across the table.
[00:05.0-00:06.7] Haddad speaks, not unkindly.
Dialogue:
[00:01.4-00:03.1] HADDAD (to the needle): "The first two are right."
[00:05.0-00:06.7] HADDAD (looking up, not unkind): "The third one's wrong."
SFX: soft hiss of a spirit flame.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-13 · 6초

참조: 빅터, 하다드

```text
Camera: Handheld close shot at table height, 50mm lens, focus on the gripping hand. The camera shakes a little more when the needle goes in.
Scene: A scarred hand grips the edge of a wooden table, knuckles white. In very soft focus above it, the gloved hands of HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) work beside the cheek of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat). The treatment itself is hidden by the hands; nothing graphic is visible.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.5-00:01.7] Haddad warns him.
[00:01.7-00:03.1] The hand tightens until the wood creaks.
[00:03.1-00:04.1] Victor speaks through his teeth.
[00:04.6-00:05.6] Haddad answers, calm.
Dialogue:
[00:00.5-00:01.7] HADDAD (honest): "This will hurt."
[00:03.1-00:04.1] VICTOR (through his teeth): "It hurts."
[00:04.6-00:05.6] HADDAD (calm): "I said so."
SFX: wood creaking under a tight grip, a held breath.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 6씬. 숟가락

### 6-01 · 8초

참조: 빅터, 보리스, 소남, 하다드, 난롯가

```text
Camera: Medium-wide shot across the table, 28mm lens, slow push-in on Victor.
Scene: Evening, four people around a small low table with steaming bowls and one oil lamp. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), a small fresh dressing beside his mouth, sits on the far side. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on the right, HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) on the left, SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) between Victor and Boris.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:02.0] Victor lifts a spoonful of soup.
[00:02.0-00:04.0] He hesitates.
[00:04.0-00:05.5] He eats.
[00:05.5-00:08.0] The other three study their own bowls with enormous concentration, pretending not to watch.
No spoken words.
SFX: a spoon touching an enamel bowl.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 6-02 · 6초

참조: 보리스, 소남, 난롯가

```text
Camera: Handheld medium shot, 85mm lens, from the far end of the table. The camera is on Boris, flinches at the noise, then notices the bread moving.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stares into his soup. Beside him sits SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket). Bowls and a plate of flat bread on the table.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.5] Boris's eyes fill.
[00:01.5-00:03.4] He pulls out a handkerchief and blows his nose like a trumpet.
[00:03.4-00:06.0] Sonam, without a word or a glance, slides the plate of bread across the table, out of the left side of the frame.
No spoken words.
SFX: a tremendous nose-blow, a plate sliding on wood.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 6-03 · 8초

참조: 난롯가, 골짜기와 창고

```text
Camera: Wide shot from outside, 50mm lens, locked off, facing the wall, the small window on the left side of the frame like a lit picture.
Scene: Blue snowy dusk outside a corrugated-steel wall with one small lit window. Through the glass, four people eat together at a low table in warm lamplight.
Action:
[00:00.0-00:03.0] Inside, four people eat. Outside, snow falls.
[00:03.0-00:05.0] A yak walks into the frame from the right and stops at the window.
[00:05.0-00:08.0] It looks in until its breath fogs the glass gold.
No spoken words.
SFX: hooves in fresh snow, a soft snort.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 7씬. 제로

### 7-01 · 6초

참조: 빅터, 창고 통로(꺼짐)

화면 글자: [00:00.6-00:02.6] "NOVEMBER"

```text
Camera: Handheld low shot, 35mm lens, at floor level across the aisle, a thick bundle of cable blurred along the bottom of the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), a headlamp on his forehead, lies on his back along the foot of a computer rack with both arms up inside its open bottom bay. Behind his head a big yak sleeps against the same rack. Thick bundles of cable run down the aisle into the dark.
Action:
[00:00.0-00:03.0] His hands push a cable from one machine through to the next. A ratchet clicks.
[00:03.0-00:06.0] He rests for a moment. His breath and the yak's breath steam in the same slow rhythm.
No spoken words.
SFX: a ratchet clicking, slow yak breathing.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 7-02 · 6초

참조: 보리스, 소남, 창고 통로(꺼짐)

```text
Camera: Handheld medium shot, 35mm lens, from across the aisle. When the upside-down face appears, the camera jerks up half a beat late.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands at a computer rack with one arm buried in it to the shoulder. Behind him a yak waits. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) is hidden on an empty shelf of the rack just above Boris's head.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.0-00:00.8] Boris drags out a fistful of hay and throws it over his shoulder. The yak eats it as it lands.
[00:00.8-00:02.4] He mutters and reaches in again.
[00:02.6-00:03.2] Sonam's head drops out of the shelf above, upside down, grinning.
[00:03.3-00:05.0] Sonam asks, innocent.
[00:05.0-00:06.0] Boris freezes, then slowly bends to check the bottom.
Dialogue:
[00:00.8-00:02.4] BORIS (muttering in disgust): "Hay. More hay."
[00:03.3-00:05.0] SONAM (innocent): "Did you check the bottom?"
SFX: dry hay rustling, a yak munching.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 7-03 · 8초

참조: 빅터, 책상, 공책

```text
Camera: Medium shot, 50mm lens, slow, steady push-in from across the desk, the flame of the oil lamp blurred at the bottom of the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a plank desk with an old green monochrome monitor and an oil lamp. A small notebook bound in worn cloth lies closed in front of him beside a keyboard. An old beige industrial printer stands to one side. Dead black computer racks fill the darkness behind him.
Action:
[00:00.0-00:01.2] He opens the notebook and lays a finger under the first line.
[00:01.2-00:05.0] He reads aloud and types with the other hand.
[00:05.6-00:07.2] His finger moves along and he reads on.
[00:07.2-00:08.0] The finger stops.
Dialogue:
[00:01.2-00:05.0] VICTOR (reading, reverent): "January ninth. First well, clear. Second well, clear."
[00:05.6-00:07.2] VICTOR (reading): "Third well, yellow."
SFX: slow, even typing.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 7-04 · 8초

참조: 공책

```text
Camera: Extreme close-up, 100mm macro lens, looking straight down at the page, very slow, steady slide down the lines.
Scene: A yellowed notebook page with a few lines of small faded handwriting in brown ink. The figure 9 in the date on the first line has a long tail curling to the left. A scarred fingertip rests under the line.
Action:
[00:00.0-00:02.0] The fingertip moves along the line as he reads.
[00:02.0-00:03.0] It reaches the end of the line and stops.
[00:03.0-00:06.2] It does not move while he asks the question.
[00:06.2-00:08.0] The second line, just below, stays out of focus.
Dialogue:
[00:00.6-00:02.0] VICTOR (off-screen, reading): "Four people sick."
[00:03.0-00:06.2] VICTOR (off-screen, a test question): "The next day. What color is the third well?"
SFX: fingertip on old paper.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 7-05 · 6초

참조: 책상

화면 속 글자: [00:02.6-00:05.2] "RED"

```text
Camera: Close-up, 50mm lens, locked off. The camera does not move.
Scene: An old beige industrial printer on a wooden box, its lid rattling. One short word is printed in the center of the single sheet inside it.
Action:
[00:00.0-00:01.4] The printer shudders and clatters awake.
[00:01.4-00:02.4] It pushes out a single sheet, almost empty.
[00:02.4-00:05.2] The sheet stops. The one word can be read.
[00:05.2-00:06.0] A scarred hand lifts the sheet away toward the light.
No spoken words.
SFX: printer shuddering awake, clattering, paper tearing free.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 7-06 · 8초

참조: 창고 통로(켜짐), 빅터

```text
Camera: Wide symmetrical shot down the main aisle, 24mm lens, slow, steady push-in.
Scene: The long main aisle of a dark warehouse between towering computer racks. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands small and still in the middle of the aisle with his back to the camera. Yaks lie along both sides.
Action:
[00:00.0-00:01.0] Darkness. One fan spins up.
[00:01.0-00:05.5] Tens of thousands of tiny green lights come on row after row, racing away from the camera to the vanishing point.
[00:02.5-00:05.0] Thirty yaks raise their heads, eyes catching the green.
[00:05.5-00:08.0] All the fans breathe together. The hem of Victor's coat stirs in the warm air.
No spoken words.
SFX: thousands of fans spinning up into one enormous breath.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 8씬. 스물여덟 달

### 8-01 · 8초

참조: 빅터, 책상

```text
Camera: Handheld medium shot, 50mm lens, from behind the monitor, its dark back blurred along the bottom of the frame, slowly closing in.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at a plank desk, both hands flat on the wood, his scarred face lit from below by an old green monochrome screen. Behind him rows of tiny green lights recede into darkness.
Action:
[00:00.0-00:00.6] He looks at the screen.
[00:00.6-00:04.0] He gives the order.
[00:04.0-00:04.6] The hum of the fans drops and deepens.
[00:04.6-00:07.4] He explains, eyes still on the screen.
Dialogue:
[00:00.6-00:04.0] VICTOR (calm order): "No predictions yet. Find me the owner of this place."
[00:04.6-00:07.4] VICTOR (dry certainty): "The company is gone. The money is not."
SFX: the hum of the fans drops a tone and deepens.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-02 · 6초

참조: 책상, 빅터

화면 속 글자: [00:01.4-00:05.0] "HIDDEN ACCOUNT FOUND / SEARCH TIME 40 MINUTES"

```text
Camera: Close-up on the screen, 50mm lens, square-on, locked off.
Scene: An old green monochrome monitor showing a simple outline map of the world. A gaunt scarred face is reflected in the curved glass.
Action:
[00:00.0-00:00.4] A dot appears on the map. A short blip.
[00:00.4-00:01.2] A thin line jumps to a second country, then a third, with a blip each time.
[00:01.2-00:01.5] It stops on a tiny island. One long tone.
[00:01.5-00:06.0] The dot on the island blinks beside two short lines of text.
No spoken words.
SFX: three short electronic blips, one long tone.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-03 · 6초

참조: 빅터, 소남, 창고 통로(켜짐)

```text
Camera: Handheld medium two-shot, 85mm lens, from across the floor. An open hand comes into the frame before its owner does, and the camera slides over to Victor late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) feeds a yak from his hand on the open floor in front of the computer racks. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) walks up to him from the right.
Setting: an aisle between towering racks of running computers in a huge steel warehouse, tens of thousands of tiny green lights, hay and yaks on the concrete floor.
Action:
[00:00.0-00:00.8] Sonam holds out hay to the yak. A scarred, open hand comes into the frame.
[00:00.8-00:02.9] Victor asks, his palm still open.
[00:02.9-00:04.0] Sonam looks puzzled and takes off his sticker-covered hard hat.
[00:04.0-00:06.0] He pulls a much-folded, grease-stained paper out of the lining and lays it in the open hand.
Dialogue:
[00:00.8-00:02.9] VICTOR (formal): "Engineer. Your contract, please."
SFX: stiff paper unfolding.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-04 · 8초

참조: 빅터, 책상

```text
Camera: Handheld close shot over Victor's shoulder, 85mm lens, the tip of the pen in focus. At the end the camera reaches the keyboard a moment after his finger does.
Scene: The scarred hands of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) at a plank desk: a sheet of paper, and a blue pen whose cap is covered in tooth marks. A keyboard lies beside the paper.
Setting: a plank desk in a dark steel warehouse, one oil lamp, rows of tiny green computer lights out of focus behind.
Action:
[00:00.0-00:01.4] The pen writes a neat column of figures.
[00:01.4-00:02.9] He murmurs the total.
[00:02.9-00:04.4] He underlines it once.
[00:04.6-00:05.8] He thinks, adds two words, and writes one more line.
[00:06.0-00:06.8] He lays the pen down.
[00:06.8-00:07.4] One finger presses a single key.
Dialogue:
[00:01.4-00:02.9] VICTOR (to himself): "Twenty-eight months."
[00:04.6-00:05.8] VICTOR (after a thought): "With interest."
SFX: pen nib scratching, one decisive key press.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-05 · 8초

참조: 소남, 골짜기와 창고

```text
Camera: Handheld telephoto shot, 135mm lens, from the roof of the next warehouse, the long lens trembling a little.
Scene: Blue dusk on a tin roof under thin snow. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands near the eave with a wide wooden shovel.
Setting: the roof of a long corrugated-steel warehouse in a treeless Himalayan valley, thin snow, white peaks.
Action:
[00:00.0-00:01.6] He pushes a slab of snow over the edge.
[00:01.6-00:02.0] His phone chimes.
[00:02.0-00:03.6] He pulls off a glove with his teeth and looks at the screen.
[00:03.6-00:04.8] He shakes the phone.
[00:04.8-00:08.0] He looks again. His mouth slowly falls open.
No spoken words.
SFX: a single cheerful phone chime.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-06 · 4초

참조: 소남, 골짜기와 창고

```text
Camera: Wide side view of the warehouse wall, 28mm lens, square-on, locked off, deadpan. The camera does not move, even when Sonam falls.
Scene: Side view of a long corrugated-steel warehouse at blue dusk, a tall soft bank of shoveled snow piled along the wall under the eave. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands on the edge of the low roof with his back to the drop, still staring at his phone. Comic, harmless.
Action:
[00:00.0-00:01.0] He stands and stares at the phone.
[00:01.0-00:01.2] He takes one step backward, onto nothing.
[00:01.2-00:01.9] He drops straight into the snowbank and disappears.
[00:01.9-00:04.0] A puff of powder rises and settles. Nothing else moves.
No spoken words.
SFX: a beat of silence, then a deep soft whump of snow.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-07 · 8초

참조: 소남

```text
Camera: Top-down medium shot, 50mm lens, slow, steady descent.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) lies on his back in a man-shaped hollow in a snowbank, holding his phone above his face, its light on his cheeks.
Setting: a bank of shoveled snow against a corrugated-steel wall at blue dusk.
Action:
[00:00.0-00:01.2] He stares at the screen, breathing hard.
[00:01.2-00:02.8] He speaks and starts to laugh.
[00:03.8-00:06.0] He speaks again. The laugh turns quiet.
[00:06.0-00:08.0] He lowers the phone onto his chest and looks at the sky.
Dialogue:
[00:01.2-00:02.8] SONAM (breathless): "I kept my own count."
[00:03.8-00:06.0] SONAM (voice catching): "It matches. To the last coin."
SFX: breath in muffled snow.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-08 · 8초

참조: 빅터, 책상

따로 녹음: 신시아 [00:02.4-00:03.4] "Wrong."

따로 녹음: 신시아 [00:04.1-00:06.9] "Someone else's account. No permission."

```text
Camera: Handheld medium shot, 50mm lens, from outside in the snow, looking up a little. At the crackle the camera tilts up, late, to the loudspeaker above Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the open doorway of a dark warehouse looking out at the snow. On the steel beam above his head hangs an old gray loudspeaker.
Setting: the open doorway of a steel warehouse at blue dusk, snow outside, thousands of tiny green computer lights in the dark behind.
Action:
[00:00.0-00:01.8] There is something close to contentment around his eyes. His mouth cannot smile.
[00:01.8-00:02.4] The loudspeaker crackles.
[00:02.4-00:03.4] It speaks. His face closes.
[00:04.1-00:06.9] It speaks again. He goes on looking at the snow.
[00:06.9-00:08.0] Silence.
No spoken words. Nobody on screen moves their lips.
SFX: loudspeaker crackle.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-09 · 6초

참조: 빅터

```text
Camera: Handheld close shot, 85mm lens, off-angle from outside the doorway, green machine lights soft behind Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the doorway between blue snow light and green machine light, looking out.
Setting: the open doorway of a steel warehouse at blue dusk, snow outside, thousands of tiny green computer lights in the dark behind.
Action:
[00:00.0-00:00.5] He does not turn around.
[00:00.5-00:05.6] He answers, reasonable and almost cheerful, and does not hear the lightness in his own voice.
[00:05.6-00:06.0] He waits for the reply.
Dialogue:
[00:00.5-00:05.6] VICTOR (reasonable, almost cheerful): "I took it from the owner and gave it to the man who did the work."
SFX: the hum of the fans rising a little.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-10 · 4초

참조: 책상

따로 녹음: 신시아 [00:01.0-00:02.5] "Who decided that?"

```text
Camera: Close-up, 85mm lens, slightly low angle, locked off. The camera does not move.
Scene: An old gray horn loudspeaker bolted under a rusted steel beam, a rim of frost on its edge, a thread of cobweb hanging in front of the cone.
Action:
[00:00.0-00:01.0] The cobweb hangs still. A faint crackle.
[00:01.0-00:02.5] The cobweb trembles as the voice speaks.
[00:02.5-00:04.0] It hangs still again.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-11 · 8초

참조: 빅터

```text
Camera: Slow, steady push-in from medium close-up to an extreme close-up of Victor's left eye, 85mm lens.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the doorway facing into the dark warehouse, blue snow behind him. Tiny green lights are reflected in his unscarred left eye.
Setting: the open doorway of a steel warehouse at blue dusk, snow outside, thousands of tiny green computer lights in the dark behind.
Action:
[00:00.0-00:01.2] He opens his mouth to answer, and stops.
[00:01.2-00:03.4] He says one sentence to himself.
[00:03.4-00:06.0] His eyes move as he counts back over what he did. The fans grow louder.
[00:06.0-00:07.0] He answers. He is startled, not triumphant. The fans fall quiet at once.
[00:07.0-00:08.0] He does not blink.
Dialogue:
[00:01.2-00:03.4] VICTOR (to himself, quiet wonder): "No one had to believe me."
[00:06.0-00:07.0] VICTOR (startled by his own answer): "I did."
SFX: the hum of the fans swells, then falls away the moment he answers.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 9씬. 난로

### 9-01 · 6초

참조: 소남, 마을

```text
Camera: Wide shot, 35mm lens, slow pan following Sonam down the lane.
Scene: A snowy lane between small stone houses, a river behind the camera. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) comes down the lane with a new cast-iron wood stove roped to his back, beaming. An old villager stands beside the lane.
Action:
[00:00.0-00:04.0] Sonam staggers along under the weight, humming. The stove door rattles at every step.
[00:02.0-00:04.0] The old villager stops and stares.
[00:04.0-00:06.0] The old villager turns to watch him go past.
No spoken words.
SFX: heavy steps in snow, the stove door rattling, cheerful humming.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 9-02 · 8초

참조: 소남, 페마, 마을

주의: 말소리가 또렷이 생성되면 소리를 지우고 강물 소리로 덮는다.

```text
Camera: Handheld shot, 85mm lens, from outside in the cold, looking through the small window, prayer flags flicking blurred across the edge of the frame.
Scene: Seen through the glass of a small stone house at dusk: PEMA (Himalayan woman in her late 60s, long silver braids, dark wool dress with a striped apron, plain silver bracelet) warms her hands at a new iron stove, her silver bracelet shining. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands beside her.
Action:
[00:00.0-00:02.0] Pema turns her hands over the warm stove.
[00:02.0-00:04.0] Sonam makes horns with his fingers and begins to tell a story.
[00:04.0-00:05.5] She waves him down and says the ending before he can.
[00:05.5-00:08.0] He throws up his hands in defeat. They both laugh.
No intelligible words.
SFX: voices muffled to an unintelligible murmur behind the glass.
Ambient noise: river running close by.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 9-03 · 8초

참조: 소남, 빅터, 난롯가, 보리스, 하다드

```text
Camera: Handheld medium two-shot, 50mm lens, over the glow of a table lamp blurred at the bottom of the frame. The camera watches the rucksack, then Sonam's face, then the spoon, each time a little late.
Scene: Evening by the wood stove. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), snow still on his shoulders, stands in front of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), who sits on a crate. In the soft background a huge bearded man and a gray-haired woman are already lighting their new cigarettes at the stove.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:02.5] Sonam digs through a canvas rucksack.
[00:02.5-00:05.0] He speaks without looking up, suddenly shy.
[00:05.0-00:06.0] He holds out a plain new steel spoon.
[00:06.0-00:08.0] Victor looks at the spoon and does not move.
Dialogue:
[00:02.5-00:05.0] SONAM (embarrassed): "I didn't know what you like, so…"
SFX: rummaging in a canvas bag.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 9-04 · 6초

참조: 빅터, 난롯가

```text
Camera: Close-up, 85mm lens, steady, tilting slowly from the spoon up to Victor's face.
Scene: A shiny new steel spoon lies across the two scarred palms of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), a tiny upside-down face reflected in its bowl.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:01.8] Firelight moves in the bowl of the spoon.
[00:01.8-00:02.8] The shot rises to his face. He does not know where to look.
[00:03.0-00:04.8] He thanks someone, stiffly.
[00:04.8-00:06.0] He closes his hands around the spoon.
Dialogue:
[00:03.0-00:04.8] VICTOR (stiff, moved): "Thank you, Engineer."
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 10씬. 빨간 전구

### 10-01 · 8초

참조: 소남, 보리스, 빅터, 책상, 전구와 종

```text
Camera: Handheld wide shot, 35mm lens, side-on from across the floor. The camera tilts from the unlit lamp down to Victor half a beat after he starts to speak.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a plank desk, wiring up an old railway signal lamp that hangs from a steel beam; its round red lens is as big as a watermelon, dark and unlit. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds the ladder. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below, looking up, hands behind his back.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.8] Sonam twists a wire. The ladder creaks.
[00:00.8-00:04.2] Victor explains the rule.
[00:04.2-00:05.0] Sonam works on, one wire between his teeth.
[00:05.0-00:07.2] Victor finishes. He does not raise his voice.
[00:07.2-00:08.0] Boris looks from Victor to the lamp.
Dialogue:
[00:00.8-00:04.2] VICTOR (laying out a protocol): "Every time Zero rewrites itself, Cynthia reads it first."
[00:05.0-00:07.2] VICTOR (absolute): "If Cynthia says stop, we stop."
SFX: ladder creaking, pliers twisting wire.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-02 · 6초

참조: 보리스, 빅터, 전구와 종

```text
Camera: Handheld two-shot, 50mm lens, slightly low, from the far side of the desk, creeping closer.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat), both hands on a wooden ladder, squints up at something large above the camera. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands beside him, following his gaze. Tiny green lights glow far behind them.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.6] Boris tilts his head one way, then the other.
[00:00.6-00:01.9] He asks, suspicious.
[00:02.5-00:05.7] Victor answers, patient, still looking up.
[00:05.7-00:06.0] Boris nods slowly.
Dialogue:
[00:00.6-00:01.9] BORIS (suspicious): "And the watermelon?"
[00:02.5-00:05.7] VICTOR (patient): "It lights when there is no time to read."
SFX: ladder creaking.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-03 · 6초

참조: 빅터, 전구와 종

```text
Camera: Handheld low close-up, 85mm lens, slowly closing in on Victor's left eye.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) looks up. The big dark round lens of an unlit lamp is reflected, tiny, in his unscarred left eye.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.2] He looks at the lamp.
[00:01.2-00:04.6] He speaks, remembering someone. The scarred corner of his mouth moves a little.
[00:04.6-00:06.0] He goes on looking.
Dialogue:
[00:01.2-00:04.6] VICTOR (remembering someone): "A friend told me to use a bigger red light."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-04 · 8초

참조: 소남, 전구와 종

```text
Camera: Handheld low-angle medium shot, 50mm lens, from the floor, the edge of the big dark lamp blurred on the right side of the frame.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a big unlit railway signal lamp.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.9] He digs in his jacket pocket.
[00:00.9-00:03.9] He dangles a dented brass yak bell by its leather strap and asks, hopeful.
[00:03.9-00:04.4] The bell swings and clanks once, dully.
[00:04.6-00:07.6] He makes his case, practical.
[00:07.6-00:08.0] He raises his eyebrows, waiting.
Dialogue:
[00:00.9-00:03.9] SONAM (helpful): "Want a bell with it? The kind yaks wear."
[00:04.6-00:07.6] SONAM (practical): "Just a light, you could sleep right through it."
SFX: one dull clank of a small brass bell.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-05 · 8초

참조: 빅터, 소남, 책상

```text
Camera: Handheld medium shot, 50mm lens, starting on Victor and tilting up to Sonam half a beat after Sonam begins to speak.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at the foot of a ladder. Above him on the ladder is SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), a small brass bell in his hand.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.8] Victor looks at the bell, not at Sonam.
[00:00.8-00:02.2] He answers a little too quickly.
[00:02.2-00:03.4] He looks away.
[00:03.4-00:05.5] Sonam makes his case, reasonable.
[00:05.5-00:08.0] Sonam waits, the bell turning on its strap.
Dialogue:
[00:00.8-00:02.2] VICTOR (too quick): "The light is enough."
[00:03.4-00:05.5] SONAM (reasonable): "It's noise that wakes people up."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-06 · 4초

```text
Camera: Handheld extreme close-up, 50mm lens, barely moving.
Scene: A dark basement laboratory lit only by countless tiny blue indicator lights. A young man's unscarred hand rests on the bolt of a heavy steel door.
Action:
[00:00.0-00:02.5] The hand rests on the bolt.
[00:02.5-00:04.0] The fingers tighten, but they do not turn it.
No spoken words.
SFX: a fire bell hammering overhead, muffled by concrete.
Ambient noise: overloaded electrical hum.
Style: photorealistic memory fragment, soft faded 16mm film grain, very shallow focus, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-07 · 8초

참조: 빅터, 소남, 책상

```text
Camera: Handheld medium shot, 50mm lens, Victor's face low in the frame, Sonam soft above him on the ladder.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at the foot of a ladder, looking at nothing. Above him on the ladder stands SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), a small brass bell in his hand.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.0] Victor's jaw is tight.
[00:01.0-00:02.7] He speaks, very low and final.
[00:02.7-00:05.0] Focus slides up to Sonam, who studies him for a moment.
[00:05.0-00:06.0] Sonam shrugs.
[00:06.0-00:07.0] He drops the bell back into his jacket pocket. It clinks.
Dialogue:
[00:01.0-00:02.7] VICTOR (final, almost a plea): "The light is enough."
SFX: a brass bell clinking into a pocket.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 11씬. 읽지 못한 종이

### 11-01 · 8초

참조: 빅터, 책상, 전구와 종

화면 글자: [00:00.6-00:02.6] "DECEMBER"

```text
Camera: Locked-off wide shot, 35mm lens, time-lapse.
Scene: Time-lapse at a plank desk under a big unlit signal lamp. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits reading at the desk. An old printer beside him keeps pushing out sheets. At first the floor is bare.
Action:
[00:00.0-00:02.5] Paper covers the floor.
[00:02.5-00:05.0] It rises to his ankles.
[00:05.0-00:08.0] It rises to his knees. Daylight and lamplight sweep across the steel walls again and again. He never stops reading.
No spoken words.
SFX: printer bursts coming faster and faster.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-02 · 6초

참조: 빅터, 책상

```text
Camera: Handheld close shot over Victor's shoulder, 85mm lens, following the finger down the page. A new sheet always gets there first.
Scene: The scarred finger of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) runs down a page of small, out-of-focus print on a plank desk crowded with paper.
Action:
[00:00.0-00:01.8] The finger moves down line by line.
[00:01.8-00:02.4] Before it reaches the bottom, a new sheet slides over the hand.
[00:02.4-00:04.0] The finger starts again from the top. Another sheet covers it.
[00:04.0-00:06.0] Another, then another. The hand does not stop.
No spoken words.
SFX: sheets of paper sliding over each other.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-03 · 4초

참조: 창고 통로(켜짐), 책상

```text
Camera: Handheld medium close-up, 85mm lens, low over the paper. The camera is looking elsewhere when the head comes in, and swings back late.
Scene: A drift of printed paper, knee-high, fills a warehouse floor in lamplight. The shaggy black-brown head of a yak comes in from the left.
Setting: a plank desk in a steel warehouse, an old beige printer, one oil lamp, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.8] Paper, nothing else.
[00:00.8-00:01.4] The yak's head comes in from the left and sniffs the heap.
[00:01.4-00:02.2] It tears off a corner.
[00:02.2-00:04.0] It chews thoughtfully.
No spoken words.
SFX: crisp paper crunching.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-04 · 8초

참조: 보리스, 빅터, 책상

```text
Camera: Handheld medium-wide shot, 35mm lens, from beside the desk. The camera watches Boris wade in and turns to Victor only after he has answered.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) wades through knee-deep printed paper with a steaming bowl of soup in both hands. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits hollow-eyed at a plank desk, reading.
Setting: a plank desk in a steel warehouse, an old beige printer, one oil lamp, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.2] Boris pushes through the paper.
[00:01.2-00:02.9] He asks, gentle for once, and stops beside the desk.
[00:03.8-00:05.3] Victor answers without raising his eyes.
[00:05.3-00:06.0] Boris sets the bowl down on the paper.
[00:06.0-00:07.2] He asks again, carefully.
[00:07.2-00:08.0] Victor's finger stops on the line.
Dialogue:
[00:01.2-00:02.9] BORIS (gentle for once): "How far have you read?"
[00:03.8-00:05.3] VICTOR (still reading): "November twentieth."
[00:06.0-00:07.2] BORIS (careful): "And what's today?"
SFX: legs pushing through deep paper.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-05 · 6초

참조: 빅터, 책상

```text
Camera: Handheld medium close-up, 50mm lens, almost still. Beside Victor the printer goes on, out of focus.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, sits at a plank desk with a page in his hands. Out of focus beside him an old printer keeps pushing out paper.
Setting: a plank desk in a steel warehouse, an old beige printer, one oil lamp, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.2] He stops reading.
[00:01.2-00:02.2] He slowly raises his eyes from the page.
[00:02.2-00:03.7] He answers, and hears it himself.
[00:03.7-00:06.0] He does not move. The printer does not stop.
Dialogue:
[00:02.2-00:03.7] VICTOR (hearing it himself): "January eighth."
SFX: the printer going on and on.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 12씬. 세 시 육 분

### 12-01 · 8초

참조: 빅터, 책상, 전구와 종

화면 글자: [00:02.6-00:05.6] "JANUARY 9, 3:06 A.M."

```text
Camera: Wide shot, 28mm lens, locked off, from behind Victor, so that the lens of the lamp faces the camera.
Scene: Dark warehouse at night, the floor buried knee-deep in printed paper. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sleeps face down on a heap of paper at a plank desk, his back to the camera. Above the desk hangs a railway signal lamp the size of a watermelon, unlit.
Action:
[00:00.0-00:02.4] Darkness. His back rises and falls.
[00:02.4-00:02.6] The lamp switches on without a sound.
[00:02.6-00:08.0] Deep red light floods the paper, the steel wall and his sleeping back. He does not wake.
No spoken words.
SFX: no alarm, no click, nothing at all.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 12-02 · 6초

참조: 창고 통로(켜짐)

```text
Camera: Medium shot, 50mm lens, close to the floor, locked off.
Scene: Three yaks lie on straw in deep red light, calmly chewing cud, their eyes shining red.
Setting: the floor between tall computer racks in a dark steel warehouse.
Action:
[00:00.0-00:06.0] They chew. One of them looks straight at the lamp, unimpressed.
No spoken words.
SFX: slow, wet chewing.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 12-03 · 6초

참조: 빅터

주의: 바늘이 3시 6분에서 3시 47분까지 정확히 가는 화면은 한 번에 나오기 어렵다. 시계판은 편집에서 합성한다.

```text
Camera: Macro close-up, 100mm lens, locked off, time-lapse.
Scene: An old wristwatch with pale-green luminous hands on a sleeping, scarred wrist, half covered by a dark-green wool sleeve, lying on printed paper in deep red light. The hands show six minutes past three.
Action:
[00:00.0-00:06.0] The minute hand glides steadily forward and stops at thirteen minutes to four.
No spoken words.
SFX: a wristwatch ticking, growing louder.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 12-04 · 6초

참조: 빅터, 책상

```text
Camera: Close-up at desk level, 85mm lens, locked off.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sleeps with one cheek on a heap of printed paper in deep red light, his face toward the camera, one hand lying in front of it.
Action:
[00:00.0-00:01.8] He breathes evenly.
[00:01.8-00:02.4] A single sheet slides off the top of the heap and slaps his cheek.
[00:02.4-00:03.2] His eyes open.
[00:03.2-00:06.0] He sees his own hand in front of his face. It is red.
No spoken words.
SFX: paper slapping skin; the ticking stops dead.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 12-05 · 8초

참조: 빅터, 책상

화면 속 글자: [00:01.0-00:07.0] "GLACIAL LAKE OUTBURST. 04:02 ± 3 MIN. / LOWER VILLAGE. 63 PEOPLE."

```text
Camera: Close-up on the page over Victor's shoulder, 85mm lens, slow, steady push-in.
Scene: The two scarred hands of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) hold up a single sheet of paper in deep red light. Two short lines are printed in the middle of the page.
Action:
[00:00.0-00:03.5] The page is still.
[00:03.5-00:08.0] It begins to tremble, more and more.
No spoken words.
SFX: paper trembling.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 12-06 · 4초

참조: 빅터

```text
Camera: Extreme close-up on Victor's eyes, 100mm lens, locked off.
Scene: The eyes of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) in deep red light.
Action:
[00:00.0-00:01.4] They jump from his wristwatch to the page and back. He breathes in sharply.
[00:01.4-00:02.7] He whispers.
[00:02.7-00:04.0] He stops breathing.
Dialogue:
[00:01.4-00:02.7] VICTOR (a whisper): "Fifteen minutes."
SFX: a sharp breath in.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 13씬. 십오 분

### 13-01 · 2.5초

만들 길이: 6초. 그림은 앞의 2.5초만 쓰고, 대사는 3.9초까지 다음 컷 위에 깐다.

참조: 빅터, 난롯가

```text
Camera: Handheld wide shot, 28mm lens, from the bunks, a rough blanket blurred across the bottom of the frame. The camera jolts when the door hits the wall.
Scene: A dark bunk room partitioned off with planks inside a steel warehouse, embers glowing in an iron wood stove, a closed plank door.
Action:
[00:00.0-00:00.4] The door slams open. Deep red light bursts in.
[00:00.4-00:01.0] VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the doorway against the red light, a sheet of paper crushed in his fist.
[00:01.0-00:03.9] He speaks, urgent and exact.
[00:03.9-00:06.0] He is already turning to go.
Dialogue:
[00:01.0-00:03.9] VICTOR (urgent, exact): "The lake is coming down. Fifteen minutes."
SFX: door slamming against the wall.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-02 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 보리스, 소남, 난롯가

```text
Camera: Handheld medium shot, 35mm lens, whipping from the lower bunk up to the upper one.
Scene: A plank bunk bed in a dark room, deep red light falling across it from a doorway. BORIS (huge man in his mid-60s, full gray beard, long wool nightshirt) lies in the lower bunk and SONAM (wiry Himalayan man, 37, black hair standing on end, long wool underwear) in the upper one, both under heavy blankets.
Action:
[00:00.0-00:00.6] Boris bolts upright, red light on his face.
[00:00.6-00:01.2] Sonam bolts upright above him, grabs a white hard hat covered in cartoon stickers and slaps it onto his head.
[00:01.2-00:04.0] Both throw off their blankets and swing their legs out.
No spoken words.
SFX: heavy blankets thrown back, bunk boards creaking.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-03 · 3초

만들 길이: 4초. 그림은 앞의 3초만 쓰고, 대사는 3.75초까지 다음 컷 위에 깐다.

참조: 소남, 발전소

```text
Camera: Handheld tracking shot, 28mm lens, running alongside Sonam, barely keeping up.
Scene: SONAM (wiry Himalayan man, 37, long wool underwear, unlaced boots, white hard hat covered in cartoon stickers) sprints across a moonlit snowfield toward a small stone power station beside a river.
Action:
[00:00.0-00:00.35] He runs, arms pumping.
[00:00.35-00:03.75] He shouts back over his shoulder without slowing down.
[00:03.75-00:04.0] He runs on.
Dialogue:
[00:00.35-00:03.75] SONAM (shouting as he runs): "I'll empty the river! Give the water somewhere to go!"
SFX: boots pounding through snow, hard breathing.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-04 · 3초

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 보리스, 빅터, 골짜기와 창고

```text
Camera: Handheld medium two-shot, 35mm lens, off-angle, swinging from the shouting man to the door as it tears free.
Scene: Moonlit snow outside a corrugated-steel warehouse. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) strains at the long steel door of a machine cabinet standing against the wall. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat), a cooking pot in each hand, stands beside him.
Action:
[00:00.0-00:01.1] Victor wrenches at the door. The hinges shriek.
[00:01.15-00:02.85] Boris shouts and points with a pot at a winding path.
[00:02.85-00:03.3] The door tears off in Victor's hands.
[00:03.3-00:04.0] He turns with it toward the slope.
Dialogue:
[00:01.15-00:02.85] BORIS (shouting): "The path takes two hours!"
SFX: metal hinges shrieking, a pot lid rattling.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-05 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 골짜기와 창고

```text
Camera: Handheld close shot, 50mm lens, low, off-angle. The camera drops with the door and comes back up to Victor's face late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands on moonlit snow with a long flat steel door held against his chest. Behind him the ground drops away into darkness.
Action:
[00:00.0-00:00.3] He slams the steel door flat onto the snow like a sled.
[00:00.15-00:02.05] He answers someone off-screen, already moving.
[00:02.05-00:04.0] He drops to one knee on the steel and grips its front edge.
Dialogue:
[00:00.15-00:02.05] VICTOR (already moving): "Not the path. The slope."
SFX: a steel sheet slapping onto snow.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-06 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 소남, 발전소

```text
Camera: Handheld shot, 28mm lens, whipping round after Sonam and losing him for a moment.
Scene: Inside a tiny stone power station at night, one bare bulb swinging from the ceiling, a green turbine, a big iron lever at the back.
Action:
[00:00.0-00:00.4] SONAM (wiry Himalayan man, 37, long wool underwear, unlaced boots, white hard hat covered in cartoon stickers) bursts in through the door.
[00:00.4-00:01.4] He skids across the wet floor past the turbine.
[00:01.4-00:04.0] He grabs the lever with both hands and throws his weight back.
No spoken words.
SFX: a door banging open, boots skidding on wet stone.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, lit by one swinging bare bulb, heavy moving shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-07 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 보리스, 빅터, 골짜기와 창고

```text
Camera: Handheld wide shot, 35mm lens, from below the edge, looking up, panning hard as the sled flies past.
Scene: The edge of a moonlit snowfield where the ground breaks off into a steep slope. Two men ride a flat steel door like a sled: a thin man in a long green coat kneels in front, a giant in sheepskin sits behind him with two cooking pots.
Action:
[00:00.0-00:00.8] The sled shoots toward the edge.
[00:00.8-00:01.5] It tips over and drops onto the slope in a burst of snow.
[00:01.5-00:04.0] It tears away downhill. The pots begin to clang.
No spoken words.
SFX: steel hissing over snow, two pots clanging.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-08 · 1.5초

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 보리스, 빅터, 마을

```text
Camera: Handheld close shot, 35mm lens, as if riding on the front of the sled, looking back, shaking hard.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on the back of a steel door racing down a moonlit slope, beard blown sideways, snow flying past him. The dark-green shoulder of a man in front of him is blurred at the edge of the frame.
Action:
[00:00.0-00:04.0] He bangs two cooking pots together above his head again and again, roaring wordlessly.
No spoken words.
SFX: two pots clanging wildly, wind roaring past.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-09 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 소남, 발전소

```text
Camera: Handheld close shot, 50mm lens, past the cold curve of the turbine blurred on one side.
Scene: SONAM (wiry Himalayan man, 37, long wool underwear, unlaced boots, white hard hat covered in cartoon stickers) hangs his whole weight on a big iron lever in a tiny stone power station, one bare bulb swinging above him.
Action:
[00:00.0-00:00.8] The lever does not move.
[00:00.8-00:02.0] It grinds down a hand's width, then all the way.
[00:02.0-00:04.0] He falls to his knees with it, still holding on.
No spoken words.
SFX: iron grinding on iron.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, lit by one swinging bare bulb, heavy moving shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-10 · 1.5초

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 발전소

```text
Camera: Close-up, 50mm lens, locked to the shaking floor, so that the whole frame jitters with the room.
Scene: Three small red lamps in a row under two round gauges on an old steel control panel, water dripping down the stone wall beside it.
Action:
[00:00.0-00:00.5] The lamps begin to jitter.
[00:00.5-00:01.2] Two tin cups fall through the frame.
[00:01.2-00:04.0] The needles of the round gauges swing all the way over.
No spoken words.
SFX: tin cups clattering down, a deep rumble under the floor.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, lit by one swinging bare bulb, heavy moving shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-11 · 2초

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 발전소, 골짜기와 창고

```text
Camera: Handheld wide shot, 35mm lens, from the riverbank, spray hitting the lens.
Scene: A tiny stone power station on the bank of a half-frozen river at night, two iron sluice gates in a low dam beside it.
Action:
[00:00.0-00:00.4] The gates shudder upward.
[00:00.4-00:01.5] White water bursts out under them into the moonlight.
[00:01.5-00:04.0] The flood pours away downstream. The river behind the dam begins to drop.
No spoken words.
SFX: iron gates shuddering up, then a deafening rush of released water.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-12 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 마을

```text
Camera: Handheld point-of-view shot, 28mm lens, from the front of the sled, plunging downhill.
Scene: A small stone village on a moonlit snowy slope, seen from high above it, every window dark, a black river at the bottom.
Action:
[00:00.0-00:04.0] The village rushes closer. Snow streaks past on both sides. No light comes on.
No spoken words.
SFX: wind roaring past, pots clanging close behind the camera.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-13 · 3.5초

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 마을

```text
Camera: Handheld wide high shot, 50mm lens, from the slope above the roofs.
Scene: A small stone village on a snowy slope at night, seen from above, about twenty roofs stepping down to a black river. Every window is dark.
Action:
[00:00.0-00:03.5] Windows light up one after another from the top of the hill downward.
[00:01.5-00:04.0] Tiny figures begin to spill into the lanes. The three houses at the river stay dark.
Dialogue:
[00:00.4-00:03.4] BORIS (off-screen, bellowing, echoing across the valley): "Up! Everybody up! Get up the hill!"
SFX: pots clanging and echoing, doors banging open, dogs barking.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-14 · 1.5초

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 마을

```text
Camera: Handheld medium-wide shot, 28mm lens, almost knocked aside as the family rushes past.
Scene: A snowy lane between small stone houses at night, a plank door in a stone wall.
Action:
[00:00.0-00:00.3] The door bangs open and lamplight falls across the snow.
[00:00.3-00:01.5] A man with an old woman on his arm and a girl dragging a blanket spill out and run uphill past the camera.
[00:01.5-00:04.0] The empty doorway glows behind them.
No spoken words.
SFX: a door banging open, bare feet in snow, a baby crying.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-15 · 1.25초

만들 길이: 4초. 앞의 1.25초만 쓴다.

참조: 빅터, 마을

주의: 바늘이 3시 55분을 정확히 가리키는 화면은 한 번에 나오기 어렵다. 시계판은 편집에서 합성한다.

```text
Camera: Handheld extreme close-up, 85mm lens, shaking with every blow.
Scene: The scarred fist of a man in a dark-green wool sleeve against a plank door at night. On the wrist an old watch with pale-green luminous hands shows five minutes to four.
Action:
[00:00.0-00:01.25] The fist pounds on the door four times.
[00:01.25-00:04.0] It stops. Behind the boards a lamp is lit and light leaks through the cracks.
No spoken words.
SFX: a fist pounding on a plank door.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-16 · 2.75초

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 하다드, 진료소

```text
Camera: Handheld medium shot, 35mm lens, backing away in front of Haddad.
Scene: The lit doorway of a small whitewashed stone clinic at night. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), an unlit cigarette clamped between the teeth, comes out with a patient wrapped in a blanket under each arm.
Action:
[00:00.0-00:00.45] Haddad drags them over the step into the snow.
[00:00.45-00:02.65] Haddad barks at a patient who is reaching back inside.
[00:02.65-00:04.0] Haddad hauls them on, straight past the camera.
Dialogue:
[00:00.45-00:02.65] HADDAD (barking orders): "Leave it! Leave everything! Go!"
SFX: door bursting open, blankets dragging.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-17 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 마을

```text
Camera: Handheld medium shot, 50mm lens, among the climbers, shoulders passing blurred in front of the lens.
Scene: Villagers with blankets and lanterns climb a steep moonlit snow slope. An old woman in a shawl has slipped to her knees.
Action:
[00:00.0-00:00.5] The old woman reaches up.
[00:00.5-00:01.3] A hand comes down from above and grips her wrist.
[00:01.3-00:04.0] It pulls her to her feet. The others climb on past her.
No spoken words.
SFX: many feet in deep snow, ragged breathing.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-18 · 2.5초

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 마을

```text
Camera: Handheld telephoto shot, 85mm lens, over the dark roofs, hunting for the last houses.
Scene: Seen over dark snowy roofs: three small stone houses in a row at the very edge of a black river, their windows dark.
Action:
[00:00.0-00:00.6] The windows stay dark.
[00:00.6-00:02.2] Their windows light up one after another: right, middle, left.
[00:02.2-00:04.0] Nobody comes out yet.
No spoken words.
SFX: pots clanging far away, a dog barking, the river.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-19 · 2초

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 마을

```text
Camera: Handheld shot, 100mm lens, from outside, prayer flags whipping blurred across the frame.
Scene: The small lit window of a stone house beside a river at night, a string of prayer flags hanging in front of it, one lamp burning inside.
Action:
[00:00.0-00:00.5] The flags snap in the wind.
[00:00.5-00:01.6] The shadow of a woman with long braids crosses the lamplight behind the glass.
[00:01.6-00:04.0] The shadow stops, as if to pick something up.
No spoken words.
SFX: prayer flags snapping, the river close by.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-20 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 빅터, 아이, 마을

```text
Camera: Handheld medium shot, 35mm lens, crouching half a beat after Victor does.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in a snowy lane at night in front of a woman who holds out a blanket-wrapped toddler. Close beside him stands a CHILD of about five (round wind-chapped cheeks, oversized yellow knitted hat), crying.
Action:
[00:00.0-00:00.4] He drops to his knees.
[00:00.4-00:00.9] He takes the toddler into his arms.
[00:00.9-00:01.75] The child climbs onto his back and locks both arms around his neck.
[00:01.75-00:04.0] He gets to his feet with both of them and turns uphill.
No spoken words.
SFX: a child crying, quick breathing.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-21 · 2.75초

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 빅터, 아이, 마을

```text
Camera: Handheld medium close-up, 50mm lens, climbing backward ahead of Victor, slipping now and then.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) climbs a steep snowy slope at night with a blanket-wrapped toddler in his arms and a CHILD of about five (round wind-chapped cheeks, oversized yellow knitted hat) on his back.
Action:
[00:00.0-00:02.75] He climbs, head down, breath steaming. The child on his back cries.
[00:02.75-00:04.0] He stumbles, catches himself and climbs on.
No spoken words.
SFX: a child crying, labored breathing, boots in snow.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-22 · 1.25초

만들 길이: 4초. 앞의 1.25초만 쓴다.

참조: 소남, 발전소

```text
Camera: Handheld medium close-up, 50mm lens, close and unsteady.
Scene: SONAM (wiry Himalayan man, 37, long wool underwear, unlaced boots, white hard hat covered in cartoon stickers) kneels alone on the wet floor of a tiny stone power station, holding a big iron lever down with both arms.
Action:
[00:00.0-00:00.5] He holds on, shaking with the effort.
[00:00.5-00:01.25] He turns his head toward the small dark window.
[00:01.25-00:04.0] He stares at it and does not let go.
No spoken words.
SFX: roaring water, iron humming under strain.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, lit by one swinging bare bulb, heavy moving shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-23 · 3.5초

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 빅터, 아이, 마을

```text
Camera: Handheld close-up, 85mm lens, climbing backward ahead of Victor, the shaking slowly settling. Focus finds the small hand late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) climbs a snowy slope at night. Behind his shoulder is the wet face of a CHILD of about five (round wind-chapped cheeks, oversized yellow knitted hat), riding on his back.
Action:
[00:00.0-00:01.0] The child sobs into his collar.
[00:01.0-00:01.8] A small bare hand reaches around and touches his scarred cheek.
[00:01.8-00:02.4] The crying stops. The child stares, astonished.
[00:02.4-00:04.0] Victor keeps climbing. The hand stays where it is.
No spoken words.
SFX: a child crying, then suddenly quiet; labored breathing.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-24 · 1.25초

만들 길이: 4초. 앞의 1.25초만 쓴다.

참조: 빅터, 마을

주의: 바늘이 4시 2분을 정확히 가리키는 화면은 한 번에 나오기 어렵다. 시계판은 편집에서 합성한다.

```text
Camera: Handheld extreme close-up, 100mm macro lens, almost still.
Scene: An old wristwatch with pale-green luminous hands on a scarred wrist, a dark-green wool sleeve, a child's blanket. The hands show two minutes past four.
Action:
[00:00.0-00:04.0] The second hand moves forward, tick by tick. Breath steams across the glass.
No spoken words.
SFX: the wind dies; a wristwatch ticking.
Ambient noise: near silence.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-25 · 4.75초

만들 길이: 6초. 앞의 4.75초만 쓴다.

참조: 마을, 빅터, 아이

화면 글자: [00:00.65-00:02.45] "4:03 A.M."

```text
Camera: Wide shot from behind the crowd, 35mm lens, locked off. The camera does not move at all.
Scene: Villagers with lanterns and blankets stand close together on a snowy slope at night with their backs to the camera, all facing a huge dark mountain. Among them stands a thin man in a long dark-green coat with a child on his back.
Action:
[00:00.0-00:03.0] Nobody moves. Lantern flames stand straight up.
[00:03.0-00:03.6] One deep, short cough from inside the mountain.
[00:03.6-00:06.0] A thread of snow slides off a far ridge. Heads turn a little toward the sound.
No spoken words.
SFX: total silence, then one deep, short cough from inside the mountain.
Ambient noise: near silence.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-26 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 빅터, 아이, 마을

```text
Camera: Handheld close-up, 100mm lens, off-angle past a blurred lantern, barely moving.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands on a dark snowy slope among other people, a child in a yellow knitted hat on his back and a blanket-wrapped toddler in his arms, looking up at something far away.
Action:
[00:00.0-00:00.6] He has stopped breathing.
[00:00.6-00:01.75] His eyes move from the mountain down toward the river.
[00:01.75-00:04.0] He pulls the children closer without looking at them.
No spoken words.
Ambient noise: near silence.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-27 · 3.25초

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 마을

```text
Camera: Handheld medium-wide shot, 28mm lens, staggering backward when the wind hits.
Scene: A crowd of villagers with lanterns stands close together on a dark snowy slope, looking down toward the valley, faces lit from below by the small flames, a huge dark mountain behind them.
Action:
[00:00.0-00:00.8] The flames bend all together.
[00:00.8-00:01.2] A wall of wind and powder snow hits them from behind.
[00:01.2-00:01.5] Every lantern goes out.
[00:01.5-00:04.0] People drop to their knees and cover their heads.
No spoken words.
SFX: a wall of wind, lantern flames snuffed out all at once.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-28 · 2초

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 빅터, 아이, 마을

```text
Camera: Handheld medium shot, 50mm lens, snow hitting the lens.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) kneels on a dark slope in a blast of powder snow with two small children in front of him, one in a yellow knitted hat, one wrapped in a blanket.
Action:
[00:00.0-00:00.8] He throws open his long coat.
[00:00.8-00:01.6] He closes it around both children and bends over them.
[00:01.6-00:04.0] Only his back shows, white with snow.
No spoken words.
SFX: howling wind, a heavy coat snapping shut.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-29 · 7.5초

만들 길이: 8초. 앞의 7.5초만 쓴다.

참조: 마을

```text
Camera: Extreme wide shot from high on the slope, looking down, 100mm lens, locked off. The camera does not move from beginning to end.
Scene: Far below in a dark valley three small lit windows stand in a row beside a black river, a string of prayer flags whipping in front of the one at the left end of the row.
Action:
[00:00.0-00:03.0] The three windows glow. Something pale comes down the valley toward them.
[00:03.0-00:03.4] The first window goes out.
[00:04.4-00:04.8] The second goes out.
[00:06.0-00:06.4] The one with the flags goes out last.
[00:06.4-00:08.0] Only darkness where they were.
No spoken words.
SFX: a deep roar growing under the wind.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 13-30 · 4초

검은 화면이다. 영상을 만들지 않고 편집에서 소리만 깐다.

## 14씬. 쉰여섯

### 14-01 · 8초

참조: 하다드, 마을

```text
Camera: Medium tracking shot along the line of people, 50mm lens, smooth and slow, keeping pace with the counting hand.
Scene: Gray dawn on a snowy slope. A line of exhausted villagers wrapped in blankets stands facing down the hill. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) walks along the front of the line, counting aloud, one hand on the shoulder of each person in turn.
Action:
[00:00.0-00:01.4] Haddad takes a hand off one shoulder and moves to the next.
[00:01.4-00:05.6] Three more shoulders, three numbers, slower each time.
[00:05.6-00:06.6] The hand reaches out for the next shoulder. There is no one there.
[00:06.6-00:08.0] The hand stays in the air.
Dialogue:
[00:01.4-00:05.6] HADDAD (hoarse, slower each time): "Fifty-four. Fifty-five. Fifty-six."
SFX: blankets rustling, slow footsteps in wet snow.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 14-02 · 6초

참조: 마을

```text
Camera: Extreme wide shot, 28mm lens, locked off, from across the river.
Scene: Gray morning. A wide gap of boulders, broken timber and dark mud lies along the near bank of a low, clear river. Higher up the snowy slope, other small stone houses stand untouched.
Action:
[00:00.0-00:06.0] Nothing moves but the water and a little smoke from one chimney up the slope.
No spoken words.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 14-03 · 6초

참조: 마을

```text
Camera: Close shot at ground level, 50mm lens, slow, steady push-in.
Scene: A new cast-iron wood stove is stuck upside down in deep mud, its four legs in the air. Beside it a thin curve of silver, half buried, catches the gray light.
Action:
[00:00.0-00:06.0] Water seeps through the mud. The silver glints once.
No spoken words.
SFX: water seeping through mud.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 15씬. 소남

### 15-01 · 8초

참조: 소남(안전모 벗음), 빅터, 마을

```text
Camera: Wide shot from across the river, 50mm lens, locked off.
Scene: Gray morning. SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) sits on a wet boulder at the muddy edge of a low, clear river, a white hard hat covered in cartoon stickers resting on his knees, looking at the water. Behind him there is only mud and broken timber.
Action:
[00:00.0-00:05.0] VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), his coat hem heavy with mud, walks up from behind.
[00:05.0-00:06.0] He stops beside the boulder, an arm's length away.
[00:06.0-00:08.0] Neither of them speaks.
No spoken words.
SFX: slow footsteps in mud, then nothing.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-02 · 4초

참조: 소남(안전모 벗음)

```text
Camera: Extreme close-up, 100mm macro lens, locked off.
Scene: A scuffed white hard hat covered in cartoon stickers, one of them a smiling yellow duck. A mud-stained fingernail rests at the edge of the duck.
Action:
[00:00.0-00:04.0] The fingernail scratches slowly at the edge of the sticker. A corner lifts.
No spoken words.
SFX: a fingernail scratching vinyl.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-03 · 8초

참조: 빅터

```text
Camera: Medium close-up, 85mm lens, locked off, from the water's edge, the wrecked bank out of focus behind Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at the river's edge with his arms at his sides, like a man giving a report he has rehearsed. Behind him, out of focus, lie mud, boulders and broken timber.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:00.8] He looks at the water.
[00:00.8-00:04.0] He reports when the light came on.
[00:04.9-00:07.2] He reports when he woke, just as evenly.
[00:07.2-00:08.0] He has not once looked at the person beside him.
Dialogue:
[00:00.8-00:04.0] VICTOR (even, exact): "The light came on at six minutes past three."
[00:04.9-00:07.2] VICTOR (even, exact): "I woke at three forty-seven."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-04 · 6초

참조: 소남(안전모 벗음), 빅터

```text
Camera: Over-the-shoulder shot past the seated man's back, 50mm lens, locked off.
Scene: Past the hunched shoulder of a man in a mustard-yellow padded jacket, VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at the edge of a river, one scarred hand hanging against his long coat.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.8-00:01.9] He speaks evenly.
[00:01.9-00:03.0] The fingers against the coat begin to tremble.
[00:03.0-00:04.6] He gives the number.
[00:04.6-00:06.0] The hand does not stop trembling.
Dialogue:
[00:00.8-00:01.9] VICTOR (not sparing himself): "I was asleep."
[00:03.0-00:04.6] VICTOR (not sparing himself): "Forty-one minutes."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-05 · 8초

참조: 빅터

```text
Camera: Close-up, 85mm lens, very slow, steady push-in.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) in overcast light, the wrecked bank blurred behind him.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:00.5] He draws a breath.
[00:00.5-00:03.9] He forces out the first sentence, level.
[00:04.7-00:07.5] He says the last one. His voice wavers.
[00:07.5-00:08.0] He shuts his mouth hard.
Dialogue:
[00:00.5-00:03.9] VICTOR (even): "You wanted to put up a bell. I said no."
[00:04.7-00:07.5] VICTOR (voice wavering): "Because I cannot bear the sound of alarms."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-06 · 6초

참조: 빅터, 소남(안전모 벗음), 마을

```text
Camera: Medium-wide shot from behind both men, 35mm lens, locked off.
Scene: Seen from behind: a man in a mustard-yellow padded jacket sitting on a boulder and a thin man in a long dark-green coat standing beside him, both facing a low, clear, ordinary river.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:06.0] Nothing moves but the water. The seated man does not turn his head.
No spoken words.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-07 · 8초

참조: 소남(안전모 벗음)

```text
Camera: Close-up in profile, 85mm lens, locked off, a dark-green coat out of focus beyond Sonam.
Scene: SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket), eyes swollen, sits looking at a river.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:01.6] His fingernail stops scratching.
[00:01.6-00:02.9] He speaks gently, almost to himself.
[00:02.9-00:04.6] He goes on looking at the water.
[00:04.6-00:06.4] He speaks again. There is no anger in his face, only tiredness.
[00:06.4-00:08.0] He nods once to himself.
Dialogue:
[00:01.6-00:02.9] SONAM (soft, understanding): "You were asleep."
[00:04.6-00:06.4] SONAM (kind): "People have to sleep."
SFX: a fingernail scratching vinyl, then stopping.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-08 · 4초

참조: 빅터

```text
Camera: Close-up, 85mm lens, locked off.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands rigid, shoulders raised, jaw set, like a man braced for a blow.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:01.5] The blow does not come. His jaw loosens.
[00:01.5-00:02.2] His unscarred left eye blinks once.
[00:02.2-00:04.0] His lips part. His eyes find nowhere to rest.
No spoken words.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-09 · 8초

참조: 빅터, 소남(안전모 벗음)

```text
Camera: Medium two-shot from the front, 50mm lens, locked off, an arm's length of empty air between the two men.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands and SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) sits beside him on a boulder with a stickered white hard hat on his knees. Both face the camera and look at the river below it.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:01.0-00:02.0] Victor speaks first, careful.
[00:02.0-00:03.2] Silence. Neither looks at the other.
[00:03.2-00:04.4] Sonam corrects him, quietly.
[00:04.4-00:05.8] Victor lowers his head.
[00:05.8-00:06.8] He answers, ashamed.
Dialogue:
[00:01.0-00:02.0] VICTOR (careful): "Engineer."
[00:03.2-00:04.4] SONAM (quiet): "It's Sonam."
[00:05.8-00:06.8] VICTOR (ashamed): "I know."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-10 · 8초

참조: 소남(안전모 벗음)

```text
Camera: Medium close-up, 85mm lens, locked off, focus shifting from Sonam's face to his fingertip.
Scene: SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) sits by a river, a stickered white hard hat on his knees, a fingernail under the edge of a smiling yellow duck.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:00.8] He peels the duck sticker loose.
[00:00.8-00:03.2] He speaks while he presses it onto his own fingertip.
[00:03.2-00:04.0] He lifts the finger. Focus follows it.
[00:04.0-00:06.4] He speaks to the duck.
[00:06.4-00:08.0] The duck smiles on his fingertip.
Dialogue:
[00:00.8-00:03.2] SONAM (without reproach): "Four months you've called me that."
[00:04.0-00:06.4] SONAM (without reproach): "I thought you'd forgotten my name."
SFX: a sticker peeling loose.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-11 · 8초

참조: 소남(안전모 벗음)

```text
Camera: Close-up, 85mm lens, locked off.
Scene: SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) holds up one finger with a tiny smiling yellow duck sticker on its tip and talks to it.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.6-00:02.9] He begins, fond.
[00:03.3-00:05.0] He adds a detail. The ghost of a grin comes.
[00:05.4-00:07.6] He almost laughs.
[00:07.6-00:08.0] The grin goes.
Dialogue:
[00:00.6-00:02.9] SONAM (fond): "My mother hated the yak joke."
[00:03.3-00:05.0] SONAM (fond): "The one at the border."
[00:05.4-00:07.6] SONAM (almost laughing): "She'd say the ending first."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-12 · 8초

참조: 소남(안전모 벗음)

```text
Camera: Close-up, 85mm lens, very slow, steady push-in.
Scene: SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) looks at a river in gray light.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.6-00:03.6] He explains.
[00:03.6-00:05.3] A long, unsteady breath in. He tries to smile at the water, and fails.
[00:05.3-00:07.5] He says the rest. His voice breaks a little.
[00:07.5-00:08.0] He looks down.
Dialogue:
[00:00.6-00:03.6] SONAM (explaining): "So I only told it when she wasn't there."
[00:05.3-00:07.5] SONAM (breaking a little): "Now I can tell it anywhere."
SFX: a long, unsteady breath in.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-13 · 8초

참조: 빅터, 소남(안전모 벗음)

```text
Camera: Low medium two-shot from the front, 50mm lens, slow, steady push-in.
Scene: SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) sits on a boulder at the muddy edge of a river. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands beside him.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:02.0] Victor lowers himself into the wet mud beside the boulder. Now the seated man is a head taller than he is.
[00:02.0-00:05.2] For a long time they only look at the river.
[00:05.2-00:06.1] Victor says one word, carefully, as if for the first time.
[00:06.7-00:07.6] Sonam answers, barely moving his lips.
Dialogue:
[00:05.2-00:06.1] VICTOR (careful, for the first time): "Sonam."
[00:06.7-00:07.6] SONAM (barely audible): "Yes."
SFX: cloth settling into wet mud.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 15-14 · 8초

참조: 빅터, 소남(안전모 벗음)

```text
Camera: Medium two-shot in three-quarter profile, 85mm lens, locked off.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits in the mud beside a boulder. SONAM (wiry Himalayan man, 37, bare-headed, black hair flattened with mud, mustard-yellow padded jacket) sits on the boulder, looking at the river.
Setting: the muddy edge of a low, clear mountain river on a gray overcast morning, boulders and broken timber, snow on the far bank.
Action:
[00:00.0-00:01.0] Victor looks up at Sonam.
[00:01.0-00:03.6] He asks, formal and gentle.
[00:03.6-00:06.0] Sonam slowly turns his head and looks at him for the first time.
[00:06.0-00:08.0] His eyes fill. He does not answer yet.
Dialogue:
[00:01.0-00:03.6] VICTOR (formal, gentle): "Please tell me your mother's name."
SFX: the river slowly growing louder.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 16씬. 일곱 이름

### 16-01 · 6초

참조: 공책

```text
Camera: Extreme close-up, 100mm macro lens, locked off.
Scene: The last page of an old cloth-bound notebook by lamplight. A handwritten figure 3 is alone in focus. A scarred hand rests at the edge of the page.
Action:
[00:00.0-00:01.2] A page is turned and settles flat.
[00:01.2-00:06.0] The hand does not move.
No spoken words.
SFX: one page turning.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 16-02 · 8초

참조: 빅터, 공책

화면 속 글자: [00:03.0-00:05.6] "JANUARY 9"

```text
Camera: Close shot over Victor's shoulder, 85mm lens, locked off.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) bends over an open notebook in a small pool of lamplight, a blue pen in his hand. The right-hand page is blank.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, heaps of printed paper in the shadows.
Action:
[00:00.0-00:01.0] The pen comes down at the top of the blank page.
[00:01.0-00:03.0] He writes a date.
[00:03.0-00:08.0] He stops and looks at what he has written.
No spoken words.
SFX: pen nib on old paper.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 16-03 · 8초

참조: 공책

화면 속 글자: [00:01.4-00:04.4] "PEMA DORJI"

```text
Camera: Extreme close-up, 100mm macro lens, slow, steady slide down the page.
Scene: A blue pen in a scarred hand writes on a notebook page by lamplight.
Action:
[00:00.0-00:01.4] It writes one short name on the first line and stops.
[00:01.4-00:04.4] The name can be read. The pen does not move.
[00:04.4-00:08.0] It goes to the next line, and the next, until seven lines fill the page. The upper lines fall out of focus as the camera moves down.
No spoken words.
SFX: pen nib writing, pausing, writing again.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 17씬. 지팡이

### 17-01 · 6초

참조: 하다드, 책상, 전구와 종

```text
Camera: Handheld low medium shot, 28mm lens, from the paper, the big dark lamp looming in the upper part of the frame.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a plank desk, furious. A big unlit railway signal lamp hangs above the desk.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.8] Haddad stabs a finger up at the lamp.
[00:00.8-00:02.0] Haddad shouts.
[00:02.0-00:02.6] The shout echoes off the steel.
[00:02.6-00:04.6] Haddad shouts again, the arm still up.
[00:04.6-00:06.0] The arm drops. Paper scatters underfoot.
Dialogue:
[00:00.8-00:02.0] HADDAD (furious): "Hang a bell!"
[00:02.6-00:04.6] HADDAD (furious): "That's all you have to do!"
SFX: paper scattering underfoot.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-02 · 8초

참조: 빅터, 책상

```text
Camera: Handheld medium shot, 50mm lens, over the lamp flame blurred at the bottom of the frame. The camera rises with the sheet of paper, a little late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands knee-deep in printed paper behind a plank desk. Out of focus behind him an old printer keeps pushing out more.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.8] He picks a single sheet out of the paper around him.
[00:00.8-00:02.8] He holds it up and explains, patient.
[00:03.5-00:07.4] He goes on, eyes on the sheet.
[00:07.4-00:08.0] Behind him the next sheet drops.
Dialogue:
[00:00.8-00:02.8] VICTOR (patient): "A bell rings for one thing."
[00:03.5-00:07.4] VICTOR (patient): "Zero sees ten thousand a night. I read one of them."
SFX: printer clattering without pause.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-03 · 8초

참조: 빅터, 책상

```text
Camera: Handheld medium close-up, 85mm lens, slowly closing in.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in a sea of printed paper and looks down over it as if it were a crowd of people.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.6] His eyes move from sheet to sheet.
[00:00.6-00:04.6] He speaks, level.
[00:05.1-00:07.6] He speaks again, just as level.
[00:07.6-00:08.0] He still has not looked up.
Dialogue:
[00:00.6-00:04.6] VICTOR (level): "The other nine thousand, nine hundred and ninety-nine have people in them."
[00:05.1-00:07.6] VICTOR (level): "They die because I read too slowly."
SFX: printer clattering.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-04 · 8초

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 50mm lens, giving ground as Haddad comes closer.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper, an unlit cigarette between two nicotine-stained fingers.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.6] Haddad takes a step forward through the paper.
[00:00.6-00:04.4] Haddad counts on the fingers of the same hand, sharp.
[00:04.4-00:05.1] The hand opens.
[00:05.1-00:07.4] Haddad speaks more softly.
Dialogue:
[00:00.6-00:04.4] HADDAD (sharp): "The lake killed them. War does it. Hunger does it."
[00:05.1-00:07.4] HADDAD (softer): "Not you, reading slowly."
SFX: paper crumpling underfoot.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-05 · 6초

참조: 빅터, 책상

```text
Camera: Handheld close-up, 85mm lens, almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands completely still, looking at the person across the desk.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.4] The printer behind him stops.
[00:01.4-00:04.4] He answers as if stating a law of physics.
[00:04.4-00:06.0] He does not even shake his head.
Dialogue:
[00:01.4-00:04.4] VICTOR (certain): "If I could have stopped it, I killed them."
SFX: an old printer clattering, then stopping.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-06 · 8초

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from across the desk. The camera drops to the lighter and comes back up when it does not light anything.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands in front of a desk, an unlit cigarette between the lips, a lighter in one hand.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.8] Haddad strikes the lighter.
[00:00.8-00:04.5] Haddad speaks over the small flame, dry and tired.
[00:04.5-00:06.0] Haddad looks at the flame and thinks better of it.
[00:06.0-00:06.4] The lid clicks shut.
[00:06.4-00:08.0] Haddad takes the cigarette out of the mouth.
Dialogue:
[00:00.8-00:04.5] HADDAD (dry, tired): "If every doctor thought like that, the hospitals would be empty."
SFX: lighter striking, then its lid clicking shut.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-07 · 6초

참조: 하다드, 빅터, 책상

```text
Camera: Handheld medium two-shot in profile, 50mm lens, from the side, a big unlit railway signal lamp hanging between the two at the top of the frame.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) face each other across a plank desk in a sea of printed paper.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.6] Haddad taps one temple with two fingers.
[00:00.6-00:05.0] Haddad asks, incredulous.
[00:05.0-00:06.0] Behind them an old printer starts up. Victor does not deny it.
Dialogue:
[00:00.6-00:05.0] HADDAD (incredulous): "So I'm to open a healthy head and plug it into a machine."
SFX: an old printer starting up.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-08 · 8초

참조: 빅터, 책상

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. When Victor leans in, the camera gives him room half a beat late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands behind a plank desk, something close to hope in his unscarred left eye. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.5] He leans forward over the desk.
[00:00.5-00:03.3] He speaks with contained urgency.
[00:03.7-00:05.0] He reasons it out.
[00:05.3-00:07.6] He presses the point, one hand open.
[00:07.6-00:08.0] He waits.
Dialogue:
[00:00.5-00:03.3] VICTOR (contained urgency): "I would not read. I would simply know."
[00:03.7-00:05.0] VICTOR (reasoning): "It already exists."
[00:05.3-00:07.6] VICTOR (reasoning): "Paralyzed people write with it."
SFX: printer in short bursts.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-09 · 8초

참조: 하다드, 책상

```text
Camera: Handheld close-up, 85mm lens, off-angle from across the desk. The camera holds its ground.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands in lamplight and does not give an inch.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.6-00:03.4] Haddad speaks, firm.
[00:03.4-00:04.2] A pause.
[00:04.2-00:07.4] Haddad speaks slowly, so that every word lands.
[00:07.4-00:08.0] Haddad does not blink.
Dialogue:
[00:00.6-00:03.4] HADDAD (firm): "That's a crutch, for people who need one."
[00:04.2-00:07.4] HADDAD (slow, absolute): "No doctor nails a crutch to a healthy leg."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-10 · 6초

참조: 하다드, 빅터, 책상

```text
Camera: Handheld tight two-shot in profile, 85mm lens. The camera is almost still.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) lean toward each other over a plank desk, their profiles edged with lamplight.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.2] Haddad looks him straight in the eye.
[00:01.2-00:02.4] Haddad asks as if ticking a box.
[00:02.8-00:03.7] Victor answers at once, too fast.
[00:03.7-00:06.0] Haddad goes on looking at him.
Dialogue:
[00:01.2-00:02.4] HADDAD (routine, matter-of-fact): "Are you afraid?"
[00:02.8-00:03.7] VICTOR (too fast): "No."
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-11 · 8초

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 50mm lens. Haddad turns to leave before the camera is ready, and it catches up in time for the last sentence.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands in front of a desk, holding an unlit cigarette and a worn silver cigarette case.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.2] Haddad puts the cigarette back into the case and snaps it shut.
[00:01.4-00:03.0] Haddad speaks, flat.
[00:03.0-00:03.8] Haddad turns away and takes two steps through the paper.
[00:04.0-00:07.2] Haddad stops and speaks over one shoulder.
[00:07.2-00:08.0] Haddad walks out of the frame.
Dialogue:
[00:01.4-00:03.0] HADDAD (flat): "Then I won't do it."
[00:04.0-00:07.2] HADDAD (over the shoulder): "Nobody who isn't afraid gets on my table."
SFX: silver cigarette case snapping shut.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-12 · 6초

참조: 빅터, 골짜기와 창고

```text
Camera: Wide shot from inside the dark warehouse looking out, 35mm lens, locked off.
Scene: From inside a dark warehouse: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in silhouette in the bright open doorway with his back to the camera. Outside, a small figure in a quilted vest walks away across the snow.
Action:
[00:00.0-00:03.5] The small figure gets smaller.
[00:03.5-00:04.3] Victor turns around.
[00:04.3-00:06.0] He comes back into the dark, toward the paper.
No spoken words.
SFX: footsteps fading in snow, a printer somewhere behind.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 18씬. 사백만 대 일

### 18-01 · 8초

참조: 빅터, 책상

화면 글자: [00:00.8-00:02.8] "FIVE DAYS LATER"

```text
Camera: Locked-off wide shot, 35mm lens, time-lapse.
Scene: Time-lapse: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits thigh-deep in printed paper at a plank desk under a big unlit signal lamp, hollow-eyed, reading.
Action:
[00:00.0-00:08.0] He turns page after page while daylight and lamplight sweep across the steel walls around him. The paper creeps a little higher.
No spoken words.
SFX: printer and pages turning, compressed together.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-02 · 8초

참조: 빅터, 책상

화면 속 글자: [00:01.2-00:06.0] "DECEMBER 2 / APARTMENT COLLAPSE. HARBOR CITY."

```text
Camera: Close-up on the page over Victor's shoulder, 85mm lens, slow, steady push-in.
Scene: The two scarred hands of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) hold a slightly crumpled sheet of paper in lamplight, with a few short printed lines in the middle. A thumb covers the bottom of the page.
Action:
[00:00.0-00:01.2] He lifts the sheet out of the heap into the light.
[00:01.2-00:06.0] He holds it still and reads.
[00:06.0-00:08.0] The thumb does not move.
No spoken words.
SFX: paper lifted from a heap.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-03 · 6초

참조: 빅터, 책상

```text
Camera: Medium shot, 50mm lens, slow, steady push-in.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands before a large world map pinned to a steel wall, his back half turned to the camera, a page in one hand.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:03.5] One scarred finger searches along a coastline.
[00:03.5-00:06.0] It stops on a small port and stays there.
No spoken words.
SFX: a fingertip sliding over paper.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-04 · 6초

참조: 빅터, 책상

```text
Camera: Close-up, 85mm lens, steady, tilting from the page up to Victor's face.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a plank desk with a printed page flat in front of him, one finger under its last line.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:01.6] He reads the last line.
[00:01.6-00:02.2] He turns the page face down and presses his palm on it, as if to hold it shut.
[00:02.2-00:03.0] The shot rises to his face.
[00:03.2-00:05.2] He speaks, hollow.
[00:05.2-00:06.0] The palm stays where it is.
Dialogue:
[00:03.2-00:05.2] VICTOR (hollow): "It fell a month ago."
SFX: a sheet of paper pressed flat on wood.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-05 · 8초

참조: 빅터, 책상

```text
Camera: Handheld medium close-up, 85mm lens, low, off-angle, waiting for Victor to raise his head.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a plank desk, head bowed, one palm on a face-down page.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:01.0] The printer stops.
[00:01.0-00:02.0] He calls a name without raising his head.
[00:02.0-00:03.2] A loudspeaker crackles awake somewhere above him.
[00:03.2-00:07.0] He asks, measuring each half.
[00:07.0-00:08.0] He waits.
Dialogue:
[00:01.0-00:02.0] VICTOR (tired): "Cynthia."
[00:03.2-00:07.0] VICTOR (measuring): "The speed Zero speaks. The speed I hear."
SFX: an old printer clattering, then stopping; a loudspeaker crackling awake.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-06 · 4초

참조: 책상

따로 녹음: 신시아 [00:00.9-00:02.8] "Four million to one."

```text
Camera: Close-up, 85mm lens, low angle, locked off.
Scene: An old gray horn loudspeaker bolted under a steel beam in the dark, lit from below by a single oil lamp far away.
Action:
[00:00.0-00:00.9] A faint crackle.
[00:00.9-00:02.8] The voice speaks. Nothing moves.
[00:02.8-00:04.0] Silence.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-07 · 6초

참조: 빅터, 책상

따로 녹음: 신시아 [00:03.4-00:04.7] "One to one."

```text
Camera: Handheld close-up, 85mm lens, tilting up with Victor's head, a moment behind it.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a desk with his head bowed, lamplight on one side of his face.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:00.8] He raises his head slowly toward the voice above him.
[00:00.8-00:02.2] He asks, low.
[00:02.2-00:03.4] Silence. A crackle.
[00:03.4-00:04.7] He listens to the answer.
[00:04.7-00:06.0] His lips part.
Dialogue:
[00:00.8-00:02.2] VICTOR (low): "And if we connect?"
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-08 · 8초

참조: 책상, 빅터

따로 녹음: 신시아 [00:01.0-00:02.2] "One warning."

따로 녹음: 신시아 [00:03.0-00:06.7] "After connection, cannot tell where you end."

```text
Camera: High wide shot from the steel beam, 28mm lens, locked off, the dark edge of an old loudspeaker in the corner of the frame.
Scene: From high on a steel beam, past the dark rim of an old loudspeaker: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits small and alone at a lamplit desk in a sea of paper far below, looking up.
Action:
[00:00.0-00:01.0] A crackle.
[00:01.0-00:02.2] The voice speaks.
[00:03.0-00:06.7] It speaks again. He does not move.
[00:06.7-00:08.0] Far below, he goes on looking up.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-09 · 6초

참조: 빅터, 책상

따로 녹음: 신시아 [00:03.1-00:04.5] "Neither can I."

```text
Camera: Handheld close-up, 85mm lens, off-angle, leaning in a little as Victor does.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits in lamplight, frowning up at something above him.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:00.8] He is not sure he has understood.
[00:00.8-00:01.9] He asks.
[00:01.9-00:03.1] He leans forward.
[00:03.1-00:04.5] He hears the answer.
[00:04.5-00:06.0] His face goes still.
Dialogue:
[00:00.8-00:01.9] VICTOR (a question): "I cannot?"
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-10 · 8초

참조: 빅터

따로 녹음: 신시아 [00:00.8-00:02.2] "Can tell now."

따로 녹음: 신시아 [00:03.2-00:05.8] "The one speaking now is you."

```text
Camera: Handheld extreme close-up on Victor's left eye, 100mm lens, barely moving.
Scene: The unscarred skin around the left eye of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), wet with lamplight.
Action:
[00:00.0-00:00.8] He listens.
[00:00.8-00:02.2] The voice speaks. The eye does not blink.
[00:03.2-00:05.8] The voice speaks again. The pupil widens a little.
[00:05.8-00:08.0] He closes the eye, and opens it.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-11 · 8초

참조: 책상

따로 녹음: 신시아 [00:00.8-00:03.6] "After connection, can still say stop."

따로 녹음: 신시아 [00:04.6-00:06.7] "Will not know to whom."

```text
Camera: Close-up on the loudspeaker, 85mm lens, very slow, steady push-in into the dark cone.
Scene: The frost-rimmed cone of an old gray horn loudspeaker, lit by a weak lamp from below.
Action:
[00:00.0-00:00.8] The camera creeps toward its black center.
[00:00.8-00:03.6] The voice speaks.
[00:04.6-00:06.7] It speaks once more.
[00:06.7-00:08.0] A click. Silence.
No spoken words. Nobody on screen moves their lips.
SFX: speaker crackle, then a click as it goes silent.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-12 · 6초

참조: 빅터, 창고 통로(켜짐)

```text
Camera: Handheld medium-wide shot, 35mm lens. The rattle makes the camera look at the wall first and at Victor afterward.
Scene: A dark steel warehouse at night, wind shaking the corrugated wall. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a lamplit plank desk in thigh-deep paper. A yak sleeps on the bare floor near the desk.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:01.0] The wall rattles. The lamp flame leans over.
[00:01.0-00:02.6] The sleeping yak mumbles and twitches one ear.
[00:02.6-00:04.0] Victor turns his head toward the dark end of the aisle.
[00:04.0-00:06.0] He stares into it.
No spoken words.
SFX: corrugated steel rattling, a yak mumbling in its sleep.
Ambient noise: night wind outside, cooling fans low.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-13 · 8초

주의: 외투 속 아이의 얼굴은 나오지 않아야 한다.

```text
Camera: Slow, steady crane shot, 28mm lens, rising from the foot of the rock, over its top, to the far slope.
Scene: A blizzard at night on a mountain pass. At the foot of a boulder a man in shirtsleeves and a waistcoat lies on the windward side, his arms around a small bundle wrapped in a long dark-green coat. The face of the child inside is not visible.
Action:
[00:00.0-00:02.5] Snow streams over the man. He does not move.
[00:02.5-00:06.0] The camera rises up the face of the boulder and over its top.
[00:06.0-00:08.0] On the other side of the pass, far below, one tiny lantern is already climbing toward them.
No spoken words.
SFX: blizzard roaring over rock; at the very end a faint, distant mule bell.
Ambient noise: howling snowstorm.
Style: photorealistic memory fragment, soft faded 16mm film grain, very shallow focus, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-14 · 6초

참조: 빅터

```text
Camera: Close-up, 85mm lens, steady, tilting from Victor's sleeve up to his face.
Scene: A scarred thumb rests on a seam of bright-blue stitches on the dark-green wool sleeve of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), a needle still parked in the unfinished end.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:01.6] The thumb moves along the stitches to the needle and stops.
[00:01.6-00:02.4] The shot rises to his face.
[00:02.4-00:04.8] He speaks to someone who is not there, barely audible.
[00:04.8-00:06.0] The wind drops. The lamp flame stops leaning and stands up straight.
Dialogue:
[00:02.4-00:04.8] VICTOR (barely audible): "We could have shared the coat."
SFX: the wind drops.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 19씬. 이제야 맞았네

### 19-01 · 6초

참조: 빅터, 마을

화면 글자: [00:00.6-00:02.4] "THE NEXT DAY"

```text
Camera: Wide shot, 50mm lens, slow, steady pan following Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) walks alone down a snowy path above a stone village. Beyond him, far below beside the river, there is a wide gap of boulders and frozen mud where houses used to stand.
Action:
[00:00.0-00:06.0] He does not slow down, but he looks at the gap the whole way.
No spoken words.
SFX: lone footsteps in snow.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 19-02 · 8초

참조: 하다드, 아이, 빅터, 진료소

```text
Camera: Medium-wide shot, 35mm lens, locked off.
Scene: A small whitewashed stone clinic by day. a CHILD of about five (round wind-chapped cheeks, oversized yellow knitted hat) sits on the end of a long wooden table. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands beside the table, back to the open door, peering into the child's ear through an otoscope.
Action:
[00:00.0-00:01.0] Haddad looks into the ear. The doorway is empty.
[00:01.0-00:02.4] A gust of wind. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) steps into the doorway with snow on his shoulders.
[00:03.2-00:04.5] He speaks, out of breath.
[00:05.6-00:06.6] Haddad answers without turning around.
[00:06.6-00:08.0] Haddad goes on looking into the ear.
Dialogue:
[00:03.2-00:04.5] VICTOR (out of breath, plain): "I am afraid."
[00:05.6-00:06.6] HADDAD (not turning around): "Of what?"
SFX: a door opening, a gust of wind cut off.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 19-03 · 8초

참조: 하다드, 빅터, 진료소

```text
Camera: Medium shot, 50mm lens, locked off, Haddad in focus in front, Victor soft in the doorway.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) looks through an otoscope into the ear of a child in an oversized yellow knitted hat, back to the open door. In soft focus behind them VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the doorway.
Setting: a one-room whitewashed stone clinic by day, a long wooden table, a glass-fronted medicine cabinet, snow outside the open door.
Action:
[00:00.9-00:03.1] Victor speaks, honest.
[00:03.1-00:04.3] Haddad does not look up.
[00:04.3-00:06.9] Haddad answers, matter-of-fact, still looking into the ear.
[00:06.9-00:08.0] Victor lowers his eyes.
Dialogue:
[00:00.9-00:03.1] VICTOR (honest): "That I will be late again."
[00:04.3-00:06.9] HADDAD (matter-of-fact): "That isn't fear. That's grief."
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 19-04 · 8초

참조: 아이, 빅터, 진료소

```text
Camera: Over-the-shoulder shot from the doorway, 50mm lens, very slow, steady push-in.
Scene: Past the shoulder of a thin man in a long dark-green coat: a CHILD of about five (round wind-chapped cheeks, oversized yellow knitted hat) sits on the end of a wooden table, small boots dangling. Beside the child stands a gray-haired woman, seen from behind.
Setting: a one-room whitewashed stone clinic by day, a long wooden table, a glass-fronted medicine cabinet, snow outside the open door.
Action:
[00:00.0-00:02.0] The child looks at the floor.
[00:02.0-00:03.5] The child turns and looks up at the man in the doorway.
[00:03.5-00:08.0] A calm, open, curious look. The child is not afraid at all.
No spoken words.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 19-05 · 8초

참조: 빅터, 진료소

```text
Camera: Close-up, 85mm lens, locked off.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), framed by an open doorway and the snow behind him, looks at someone small in the room.
Setting: a one-room whitewashed stone clinic by day, a long wooden table, a glass-fronted medicine cabinet, snow outside the open door.
Action:
[00:00.0-00:02.2] He looks for the true answer.
[00:02.2-00:06.8] He finds it and says it.
[00:06.8-00:08.0] He does not look away.
Dialogue:
[00:02.2-00:06.8] VICTOR (naked honesty): "I am afraid I will wake up, and it will not be me."
SFX: the wind outside dropping away.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 19-06 · 8초

참조: 하다드, 진료소

```text
Camera: Close-up, 85mm lens, slow, steady push-in.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands beside a table, an otoscope in one hand, face turned away from the camera.
Setting: a one-room whitewashed stone clinic by day, a long wooden table, a glass-fronted medicine cabinet, snow outside the open door.
Action:
[00:00.0-00:01.2] Haddad lowers the otoscope and sets it down on the wood.
[00:01.2-00:03.0] Haddad slowly turns to the man in the doorway for the first time.
[00:03.2-00:05.9] Haddad speaks quietly. There is no triumph in that face, only sorrow and respect.
[00:05.9-00:08.0] Haddad holds his eyes.
Dialogue:
[00:03.2-00:05.9] HADDAD (quiet, not glad): "There. Now you've got it right."
SFX: an otoscope set down on wood.
Ambient noise: a quiet stone room, near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 20씬. 라면 상자 뚜껑

### 20-01 · 8초

참조: 빅터, 하다드, 보리스, 소남, 규칙 뚜껑, 난롯가

```text
Camera: Handheld medium-wide shot, 35mm lens, from across the table, slowly closing in, as if the camera were a fifth person squeezed in around the lamp.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) writes on the torn-off cardboard lid of a ramen box with a blue pen whose cap is covered in tooth marks. A huge bearded man in sheepskin, a man in a mustard-yellow jacket and a gray-haired woman sit close around the lamp and watch the pen.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:01.4] The pen scratches out a number.
[00:01.4-00:04.8] He reads aloud as he writes.
[00:04.8-00:08.0] The other three lean in to see. The bearded man moves his lips as he reads.
Dialogue:
[00:01.4-00:04.8] VICTOR (reading as he writes): "One. If Cynthia says stop, we stop."
SFX: a pen scratching on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-02 · 6초

참조: 하다드, 난롯가

```text
Camera: Handheld close-up, 85mm lens, off-angle past the flame of the lamp, blurred on one side of the frame.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits with folded arms and watches someone off-screen write.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:00.8] Haddad follows the pen.
[00:00.8-00:03.9] Haddad listens.
[00:03.9-00:04.6] One short nod.
[00:04.6-00:06.0] Haddad's eyes stay on the pen.
Dialogue:
[00:00.8-00:03.9] VICTOR (off-screen, reading as he writes): "Two. We stop first, and argue after."
SFX: a pen scratching on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-03 · 6초

참조: 규칙 뚜껑

```text
Camera: Extreme close-up on the pen tip, 100mm macro lens, locked off.
Scene: The tip of a blue pen in a scarred hand on brown cardboard, at the end of a short handwritten line. Two finished lines above it; an empty line below.
Action:
[00:00.0-00:02.8] It writes the last word.
[00:02.8-00:03.2] It sets down a firm full stop.
[00:03.2-00:04.4] It moves to the beginning of the empty line below.
[00:04.4-00:06.0] It waits there.
Dialogue:
[00:00.8-00:02.8] VICTOR (off-screen, reading as he writes): "Three. No exceptions."
SFX: pen on cardboard, one firm tap.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-04 · 6초

참조: 빅터, 규칙 뚜껑

```text
Camera: Close-up on Victor's face, 85mm lens, steady, then a slow tilt and rack focus down to the pen.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a low table by lamplight. He has stopped writing. The tip of his blue pen rests on the empty fourth line of a cardboard lid.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:02.5] He knows what comes next. He does not write it.
[00:02.5-00:03.8] The shot goes down to the pen.
[00:03.8-00:06.0] A small dot of ink slowly spreads around the tip.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-05 · 6초

따로 녹음: 벤 [00:01.2-00:04.4] "Four. If it's just the bulb, everybody laughs."

```text
Camera: Handheld close-up over the table, 50mm lens.
Scene: A corner booth in a warm pizza shop, winter outside the window. On the table lies the torn-off lid of a pizza box with three handwritten lines. A neat hand holds a blue pen over it. Across the table a thick hand holds a slice of pizza. Faces stay out of frame.
Action:
[00:00.0-00:01.2] The neat hand waits. The thick hand points with the slice.
[00:01.2-00:04.4] The thick hand waves in the air, dictating, and the neat hand writes the fourth line.
[00:04.4-00:06.0] The thick hand slaps the table. Three young men laugh.
No spoken words. Nobody on screen moves their lips.
SFX: pen on cardboard, three young men laughing.
Ambient noise: pizza-shop chatter, a radio.
Style: photorealistic memory fragment, soft faded 16mm film grain, very shallow focus, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-06 · 4초

참조: 규칙 뚜껑

```text
Camera: Extreme close-up, 100mm macro lens, locked off.
Scene: The tip of a blue pen rests on an empty line of brown cardboard.
Action:
[00:00.0-00:01.0] It does not move.
[00:01.0-00:01.6] It lifts away, leaving a single small blue dot.
[00:01.6-00:04.0] The line stays empty.
No spoken words.
SFX: the faint tick of a pen lifting.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-07 · 8초

참조: 규칙 뚜껑, 난롯가

```text
Camera: Top-down shot of the table, 35mm lens, locked off.
Scene: Top-down view of a cardboard lid with three handwritten lines on a wooden table in lamplight, a blue pen lying across it.
Action:
[00:00.0-00:02.4] A scarred hand signs neatly.
[00:02.4-00:04.4] A lean hand with nicotine-stained fingers signs fast.
[00:04.4-00:08.0] A huge hand draws one short slanted notch mark with great care instead of a name.
No spoken words.
SFX: three signatures, three rhythms of pen on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-08 · 8초

참조: 소남, 규칙 뚜껑, 난롯가

```text
Camera: Handheld medium close-up, 50mm lens, tilting from the thumbprint up to Sonam's grin a moment late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), his hands black with turbine grease, sits at a low table and signs a cardboard lid.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:02.2] He signs, the tip of his tongue between his teeth.
[00:02.2-00:03.4] He lifts his hand and finds a perfect black thumbprint beside his name. He clicks his tongue.
[00:04.0-00:06.3] He looks up at the others with an apologetic grin and speaks.
[00:06.3-00:08.0] Nobody answers. The grin stays a moment too long.
Dialogue:
[00:04.0-00:06.3] SONAM (sheepish): "Oops. Thumbprint and all."
SFX: a pen scribbling, a click of the tongue.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-09 · 4초

따로 녹음: 벤 [00:00.6-00:03.3] "Thumbprint and all. That makes it law."

```text
Camera: Handheld extreme close-up, 100mm macro lens.
Scene: A thick thumb smeared with tomato sauce presses down on the torn lid of a pizza box beside a scrawled signature. Warm light.
Action:
[00:00.0-00:00.6] The thumb lifts off, leaving a red print.
[00:00.6-00:03.3] It taps the print twice, delighted.
[00:03.3-00:04.0] A burst of young laughter.
No spoken words. Nobody on screen moves their lips.
SFX: a burst of young laughter.
Ambient noise: pizza-shop chatter.
Style: photorealistic memory fragment, soft faded 16mm film grain, very shallow focus, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-10 · 8초

참조: 빅터, 규칙 뚜껑, 난롯가, 보리스, 소남, 하다드

```text
Camera: Handheld medium-wide shot, 35mm lens, across the table. When Victor stands up the camera stays on his empty stool a moment, then looks for him.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a low table with HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), staring without moving at a black thumbprint on a torn-off cardboard lid.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:02.4] He looks at the thumbprint.
[00:02.4-00:03.4] He lays the blue pen down very gently.
[00:03.4-00:05.2] He speaks, carefully steady.
[00:05.2-00:06.2] He stands up and turns away from the lamp.
[00:06.2-00:08.0] The other three watch him go and ask nothing.
Dialogue:
[00:03.4-00:05.2] VICTOR (carefully steady): "I need some air."
SFX: a stool scraping on boards.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-11 · 8초

참조: 빅터, 골짜기와 창고

```text
Camera: Wide shot from behind, 50mm lens, locked off. The camera keeps its distance.
Scene: A clear, bitterly cold night under countless stars. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the snow beside a corrugated-steel wall with his back to the camera, head bowed, one hand braced against the wall. One small window glows in the wall between him and the camera.
Action:
[00:00.0-00:08.0] His breath rises in uneven clouds. His shoulders move. His face is never seen.
No spoken words.
SFX: uneven breathing.
Ambient noise: the dead quiet of deep snow.
Style: photorealistic cinematic drama, moonlight on snow, deep blue-black shadows, small warm window lights, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-12 · 6초

참조: 소남, 책상, 전구와 종, 규칙 뚜껑

```text
Camera: Handheld low medium shot, 35mm lens, from the paper, tilting up from the lid to the bell a moment behind Sonam's hands.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands on a ladder beside a plank desk. A cardboard lid is taped under a big dark railway signal lamp that hangs from a steel beam. In his hands are a dented brass yak bell on a leather strap and a loose wire from the lamp.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, heaps of printed paper in the shadows.
Action:
[00:00.0-00:01.2] He presses down the last strip of tape on the lid.
[00:01.2-00:02.6] He hangs the bell beside the lamp by its strap.
[00:02.6-00:04.0] He twists the wire from the lamp around the bell.
[00:04.0-00:04.4] He flicks the bell once with a fingernail. One dull clank.
[00:04.4-00:06.0] He freezes and looks toward the door.
No spoken words.
SFX: wire twisting, one dull clank of a small brass bell.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-13 · 6초

참조: 빅터, 책상, 전구와 종, 규칙 뚜껑

```text
Camera: Handheld medium shot, 50mm lens, from behind the desk, the small brass bell soft at the top of the frame. When Victor moves, the camera lets him go and then follows.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), snow on his shoulders, stands in front of a plank desk, the open door of the warehouse far behind him, and looks up at a small brass bell.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, heaps of printed paper in the shadows.
Action:
[00:00.0-00:02.8] He looks at the bell for a long moment.
[00:02.8-00:03.2] He opens his mouth, and closes it.
[00:03.2-00:05.0] He walks around the desk.
[00:05.0-00:06.0] He sits down beneath the bell.
No spoken words.
SFX: slow footsteps.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 21씬. 세 번째 대답

### 21-01 · 6초

참조: 보리스, 하다드, 진료소

```text
Camera: Medium-wide shot, 35mm lens, slow, steady push-in.
Scene: Night, snow falling outside the window of a small whitewashed clinic. A long table covered in white cloth under low ceiling beams. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds a lit oil lamp. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands at a tray of small steel instruments.
Action:
[00:00.0-00:03.0] Boris hangs the lamp from a hook on the beam and takes up the next one.
[00:03.0-00:06.0] The room grows brighter lamp by lamp. Haddad counts the instruments, setting them down one by one.
No spoken words.
SFX: steel instruments set down one by one.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-02 · 8초

참조: 빅터(수술), 하다드, 진료소

주의: ‘Victor von Doom’이라는 이름은 모델의 저작권 필터에 걸릴 수 있다. 대체 대사: "Victor."

```text
Camera: High-angle close shot, 50mm lens, locked off, looking down over Victor's chest at his face.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, freshly shaved head, plain white cotton shirt) lies on his back on a white-covered table under many small lamps, looking straight up.
Setting: a one-room whitewashed stone clinic at night, a long table draped in white cloth, many oil lamps hanging from low ceiling beams.
Action:
[00:00.0-00:01.6] He looks at the lamps.
[00:01.6-00:02.0] HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), magnifying loupes pushed up on the forehead, leans in from behind the top of his head and looks down into his face.
[00:02.0-00:03.2] Haddad asks as if ticking a box.
[00:04.2-00:06.1] Victor answers, quiet and steady.
[00:06.1-00:08.0] Haddad nods and stays there.
Dialogue:
[00:02.0-00:03.2] HADDAD (routine, matter-of-fact): "What's your name?"
[00:04.2-00:06.1] VICTOR (quiet, steady): "Victor von Doom."
SFX: lamps hissing softly.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-03 · 6초

참조: 하다드, 빅터(수술), 진료소

```text
Camera: Handheld medium close-up in profile, 50mm lens, at table height, almost still.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) leans over VICTOR (gaunt man, 32, pale healed burn scars over most of his face, freshly shaved head, plain white cotton shirt), who lies on a white-covered table. Their profiles are edged with lamplight.
Setting: a one-room whitewashed stone clinic at night, a long table draped in white cloth, many oil lamps hanging from low ceiling beams.
Action:
[00:00.8-00:02.0] Haddad asks as if ticking a box.
[00:02.8-00:04.4] Victor answers promptly.
[00:04.4-00:06.0] Neither of them moves. The lamps hiss.
Dialogue:
[00:00.8-00:02.0] HADDAD (routine, matter-of-fact): "What's today's date?"
[00:02.8-00:04.4] VICTOR (prompt): "February eleventh."
SFX: lamps hissing softly.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-04 · 8초

참조: 빅터(수술), 진료소

```text
Camera: Close-up from straight above, 50mm lens, very slow, steady push-in.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, freshly shaved head, plain white cotton shirt) lies on a white-covered table, looking up into many small lamps.
Setting: a one-room whitewashed stone clinic at night, a long table draped in white cloth, many oil lamps hanging from low ceiling beams.
Action:
[00:00.0-00:02.0] A question reaches him from outside the frame.
[00:02.0-00:03.4] He breathes in.
[00:03.4-00:05.2] He breathes out.
[00:05.4-00:06.4] He answers. He does not hide from it.
[00:06.4-00:08.0] His eyes are clear.
Dialogue:
[00:00.8-00:02.0] HADDAD (off-screen, routine, matter-of-fact): "Are you afraid?"
[00:05.4-00:06.4] VICTOR (simple, true): "Yes."
SFX: one slow breath.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-05 · 8초

참조: 하다드, 진료소

```text
Camera: Handheld close-up from below, 35mm lens, as if through the eyes of a man lying on a table, moving only with his breath.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), magnifying loupes pushed up on the forehead, looks down into the camera. Lamps glow behind like a ring of stars.
Setting: a one-room whitewashed stone clinic at night, a long table draped in white cloth, many oil lamps hanging from low ceiling beams.
Action:
[00:00.0-00:00.8] Haddad studies the face below.
[00:00.8-00:01.7] Haddad speaks, gruff.
[00:02.6-00:04.1] Haddad gives a gentle order.
[00:04.9-00:06.7] Haddad speaks once more, almost a plea.
[00:06.7-00:08.0] Haddad lowers the loupes over both eyes. They click into place.
Dialogue:
[00:00.8-00:01.7] HADDAD (gruff): "Good."
[00:02.6-00:04.1] HADDAD (gentle order): "Stay like that."
[00:04.9-00:06.7] HADDAD (almost a plea): "And come back like that."
SFX: loupes clicking into place.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-06 · 8초

참조: 진료소

화면 글자: [00:01.4-00:04.2] "TWO THOUSAND THREADS"

```text
Camera: Extreme close-up, 100mm macro lens, slow, steady slide to the left.
Scene: A steel tray where hundreds of strands, thinner than hair and shining like spider silk, lie spread out like a fan. Only the tray, the threads and gloved fingertips are visible.
Action:
[00:00.0-00:01.4] Fine forceps come down and close on one strand.
[00:01.4-00:05.0] They lift it. It trembles in the lamplight.
[00:05.0-00:08.0] The camera slides along the fan of threads still waiting on the tray.
No spoken words.
SFX: steel touching steel, a wall clock ticking.
Ambient noise: quiet stone room, wind at the window.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-07 · 8초

참조: 보리스, 진료소

화면 글자: [00:01.0-00:03.2] "ELEVEN HOURS"

```text
Camera: Locked-off wide shot, 35mm lens, time-lapse from night to dawn.
Scene: Time-lapse outside a small whitewashed stone clinic with one bright window. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on the doorstep with a knife and a wooden stick.
Action:
[00:00.0-00:05.0] Snow falls and stops. Boris cuts small notches into the stick, one after another, snow gathering on his shoulders.
[00:05.0-00:08.0] The sky turns from black to pale blue. The window is still lit.
No spoken words.
SFX: a knife cutting wood, again and again.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-08 · 6초

참조: 하다드, 보리스, 진료소

```text
Camera: Handheld medium two-shot, 50mm lens, from the foot of the steps. The camera is on Boris when the door opens and finds Haddad only after Haddad has sat down.
Scene: Pale dawn. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on the snowy doorstep of a small whitewashed stone clinic, snow on his shoulders. The plank door behind him is closed.
Action:
[00:00.0-00:00.8] Boris stares at the ground.
[00:00.8-00:02.4] The door opens. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) comes out and sinks onto the step beside him, a cigarette and a match in hand.
[00:02.4-00:06.0] Haddad tries to light it. Both hands shake far too much to bring the two together. The match breaks.
No spoken words.
SFX: a door opening, a match scraping and breaking.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-09 · 6초

참조: 보리스, 하다드, 진료소

```text
Camera: Handheld close two-shot, 85mm lens, off-angle. When Boris turns his face away, the camera turns with him.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sit side by side on a snowy doorstep at pale dawn. Haddad holds an unlit cigarette in a shaking hand.
Setting: the snowy doorstep of a small whitewashed stone clinic at pale dawn.
Action:
[00:00.0-00:01.4] Boris takes the match and strikes it.
[00:01.4-00:02.6] He lights the cigarette, shielding the flame with his huge hand.
[00:02.6-00:03.6] Haddad gives him one small, exhausted nod.
[00:03.6-00:06.0] Boris turns his face away and blows his nose like a trumpet.
No spoken words.
SFX: a match striking, a tremendous nose-blow.
Ambient noise: night wind over snow.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 21-10 · 8초

참조: 소남, 하다드, 대장간

```text
Camera: Handheld medium-wide shot, 35mm lens, from outside the open front of the forge, flinching at the hammer blows.
Scene: A cramped open-fronted forge built against a steel wall, a coal hearth glowing at the back. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands behind an anvil with a hammer and a curved strip of glowing steel. On a plank behind him an oval the size of a face is drawn in chalk. HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands at the front with folded arms, watching.
Action:
[00:00.0-00:02.2] Sonam hammers the steel. Sparks fly.
[00:02.2-00:02.4] The hammer stops.
[00:02.4-00:05.2] Haddad speaks, a warning.
[00:05.2-00:06.0] Sonam looks at the oval, then at the steel.
[00:06.0-00:08.0] The hammering starts again.
Dialogue:
[00:02.4-00:05.2] HADDAD (a warning): "One month. Not until the skin heals."
SFX: hammer on anvil, stopping while Haddad speaks, then starting again.
Ambient noise: coals roaring under a hand bellows.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 22씬. 종

### 22-01 · 8초

참조: 소남, 보리스, 골짜기와 창고

화면 글자: [00:00.4-00:02.0] "MARCH"

```text
Camera: Handheld medium-wide shot, 35mm lens, from the snow in front of the door. The camera is still looking at the knee when Boris roars, and turns to him late.
Scene: Blue dusk, deep snow. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in front of the open door of a steel warehouse with the snow exactly up to his kneecaps. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands in the lit doorway behind him.
Action:
[00:00.0-00:02.0] Sonam wades one step and stops.
[00:02.0-00:02.6] He puts his flat hand level with his own knee, exactly where the snow ends.
[00:02.6-00:04.4] He shouts in triumph.
[00:05.2-00:06.4] Boris throws both arms into the air and roars.
[00:06.4-00:08.0] The roar echoes down the valley.
Dialogue:
[00:02.6-00:04.4] SONAM (triumphant): "Look! Up to here!"
[00:05.2-00:06.4] BORIS (overjoyed): "Finally!"
SFX: boots in deep snow, a roar of joy echoing down the valley.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-02 · 8초

참조: 소남, 보리스, 하다드, 빅터(붕대), 난롯가

```text
Camera: Handheld wide shot, 28mm lens, slowly closing in from the window side; through the open plank door behind them a big unlit lamp hangs in the dark.
Scene: Four people sit close around an iron stove in warm firelight: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket); BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat); HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), smoking; and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat), inside the circle of light with the others.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, an oil lantern; through an open door behind them a big unlit railway lamp and a small brass bell hang over a desk.
Action:
[00:00.0-00:01.6] Sonam rubs his hands. A log settles in the stove.
[00:01.6-00:05.0] He picks up his tale.
[00:05.0-00:08.0] Boris leans in. Victor has not taken his eyes off Sonam.
Dialogue:
[00:01.6-00:05.0] SONAM (picking up the tale): "So. Twenty years he's been searching that load."
SFX: a log settling in the stove.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-03 · 6초

참조: 보리스, 소남, 난롯가

```text
Camera: Handheld medium two-shot, 50mm lens, across the stove, the stovepipe blurred between the two men. The camera swings to Sonam half a beat late.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sit on crates around an iron stove in firelight.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:00.9] Boris leans so far over the stove that his beard is nearly in it.
[00:00.9-00:02.3] He cries out, in agony.
[00:02.3-00:03.4] Sonam opens his empty hands with deep sympathy.
[00:03.4-00:04.7] He answers, sorry for everyone.
[00:04.7-00:06.0] Boris sinks back.
Dialogue:
[00:00.9-00:02.3] BORIS (in agony): "Twenty years!"
[00:03.4-00:04.7] SONAM (sorry for everyone): "Only hay."
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-04 · 4초

참조: 빅터(붕대), 난롯가

```text
Camera: Handheld close-up, 85mm lens, off-angle past the dark stovepipe blurred at the edge of the frame, almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat) sits in full firelight, elbows on his knees, openly listening.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:01.8] He listens.
[00:01.8-00:04.0] His scarred mouth cannot smile, but the corner of his unscarred left eye does.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-05 · 8초

참조: 소남, 난롯가

```text
Camera: Close-up, 85mm lens, slow, steady push-in, as if the camera too were holding its breath.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), lit by the fire, leans in with one finger raised, relishing every word.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:00.6] He lowers his voice.
[00:00.6-00:03.5] He sets up the ending.
[00:03.5-00:04.3] He looks around at his listeners.
[00:04.3-00:07.4] He opens his mouth for the punchline.
[00:07.4-00:08.0] He stops. His eyes shift to something off-screen.
Dialogue:
[00:00.6-00:03.5] SONAM (hushed): "Then comes the day the customs man retires."
[00:04.3-00:07.4] SONAM (cut off mid-sentence): "So he goes to the old man, and says--"
SFX: the fire seems to hush.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-06 · 6초

참조: 전구와 종

```text
Camera: Close-up, 85mm lens, steady, rising slowly from the lamp flame to the bell, then locked off.
Scene: The flame of an oil lamp on a plank desk stands straight up without a flicker. Above it a dented brass yak bell hangs on a leather strap beside a big dark railway signal lamp, a wire twisted around it.
Action:
[00:00.0-00:01.4] The flame does not move. There is no wind.
[00:01.4-00:02.6] The camera rises to the bell. It hangs perfectly still.
[00:03.6-00:04.2] The bell jerks and starts ringing by itself.
[00:04.2-00:06.0] Behind it the great round lens fills with deep red light.
No spoken words.
SFX: dead silence, then a dull brass bell ringing hard.
Ambient noise: near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-07 · 6초

참조: 빅터(붕대), 소남, 보리스, 하다드, 난롯가

```text
Camera: Medium-wide shot, 28mm lens, slow, steady push-in.
Scene: Four people sit around an iron stove in warm firelight, half-finished smiles on their faces: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat), SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest).
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:00.6] All four lift their heads at the same moment and look toward the door.
[00:00.6-00:03.0] Deep red light washes over one face after another.
[00:03.0-00:06.0] The smiles fade. Nobody speaks.
No spoken words.
SFX: a dull brass bell ringing without stopping.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, warm firelight giving way to deep signal-red light, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-08 · 6초

참조: 빅터(붕대), 책상

```text
Camera: Close shot on the printer, 50mm lens, locked off.
Scene: An old beige industrial printer on a wooden box in deep red light.
Action:
[00:00.0-00:01.6] It clatters and pushes out one sheet of paper.
[00:01.6-00:02.4] The sheet tips over the edge.
[00:02.4-00:02.6] A scarred hand in a dark-green wool sleeve catches it before it can fall.
[00:02.6-00:06.0] The hand and the sheet are gone. The printer goes on shaking.
No spoken words.
SFX: printer clattering under a ringing bell, paper snatched away.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-09 · 8초

참조: 빅터(붕대), 책상

화면 속 글자: [00:00.8-00:06.8] "VISITORS. FOURTEEN. ARMED. / ARRIVAL IN FIVE HOURS."

```text
Camera: Close-up on the page over Victor's shoulder, 85mm lens, slow, steady push-in.
Scene: The two scarred hands of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat) hold up a single sheet of paper in deep red light. Two short lines are printed in the middle of the page.
Action:
[00:00.0-00:08.0] The page is perfectly steady from beginning to end.
No spoken words.
SFX: a dull brass bell ringing without stopping.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-10 · 6초

참조: 빅터(붕대)

```text
Camera: Extreme close-up on Victor's eyes, 100mm lens, very slow, steady push-in.
Scene: The eyes of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat), lowered to a page, in deep red light.
Action:
[00:00.0-00:01.5] He finishes reading.
[00:01.5-00:02.5] He raises his eyes into the red light.
[00:02.5-00:06.0] He is afraid, and he does not look away.
No spoken words.
SFX: the bell still ringing.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, lit only by a deep signal-red lamp, heavy black shadows, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-11 · 4초

검은 화면이다. 영상을 만들지 않고 편집에서 소리만 깐다.
