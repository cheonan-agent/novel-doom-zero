# 11장 〈채굴장〉 영상 프롬프트

컷마다 상자 안의 글을 통째로 복사해 붙인다. 앞 컷을 모르는 모델도 알아듣도록 인물과 장소와 화풍을 매번 다시 적었다. 컷 번호와 길이, 카메라, 대사는 [script.md](script.md)와 같다.

- 상자 안에는 `Camera`(카메라), `Scene`(영상이 시작할 때의 모습), `Action`(그 뒤에 일어나는 일), `Dialogue`(대사)를 차례로 적었다. 대괄호 안의 시각은 만든 영상의 맨 앞에서부터 센 것이다.
- 제목의 길이는 완성된 영상에서 쓰는 길이다. 4초, 6초, 8초가 아니거나 말이 앞뒤 컷으로 넘어가는 컷에는 **만들 길이**를 따로 적었다. 그 길이로 만들어 적힌 구간만 쓴다.
- 제목 끝의 **자리** A, B, C, D는 대본에 적은 카메라 자리다. 한 씬에서 글자가 같은 컷은 같은 카메라로 찍은 것이므로 구도와 배경을 똑같이 맞춘다.
- 말이 컷을 넘어가면 한 컷에서 그 말을 통째로 만들고, 소리만 앞뒤 컷 위에 깐다. 소리가 깔리는 컷에는 **겹치는 대사**로 어느 컷의 소리인지 적었고, 프롬프트에는 넣지 않았다. 4-04, 10-01, 22-03만은 입을 움직이게 하려고 같은 대사를 넣었다. 이 세 컷에서 나온 목소리는 지우고 겹치는 대사를 깐다.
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

### 2-05 · 4초 · 자리 A

참조: 소남, 골짜기와 창고

```text
Camera: Handheld low-angle shot, 85mm lens, from the ground beside the people below, the tin edge of the roof cutting across the lower third of the frame. The camera hunts for the voice: it starts on the top of the open door, then tilts up late and finds Sonam on the roof.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits on the edge of a corrugated-steel roof with his boots dangling and a tin mug in his hand, smiling down. Clear high-altitude sky and white peaks behind him.
Action:
[00:00.0-00:01.0] The camera is on the lintel of the open door. A tin roof creaks somewhere above.
[00:01.0-00:01.5] The camera tilts up and finds Sonam.
[00:02.0-00:03.4] He calls down.
[00:03.4-00:04.0] He waits for the answer, swinging one boot.
Dialogue:
[00:02.0-00:03.4] SONAM (cheerful, calling down): "Are you the owner?"
SFX: tin roof creaking under his weight.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-06 · 3초 · 자리 B

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 보리스, 골짜기와 창고

```text
Camera: Handheld high-angle shot, 85mm lens, from the edge of the roof above, past a dangling boot blurred in the foreground, as if through the eyes of whoever is sitting there.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stand on the dry grass beside the open warehouse door, looking up. The doorway next to Victor's shoulder is dark and empty.
Setting: outside a long corrugated-steel warehouse on dry brown grass, clear hard daylight at 4,200 meters.
Action:
[00:00.0-00:01.4] Victor raises a scarred hand to shade his eyes. A yak pushes its head out of the doorway right next to his shoulder.
[00:01.4-00:02.3] He answers.
[00:02.3-00:04.0] The yak looks up too.
Dialogue:
[00:01.4-00:02.3] VICTOR (flat, exact): "No."
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-07 · 3초 · 자리 A

만들 길이: 4초. 그림은 앞의 3초만 쓰고, 대사는 3.6초까지 다음 컷 위에 깐다.

참조: 소남, 골짜기와 창고

```text
Camera: Handheld low-angle shot, 85mm lens, from the ground beside the people below, the tin edge of the roof cutting across the lower third of the frame.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits on the edge of a corrugated-steel roof with his boots dangling and a tin mug in his hand, smiling down. Clear high-altitude sky and white peaks behind him.
Action:
[00:00.0-00:00.4] His shoulders drop with relief.
[00:00.4-00:03.6] He speaks, swinging both boots.
[00:03.6-00:04.0] He takes a sip from the mug.
Dialogue:
[00:00.4-00:03.6] SONAM (relieved, chatty): "Good. If you were, I'd be asking for my pay."
SFX: tin roof creaking.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-08 · 3초 · 자리 B

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 보리스, 골짜기와 창고

겹치는 대사: 2-07의 소남 [00:00.0-00:00.6] "Good. If you were, I'd be asking for my pay."

```text
Camera: Handheld high-angle shot, 85mm lens, from the edge of the roof above, past a dangling boot blurred in the foreground, as if through the eyes of whoever is sitting there.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stand on the dry grass beside the open warehouse door, looking up. A yak's head sticks out of the doorway right next to Victor's shoulder.
Setting: outside a long corrugated-steel warehouse on dry brown grass, clear hard daylight at 4,200 meters.
Action:
[00:00.0-00:01.2] Both men listen with their heads tilted back.
[00:01.2-00:02.8] The man on the roof names a number. Boris's mouth slowly falls open.
[00:02.8-00:04.0] Victor does not blink. He is putting the number away in his memory.
Dialogue:
[00:01.2-00:02.8] SONAM (off-screen, a bright, quick male voice, cheerful complaint): "It's twenty-eight months late."
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-09 · 2.75초 · 자리 A

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 소남, 골짜기와 창고

```text
Camera: Handheld low-angle shot, 85mm lens, from the ground beside the people below, the tin edge of the roof cutting across the lower third of the frame.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits on the edge of a corrugated-steel roof with his boots dangling and a tin mug in his hand, smiling down. Clear high-altitude sky and white peaks behind him.
Action:
[00:00.0-00:00.5] He looks from one face to the other.
[00:00.5-00:02.2] He tips the mug toward the people below as an invitation.
[00:02.2-00:04.0] He waits, eyebrows raised.
Dialogue:
[00:00.5-00:02.2] SONAM (warm): "But since you're not… tea?"
SFX: tin roof creaking.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-10 · 2.25초 · 자리 B

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 보리스, 골짜기와 창고

```text
Camera: Handheld high-angle shot, 85mm lens, from the edge of the roof above, past a dangling boot blurred in the foreground, as if through the eyes of whoever is sitting there.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stand on the dry grass beside the open warehouse door, looking up. A yak's head sticks out of the doorway right next to Victor's shoulder.
Setting: outside a long corrugated-steel warehouse on dry brown grass, clear hard daylight at 4,200 meters.
Action:
[00:00.0-00:01.4] Victor, Boris and the yak stare up side by side. Nobody answers.
[00:01.4-00:01.9] The yak blinks first.
[00:01.9-00:04.0] The two men have not moved.
No spoken words.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 2-11 · 6초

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

### 3-01 · 4.5초 · 자리 A

만들 길이: 8초. 그림은 앞의 4.5초만 쓰고, 대사는 7.1초까지 다음 컷 위에 깐다.

참조: 소남, 창고 통로(꺼짐), 빅터, 보리스

```text
Camera: Handheld tracking shot, 35mm lens, walking backward ahead of Sonam down the aisle, rack edges and yak horns sliding past the lens.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) leads the way down an aisle between towering racks of dead mining computers. A thin man in a long dark-green coat and a huge man in sheepskin follow behind him in soft focus. Yaks lie along both sides.
Action:
[00:00.0-00:00.5] Sonam pushes a yak's rump out of the way with his hip.
[00:00.5-00:03.1] He speaks over his shoulder as he walks.
[00:03.1-00:03.5] He slaps a dusty rack like a used-car salesman. It sounds hollow.
[00:03.5-00:07.1] He keeps talking and keeps walking.
[00:07.1-00:08.0] He squeezes past another yak.
Dialogue:
[00:00.5-00:03.1] SONAM (amused tour guide): "Some company flew all this in by helicopter."
[00:03.5-00:07.1] SONAM (enjoying himself): "Forty thousand machines, to mine coins that don't exist."
SFX: hollow slap on sheet metal, footsteps in hay.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-02 · 3초 · 자리 B

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 보리스, 창고 통로(꺼짐)

겹치는 대사: 3-01의 소남 [00:00.0-00:02.6] "Forty thousand machines, to mine coins that don't exist."

```text
Camera: Handheld two-shot, 85mm lens, over the blurred mustard-yellow shoulder of the man leading the way.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) walks down a narrow aisle with his head tilted back. Behind him BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) is wedged between two big yaks.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.0-00:01.6] Victor walks on, looking up at the machines stacked to the ceiling.
[00:01.2-00:04.0] Behind him Boris struggles to free himself from between two woolly flanks, one arm in the air.
No spoken words. Nobody on screen moves their lips.
SFX: yaks snorting, hay rustling.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-03 · 5초 · 자리 A

만들 길이: 8초. 그림은 앞의 5초만 쓰고, 대사는 6.1초까지 다음 컷 위에 깐다.

참조: 소남, 창고 통로(꺼짐)

```text
Camera: Handheld tracking shot, 35mm lens, walking backward ahead of Sonam down the aisle, rack edges and yak horns sliding past the lens. When Sonam stops and crouches, the camera goes down after him a little late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) comes up to a big yak lying comfortably against a computer rack.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.0-00:00.4] He stops and drops into a crouch beside it.
[00:00.4-00:03.4] He scratches the yak behind the ear as he speaks.
[00:03.4-00:04.0] The yak leans its heavy head into his hand and half closes its eyes.
[00:04.0-00:06.1] He speaks to the yak rather than to the visitors.
[00:06.1-00:08.0] He goes on scratching.
Dialogue:
[00:00.4-00:03.4] SONAM (matter-of-fact): "Then the price fell, and they vanished overnight."
[00:04.0-00:06.1] SONAM (pleased): "Next morning, the yaks moved in."
SFX: a contented yak grunt.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-04 · 2.25초 · 자리 B

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 보리스, 빅터, 창고 통로(꺼짐)

겹치는 대사: 3-03의 소남 [00:00.0-00:01.1] "Next morning, the yaks moved in."

```text
Camera: Handheld two-shot, 85mm lens, over the blurred mustard-yellow shoulder of the man leading the way.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands face to face with a yak, its muzzle a hand's width from his beard. Beside him VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) looks away down the aisle.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.0-00:00.9] Boris and the yak look each other in the eye.
[00:00.9-00:01.8] He dips his head politely, as if to the owner of the house.
[00:01.8-00:04.0] The yak goes on looking at him.
No spoken words. Nobody on screen moves their lips.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-05 · 3.75초 · 자리 A

만들 길이: 4초. 앞의 3.75초만 쓴다.

참조: 소남, 창고 통로(꺼짐)

```text
Camera: Handheld tracking shot, 35mm lens, walking backward ahead of Sonam down the aisle, rack edges and yak horns sliding past the lens. He has stopped walking. The camera follows his pointing finger half a beat late: wall, roof, floor.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in the aisle and faces the visitors, all reason. Behind him a yak lies against the rack.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.15-00:00.95] Sonam starts to speak and points at the wall.
[00:00.95-00:01.65] He points at the roof.
[00:01.65-00:02.45] He points at the floor.
[00:02.45-00:03.55] He shrugs with both hands.
[00:03.55-00:04.0] He waits for an objection. There is none.
Dialogue:
[00:00.15-00:03.55] SONAM (reasonable): "Walls, a roof, a flat floor. Would you say no?"
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-06 · 1.75초 · 자리 B

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 보리스, 빅터, 창고 통로(꺼짐)

```text
Camera: Handheld two-shot, 85mm lens, over the blurred mustard-yellow shoulder of the man leading the way.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stand side by side in the aisle. A yak lies against the rack next to Boris.
Setting: a narrow aisle between towering racks of dead black computers in a huge dim steel warehouse, hay on the concrete floor, a shaft of daylight from a far door.
Action:
[00:00.0-00:00.9] Boris looks around and nods in serious agreement.
[00:00.8-00:01.75] The yak beside him yawns enormously.
[00:01.75-00:04.0] Victor does not react.
No spoken words.
SFX: a huge yak yawn.
Ambient noise: a huge cold hall, dozens of yaks breathing and chewing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-07 · 3.5초 · 자리 C

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 소남, 발전소

```text
Camera: Handheld medium shot, 50mm lens, from the side, along the face of the control panel. Focus follows his thumb late and slides out through the window.
Scene: A tiny riverside hydropower station: wet stone walls, a carefully swept floor, an old steel control panel. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands beside the panel, pouring tea into a tin cup. Behind him, through a small window, a glacier hangs under a white peak, and just below the ice lies a small, very blue lake.
Action:
[00:00.0-00:00.45] Tea runs into the cup.
[00:00.45-00:03.35] He speaks and jerks a thumb over his shoulder at the window.
[00:01.5-00:03.35] Focus slides past him to the small blue lake high on the mountain.
[00:03.35-00:04.0] The lake lies perfectly still.
Dialogue:
[00:00.45-00:03.35] SONAM (a proud host): "The water comes from the glacial lake up there."
SFX: tea pouring into a tin cup.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-08 · 3.25초

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 소남, 발전소

```text
Camera: Handheld close shot, 50mm lens, following the passing hand to the lever and staying on the lever a moment after the hand has gone.
Scene: A rusty iron floodgate lever as tall as a man stands against a wet stone wall, its grip brown with rust. The oil-stained hand of SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) comes into the frame.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.15-00:01.6] The hand pats the lever twice, with a dull clank each time, as he speaks.
[00:01.6-00:03.15] The hand leaves the frame. The voice goes on over the rusty grip.
[00:03.15-00:04.0] The lever stands there, untouched.
Dialogue:
[00:00.15-00:03.15] SONAM (breezy, only his hand in the frame): "This opens the floodgates. Never had to pull it."
SFX: a palm slapping thick iron, twice.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-09 · 3.25초 · 자리 D

만들 길이: 4초. 그림은 앞의 3.25초만 쓰고, 대사는 3.7초까지 다음 컷 위에 깐다.

참조: 빅터, 발전소

```text
Camera: Handheld medium close-up, 85mm lens, past the top of a spinning green turbine, which blurs the bottom of the frame. The camera drifts slowly closer.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands on the far side of the turbine with his hands behind his back. A rusty iron lever as tall as a man stands against the stone wall beside him. He is not looking at it.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.3] His eyes are on the turbine.
[00:00.3-00:03.7] He speaks without taking his eyes off the machine.
[00:03.7-00:04.0] He waits.
Dialogue:
[00:00.3-00:03.7] VICTOR (low, precise): "No one uses this power. Why is it still running?"
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-10 · 3.5초 · 자리 C

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 소남, 발전소

겹치는 대사: 3-09의 빅터 [00:00.0-00:00.45] "No one uses this power. Why is it still running?"

```text
Camera: Handheld medium shot, 50mm lens, from the side, along the face of the control panel.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in front of an old steel control panel with round gauges, a tin cup in one hand.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.85] He wipes the panel proudly with his sleeve.
[00:00.85-00:03.25] He speaks, still wiping.
[00:03.25-00:04.0] He breathes on the steel and wipes it again.
Dialogue:
[00:00.85-00:03.25] SONAM (as if it were obvious): "Nobody told me to turn it off."
SFX: cloth rubbing on metal.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-11 · 2.25초 · 자리 D

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 발전소

```text
Camera: Handheld medium close-up, 85mm lens, past the top of a spinning green turbine, which blurs the bottom of the frame. The camera goes down after him only when he has already bent.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at an old steel control panel on the far side of the turbine.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.25] He bends down to the instruments.
[00:00.25-00:01.95] He reports what he sees.
[00:01.95-00:04.0] He goes on studying the panel.
Dialogue:
[00:00.25-00:01.95] VICTOR (observing a fact): "Three red lights are on."
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-12 · 3.75초

만들 길이: 4초. 앞의 3.75초만 쓴다.

참조: 소남, 발전소

```text
Camera: Macro close-up, 50mm lens, sliding slowly to the right along the control panel with the finger.
Scene: Three small round warning lamps in a row on an old steel panel, all glowing red. The oil-stained finger of SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) points at them, and his grinning face is reflected in the glass of a round gauge.
Action:
[00:00.3-00:01.2] The finger taps the left lamp as he names it.
[00:01.2-00:02.3] It taps the middle lamp.
[00:02.3-00:03.4] It taps the right lamp.
[00:03.4-00:04.0] The finger rests there. That lamp is clearly lit.
Dialogue:
[00:00.3-00:03.4] SONAM (introducing his family): "Big sister. Little sister. Brother-in-law."
SFX: fingernail tapping glass three times.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-13 · 3.5초 · 자리 C

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 소남, 발전소

```text
Camera: Handheld medium shot, 50mm lens, from the side, along the face of the control panel. The camera leans in a little as he lowers his voice.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) leans close beside an old steel control panel, one finger still resting on the last of three red lamps.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.25] He glances left and right.
[00:00.25-00:03.35] He lowers his voice and explains, as if it were a great secret.
[00:03.35-00:04.0] He nods, very serious.
Dialogue:
[00:00.25-00:03.35] SONAM (confidential): "When brother-in-law comes on, there's real trouble."
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-14 · 1.5초

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 발전소

```text
Camera: Macro close-up, 50mm lens, locked off.
Scene: The last of three small round warning lamps in a row on an old steel panel. It is glowing red.
Action:
[00:00.0-00:04.0] The lamp goes on glowing, perfectly steady.
No spoken words.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-15 · 3.75초

만들 길이: 4초. 앞의 3.75초만 쓴다.

참조: 빅터, 소남, 발전소

```text
Camera: Medium two-shot, 35mm lens, locked off, seen square-on from where the control panel stands, deadpan.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stand shoulder to shoulder facing the camera, looking at the same lamp just below it. Sonam holds a tin cup.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.45] Victor looks from the lamp to Sonam.
[00:00.45-00:01.45] He speaks.
[00:01.45-00:02.35] Sonam looks at the lamp, then at Victor.
[00:02.35-00:04.0] Sonam takes one long, unhurried sip of tea.
Dialogue:
[00:00.45-00:01.45] VICTOR (deadpan): "He is on."
SFX: a long slurp of tea.
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-16 · 3.5초

만들 길이: 4초. 앞의 3.5초만 쓴다.

따로 녹음: 벤 [00:00.4-00:02.9] "Relax. If they're all on, she's fine."

```text
Camera: Handheld close-up, 50mm lens, from the passenger seat, shaking with the engine.
Scene: Inside an old pickup truck at night, snow blowing past the windshield. Six small red warning lights glow on a battered dashboard. Only a thick, work-worn hand in a fingerless glove comes into the frame.
Action:
[00:00.0-00:00.4] The six lights tremble with the engine.
[00:00.4-00:02.9] A voice speaks. The hand pats the dashboard twice, affectionately.
[00:02.9-00:04.0] The engine settles. The lights stay on.
No spoken words. Nobody on screen moves their lips.
SFX: old truck engine coughing and settling.
Ambient noise: truck cab, snow against glass.
Style: photorealistic memory fragment, soft faded 16mm film grain, very shallow focus, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 3-17 · 6초

참조: 빅터, 소남, 발전소

```text
Camera: Handheld two-shot, 85mm lens, past the green turbine casing blurred along the bottom edge. When the hand is not taken, the camera drops to the empty hand, stays too long, and comes back up late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stand facing each other, a tin cup in Victor's left hand.
Setting: inside a tiny riverside hydropower station, wet stone walls, one green-painted turbine, an old steel control panel, soft daylight from a small window.
Action:
[00:00.0-00:00.6] Sonam wipes his palm on his jacket and holds out his hand.
[00:00.6-00:01.9] He says his name.
[00:01.9-00:03.4] Victor looks at the hand and does not take it.
[00:03.4-00:05.4] He gives a small formal nod and lifts his tin cup instead.
[00:05.4-00:06.0] Sonam looks at his own empty hand and shrugs, still smiling.
Dialogue:
[00:00.6-00:01.9] SONAM (friendly): "Sonam Dorji."
[00:03.4-00:05.4] VICTOR (polite, closing a door): "Thank you for the tea, Engineer."
Ambient noise: smooth low turbine hum, water rushing under the floor.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

## 4씬. 노새와 야크

### 4-01 · 5.5초

만들 길이: 6초. 앞의 5.5초만 쓴다.

참조: 보리스, 소남, 골짜기와 창고

```text
Camera: Handheld two-shot, 135mm lens, from across the grass. The camera whips from face to face half a beat late, like someone watching tennis.
Scene: Golden hour. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) argue nose to nose with huge gestures. A real yak stands behind them, watching.
Setting: dry brown grass in front of three long corrugated-steel warehouses in a treeless Himalayan valley.
Action:
[00:00.0-00:00.6] Boris holds up both hands like long mule ears.
[00:00.6-00:01.6] He shouts and stamps his foot.
[00:01.7-00:02.7] Sonam curves his fingers into horns and shouts back.
[00:02.8-00:03.8] Boris shouts louder.
[00:03.9-00:04.9] Sonam shouts louder still and paws the ground with one boot.
[00:04.9-00:06.0] They glare at each other, noses almost touching.
Dialogue:
[00:00.6-00:01.6] BORIS (booming, final): "Mule!"
[00:01.7-00:02.7] SONAM (bright, stubborn): "Yak!"
[00:02.8-00:03.8] BORIS (louder): "Mule!"
[00:03.9-00:04.9] SONAM (louder still): "Yak!"
SFX: boots stamping on dry ground, a yak snort.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-02 · 2.5초

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 골짜기와 창고

```text
Camera: Close-up, 85mm lens, square-on, locked off, deadpan.
Scene: Golden hour. The broad shaggy face of a black-brown yak, a wisp of dry grass hanging from its mouth.
Setting: dry brown grass in front of three long corrugated-steel warehouses in a treeless Himalayan valley.
Action:
[00:00.0-00:00.6] It chews.
[00:00.6-00:01.0] It stops chewing.
[00:01.0-00:01.7] Its eyes move slowly to the left.
[00:01.7-00:04.0] Its eyes move slowly to the right.
No spoken words.
SFX: chewing that stops.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-03 · 4초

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

### 4-04 · 4초

만들 길이: 6초. 앞의 4초만 쓴다.

참조: 소남, 보리스, 빅터, 난롯가

겹치는 대사: 4-05의 소남 [00:01.9-00:04.0] "I know eleven yak jokes. One a night, that's the rule."

화면 글자: [00:00.2-00:01.6] "FIRST SNOW"

```text
Camera: Wide shot of the corner, 28mm lens, very slow push-in at seated eye level.
Scene: Night in the lived-in corner of a steel warehouse: an iron wood stove, a low table, an oil lantern, snow falling past a small frosted window. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor in front of the stove. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits opposite on a crate. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits apart by the wall at the edge of the light with a small cloth-bound notebook.
Action:
[00:00.0-00:01.9] Sonam warms his hands. By the wall Victor turns a page.
[00:01.9-00:05.7] Sonam announces a rule to Boris.
[00:05.7-00:06.0] Victor reads on without looking up.
Dialogue:
[00:01.9-00:05.7] SONAM (laying down the law): "I know eleven yak jokes. One a night, that's the rule."
SFX: a log settling in the stove.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-05 · 3.5초 · 자리 A

만들 길이: 8초. 그림은 2.4초부터 5.9초까지 쓰고, 그 앞뒤의 대사는 앞뒤 컷 위에 깐다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right. The camera moves in a little when Sonam lowers his voice.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.3] He warms his hands.
[00:00.3-00:04.1] He announces the rule.
[00:04.1-00:04.9] He raises one finger, mock-serious.
[00:04.9-00:07.9] He lowers his voice and gives his warning.
Dialogue:
[00:00.3-00:04.1] SONAM (laying down the law): "I know eleven yak jokes. One a night, that's the rule."
[00:04.9-00:07.9] SONAM (a warning): "But there's one you can't tell all at once."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-06 · 2.5초 · 자리 B

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 보리스, 난롯가

겹치는 대사: 4-05의 소남 [00:00.0-00:02.0] "But there's one you can't tell all at once."

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate in the firelight, leaning forward.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.8] He listens.
[00:00.8-00:01.6] His eyebrows go up. What kind of joke is that?
[00:01.6-00:04.0] He waits for an explanation.
No spoken words. Nobody on screen moves their lips.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-07 · 4.5초 · 자리 A

만들 길이: 8초. 그림은 앞의 4.5초만 쓰고, 대사는 6.2초까지 다음 컷 위에 깐다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right. The camera drifts with his hands.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.1-00:01.6] He explains with a shrug, glancing at the snow in the window.
[00:01.6-00:02.5] He takes hold of an invisible rope.
[00:02.5-00:06.2] He leads an invisible animal along as he speaks.
[00:06.2-00:08.0] He lets go of the rope.
Dialogue:
[00:00.1-00:01.6] SONAM (explaining): "The winter's too long."
[00:02.5-00:06.2] SONAM (beginning a tale): "Every day, an old man walks a yak across the border."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-08 · 2.75초 · 자리 B

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 보리스, 난롯가

겹치는 대사: 4-07의 소남 [00:00.0-00:01.7] "Every day, an old man walks a yak across the border."

겹치는 대사: 4-09의 소남 [00:02.2-00:02.75] "The customs man takes one look. Smuggler."

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge. When he moves, the camera moves a little late.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate in the firelight, leaning forward.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:01.2] He listens, only half serious.
[00:01.2-00:02.2] His eyes sharpen. He shifts on the crate and sits up, suddenly professional.
[00:02.2-00:04.0] He does not take his eyes off the storyteller.
No spoken words. Nobody on screen moves their lips.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-09 · 3초 · 자리 A

만들 길이: 4초. 그림은 0.85초부터 3.85초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.3] He draws himself up.
[00:00.3-00:03.1] He squints like a suspicious official as he speaks.
[00:03.1-00:04.0] He looks an invisible animal up and down.
Dialogue:
[00:00.3-00:03.1] SONAM (narrowing his eyes): "The customs man takes one look. Smuggler."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-10 · 2.75초 · 자리 C

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 소남, 보리스, 난롯가

```text
Camera: Handheld two-shot, 50mm lens, low and close, like a third man sharing the secret.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate, facing each other in front of the stove.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.35] Sonam pulls an invisible sack toward him.
[00:00.35-00:01.95] He digs through it as he speaks. Boris leans over and looks in too.
[00:01.95-00:04.0] Both of them stare into the empty air where the sack would be.
Dialogue:
[00:00.35-00:01.95] SONAM (building it): "So he searches the load."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-11 · 3초 · 자리 D

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 난롯가

```text
Camera: Handheld shot, 100mm lens, from far back, through the gap between two blurred men by the stove.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits against the wall at the edge of the firelight, a small cloth-bound notebook on his knee. Two men by the stove, one in sheepskin and one in a mustard-yellow jacket, blur both sides of the frame.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.6] His eyes are on the page. A log slumps in the stove.
[00:00.6-00:01.8] A voice by the stove speaks. His hand has stopped halfway through turning the page.
[00:01.8-00:04.0] He does not look up. The page does not turn.
Dialogue:
[00:00.6-00:01.8] SONAM (the blurred man in the mustard-yellow jacket, wide-eyed): "Only hay."
SFX: a log slumping in the stove.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-12 · 3.5초 · 자리 B

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 보리스, 난롯가

겹치는 대사: 4-13의 소남 [00:02.8-00:03.5] "He did. And the next day, and the day after."

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate in the firelight, leaning forward.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.6] He leans further in with the narrowed eyes of a retired professional.
[00:00.6-00:02.3] He asks.
[00:02.3-00:04.0] He waits for the answer, chin out.
Dialogue:
[00:00.6-00:02.3] BORIS (professional interest): "Did he check the bottom?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-13 · 3.5초 · 자리 A

만들 길이: 6초. 그림은 1초부터 4.5초까지 쓰고, 그 앞뒤의 대사는 앞뒤 컷 위에 깐다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.3] He nods.
[00:00.3-00:03.5] He answers, counting the days off on his fingers.
[00:03.5-00:04.0] He runs out of fingers.
[00:04.0-00:05.1] He opens both hands, helpless.
[00:05.1-00:06.0] He lets them drop.
Dialogue:
[00:00.3-00:03.5] SONAM (patient): "He did. And the next day, and the day after."
[00:04.0-00:05.1] SONAM (helpless): "Only hay."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-14 · 3.5초 · 자리 B

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 보리스, 난롯가

겹치는 대사: 4-13의 소남 [00:00.0-00:00.6] "Only hay."

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate in the firelight, leaning forward.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:01.0] He grunts, dissatisfied.
[00:01.0-00:01.8] He checks over his shoulder and lowers his head.
[00:01.8-00:03.1] He whispers, hopeful.
[00:03.1-00:04.0] He waits.
Dialogue:
[00:01.8-00:03.1] BORIS (hushed, one last idea): "Inside the saddle?"
SFX: a deep grunt.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-15 · 2.5초 · 자리 C

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 소남, 보리스, 난롯가

```text
Camera: Handheld two-shot, 50mm lens, low and close, like a third man sharing the secret.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) lean toward each other in front of the stove, their faces an arm's length apart.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.6] Sonam closes his eyes.
[00:00.6-00:01.6] He shakes his head with deep regret.
[00:01.6-00:04.0] Boris sags.
Dialogue:
[00:00.6-00:01.6] SONAM (sorry for him): "There too."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-16 · 4.75초 · 자리 B

만들 길이: 6초. 앞의 4.75초만 쓴다.

참조: 보리스, 난롯가

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge. The camera waits as long as Boris does.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate with his arms folded, staring into the fire, beaten and professionally impressed.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:02.8] He stares into the fire and thinks.
[00:02.8-00:03.9] He admits it.
[00:03.9-00:06.0] He goes on staring into the fire.
Dialogue:
[00:02.8-00:03.9] BORIS (grudging respect): "He's good."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-17 · 2.75초 · 자리 A

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right. Sonam gets up out of the frame; the camera tilts up late and finds his face.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.55] Sonam gets to his feet. His head leaves the top of the frame.
[00:00.55-00:01.45] The man in the foreground asks. The camera tilts up after Sonam.
[00:01.45-00:04.0] Sonam stretches both arms and yawns, in no hurry at all.
Dialogue:
[00:00.55-00:01.45] BORIS (the huge man in sheepskin, face not seen, impatient): "So?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-18 · 2.5초 · 자리 C

만들 길이: 4초. 그림은 앞의 2.5초만 쓰고, 대사는 3.4초까지 다음 컷 위에 깐다.

참조: 소남, 보리스, 난롯가

```text
Camera: Handheld two-shot, 50mm lens, low and close, like a third man sharing the secret. Sonam is on his feet, so the frame cuts him off at the chest: only his hand and his knee can be seen.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in front of the stove, his face above the top of the frame. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate beside him, staring at his hand.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.3] Sonam holds his flat hand level with his own kneecap.
[00:00.3-00:03.4] He speaks, enjoying his power. The hand stays exactly where it is.
[00:03.4-00:04.0] The hand pats the knee.
Dialogue:
[00:00.3-00:03.4] SONAM (enjoying his power): "The rest, when the snow comes up to here."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-19 · 1.5초 · 자리 B

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 보리스, 난롯가

겹치는 대사: 4-18의 소남 [00:00.0-00:00.9] "The rest, when the snow comes up to here."

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate in the firelight, looking up.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:00.7] He understands that there will be no more tonight.
[00:00.7-00:01.5] He throws both arms into the air in outrage.
[00:01.5-00:04.0] He lets them fall on his knees.
No spoken words.
SFX: Boris groans in protest.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 4-20 · 1.5초 · 자리 D

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 빅터, 난롯가

```text
Camera: Handheld shot, 100mm lens, from far back, through the gap between two blurred men by the stove.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits against the wall at the edge of the firelight, a small cloth-bound notebook on his knee. Two men by the stove, one in sheepskin and one in a mustard-yellow jacket, blur both sides of the frame.
Setting: the lived-in corner of a steel warehouse at night, an iron wood stove, a low wooden table, an oil lantern, bunks, snow falling past one small frosted window.
Action:
[00:00.0-00:01.5] He has raised his head and is looking straight at the men by the stove. He had been listening.
[00:01.5-00:04.0] He lowers his eyes to the page.
No spoken words.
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

### 5-02 · 3.5초

만들 길이: 6초. 그림은 앞의 3.5초만 쓰고, 대사는 4.8초까지 다음 컷 위에 깐다.

참조: 하다드, 난롯가, 소남

```text
Camera: Handheld medium-wide shot, 35mm lens, low, over the woolly back of a yak lying by the door. The camera flinches when the box lands.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands at the low table with a white vaccine cooler. A man in a mustard-yellow jacket sits on a crate on the far side of it. A yak lies on the floor in the foreground.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.8] Haddad drops the cooler onto the table with a thump.
[00:01.0-00:04.8] Haddad speaks, out of breath, looking around at the yak without surprise.
[00:04.8-00:06.0] Haddad rubs both shoulders where the straps were.
Dialogue:
[00:01.0-00:04.8] HADDAD (blunt, out of breath): "I need to borrow some electricity. I've got vaccines to freeze."
SFX: cooler thumping on wood.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-03 · 4초 · 자리 B

참조: 소남, 보리스, 난롯가

겹치는 대사: 5-02의 하다드 [00:00.0-00:01.3] "I need to borrow some electricity. I've got vaccines to freeze."

```text
Camera: Handheld two-shot, 50mm lens, past the black stovepipe, which splits the frame between the two men.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits on a crate on the left of the stovepipe, a low table covered with tin plates in front of him. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands on the right with a kettle in his hand.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:01.3] Boris stares at the visitor, the kettle forgotten in his hand.
[00:01.3-00:01.9] Sonam jumps up and sweeps the tin plates aside with his arm.
[00:01.9-00:03.6] He answers, delighted.
[00:03.6-00:04.0] Boris has not moved.
Dialogue:
[00:01.9-00:03.6] SONAM (delighted): "Take all you like, Doctor."
SFX: tin plates sliding on wood.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-04 · 2초 · 자리 A

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 하다드, 난롯가

겹치는 대사: 5-05의 보리스 [00:01.3-00:02.0] "A brain surgeon? Up here?"

```text
Camera: Handheld close-up, 100mm lens, from beside the stove, slightly low and off to one side.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) bends to the open door of an iron stove, an unlit cigarette between the lips.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:01.2] Haddad lights the cigarette from the fire.
[00:01.2-00:02.0] Haddad straightens up and breathes in.
[00:02.0-00:04.0] Smoke curls across the firelight.
No spoken words. Nobody on screen moves their lips.
SFX: cigarette crackle.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-05 · 2.5초 · 자리 B

만들 길이: 4초. 그림은 1초부터 3.5초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 보리스, 소남, 난롯가

겹치는 대사: 5-06의 하다드 [00:03.1-00:03.5] "There was a war. I operated on both sides."

```text
Camera: Handheld two-shot, 50mm lens, past the black stovepipe, which splits the frame between the two men.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands on the left of the stovepipe and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) on the right, a kettle forgotten in his hand.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.3] Boris stares at the visitor.
[00:00.3-00:02.1] He asks, incredulous.
[00:02.1-00:04.0] He stands frozen. Beside him Sonam beams, as proud as if it were his own story.
Dialogue:
[00:00.3-00:02.1] BORIS (incredulous): "A brain surgeon? Up here?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-06 · 5.25초 · 자리 A

만들 길이: 8초. 그림은 0.7초부터 5.95초까지 쓰고, 그 앞뒤의 대사는 앞뒤 컷 위에 깐다.

참조: 하다드, 난롯가

```text
Camera: Handheld close-up, 100mm lens, from beside the stove, slightly low and off to one side.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands by the stove, firelight in both eyes, a lit cigarette between two fingers, a worn silver cigarette case in the other hand.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.3] Haddad breathes out smoke.
[00:00.3-00:03.3] Haddad answers, dry.
[00:03.3-00:03.9] Haddad snaps the cigarette case shut.
[00:03.9-00:05.1] A long stream of smoke.
[00:05.1-00:07.5] Haddad speaks through the smoke.
[00:07.5-00:08.0] Haddad looks from one listener to the other.
Dialogue:
[00:00.3-00:03.3] HADDAD (dry): "There was a war. I operated on both sides."
[00:05.1-00:07.5] HADDAD (deadpan): "So both armies came to arrest me."
SFX: silver cigarette case snapping shut, a long exhale.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-07 · 2초 · 자리 B

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 소남, 보리스, 난롯가

겹치는 대사: 5-06의 하다드 [00:00.0-00:01.55] "So both armies came to arrest me."

```text
Camera: Handheld two-shot, 50mm lens, past the black stovepipe, which splits the frame between the two men.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands on the left of the stovepipe and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) on the right, a kettle forgotten in his hand.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:01.0] Sonam and Boris listen.
[00:01.0-00:02.0] They turn their heads and look at each other.
[00:02.0-00:04.0] Neither of them knows what to say.
No spoken words. Nobody on screen moves their lips.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-08 · 1.75초 · 자리 A

만들 길이: 4초. 그림은 앞의 1.75초만 쓰고, 대사는 2.45초까지 다음 컷 위에 깐다.

참조: 하다드, 난롯가

```text
Camera: Handheld close-up, 100mm lens, from beside the stove, slightly low and off to one side. The camera barely moves and lets the joke land.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands by the stove, firelight in both eyes, a lit cigarette between two fingers.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.05-00:02.45] A dry, lopsided half-smile, and the second half of the joke.
[00:02.45-00:04.0] The half-smile goes. Haddad takes another drag.
Dialogue:
[00:00.05-00:02.45] HADDAD (satisfied): "That's how you know you were fair."
SFX: cigarette crackle.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-09 · 1.5초 · 자리 B

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 보리스, 소남, 난롯가

겹치는 대사: 5-08의 하다드 [00:00.0-00:00.7] "That's how you know you were fair."

```text
Camera: Handheld two-shot, 50mm lens, past the black stovepipe, which splits the frame between the two men.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands on the left of the stovepipe and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) on the right, a kettle forgotten in his hand.
Setting: the lived-in corner of a steel warehouse, an iron wood stove, a low wooden table, crates and bunks, gray afternoon light from one small frosted window.
Action:
[00:00.0-00:00.7] Boris keeps his face straight with great effort.
[00:00.7-00:01.5] He snorts through his nose.
[00:01.5-00:04.0] His shoulders shake. Beside him Sonam grins.
No spoken words. Nobody on screen moves their lips.
SFX: one loud snort.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-10 · 4.75초

만들 길이: 6초. 앞의 4.75초만 쓴다.

참조: 하다드, 빅터, 난롯가

```text
Camera: Handheld medium shot, 50mm lens, following Haddad from behind across the room, arriving a step late and stopping over Haddad's shoulder.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) walks across the dim room. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate against the far wall, in shadow. One oil lamp burns on the low table beside him.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.7] Haddad walks past, notices the face in the shadow, and stops mid-step.
[00:00.7-00:01.7] Haddad crosses to Victor.
[00:01.7-00:02.3] Haddad takes his chin between two fingers and turns his scarred face toward the lamp, like someone reading a page.
[00:02.3-00:04.4] Haddad asks, clinical and curious.
[00:04.4-00:06.0] Haddad keeps hold of the chin.
Dialogue:
[00:02.3-00:04.4] HADDAD (curious, clinical): "Who stitched this? Vienna?"
SFX: footsteps stop on the wooden boards.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-11 · 4초 · 자리 C

참조: 빅터, 난롯가, 하다드

겹치는 대사: 5-12의 하다드 [00:03.65-00:04.0] "He pulled the mouth too tight. You can't even eat soup like this."

```text
Camera: Handheld close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate against the wall, his face turned into the lamplight, his eyes fixed on the opposite wall. A person in a quilted vest bends over him with one shoulder to the camera, a thumb at the tight, scarred corner of his mouth.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.25] The thumb tests the scar at the corner of his mouth.
[00:01.25-00:03.15] The person bending over him gives a verdict. Victor looks at the wall.
[00:03.15-00:04.0] The thumb presses the scar flat. He does not react.
Dialogue:
[00:01.25-00:03.15] HADDAD (the person in the quilted vest, face not seen, professional verdict): "Good hands. Frightened doctor."
SFX: cigarette crackle.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-12 · 4.25초 · 자리 D

만들 길이: 6초. 그림은 0.65초부터 4.9초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 하다드, 난롯가, 빅터

```text
Camera: Handheld close-up, 100mm lens, past the blurred dark-green shoulder of the man across from Haddad. When Haddad leans in, the camera catches up half a beat late.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) bends toward a man in a dark-green overcoat, a cigarette hanging from the lips. The man sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.3] Haddad narrows both eyes.
[00:00.3-00:04.8] Haddad leans in closer and speaks, annoyed on his behalf.
[00:04.8-00:06.0] Haddad lets go with a short shake of the head.
Dialogue:
[00:00.3-00:04.8] HADDAD (annoyed on his behalf): "He pulled the mouth too tight. You can't even eat soup like this."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-13 · 3.25초 · 자리 C

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 빅터, 난롯가, 하다드

```text
Camera: Handheld close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. The camera is almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate beside an oil lamp, no self-pity in his face. A person in a quilted vest sits in the near foreground with one shoulder to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.5] Victor looks straight ahead.
[00:01.5-00:02.9] He answers as if giving a measurement.
[00:02.9-00:04.0] He goes on looking at the wall.
Dialogue:
[00:01.5-00:02.9] VICTOR (plain fact): "I use a straw."
Ambient noise: near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-14 · 1.75초 · 자리 B

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 소남, 보리스, 난롯가

```text
Camera: Handheld two-shot, 50mm lens, past the black stovepipe, which splits the frame between the two men.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands on the left of the stovepipe and BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) on the right.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.0] Sonam's eyes go from side to side. He does not know whether he is allowed to laugh.
[00:00.6-00:01.75] Boris lowers his eyes to the floor.
[00:01.75-00:04.0] Nobody laughs.
No spoken words.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-15 · 4.5초

만들 길이: 6초. 앞의 4.5초만 쓴다.

참조: 하다드, 난롯가

```text
Camera: Handheld medium shot, 50mm lens, from beside the door frame, chasing the busy hands.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands at a steaming enamel basin on a crate, a cigarette in one hand.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.2] Haddad stubs out the cigarette.
[00:00.2-00:02.3] Haddad speaks and pushes up both sleeves.
[00:02.3-00:02.9] Both hands plunge into the water.
[00:02.9-00:04.3] Haddad speaks, scrubbing.
[00:04.3-00:06.0] Haddad keeps scrubbing, up to the elbows.
Dialogue:
[00:00.2-00:02.3] HADDAD (decided): "I'll loosen it. Half an hour."
[00:02.9-00:04.3] HADDAD (routine): "Three questions first."
SFX: a cigarette stubbed out, water splashing in an enamel basin.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-16 · 3.25초 · 자리 C

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 빅터, 난롯가

```text
Camera: Handheld close-up, 85mm lens, off-angle, with no one in the foreground. Victor is alone in the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands beside an oil lamp at the end of a low table, a crate behind him.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.2-00:02.5] Someone off-screen speaks over splashing water. He sits down on the crate.
[00:02.5-00:04.0] He puts both hands on his knees and waits.
Dialogue:
[00:00.2-00:02.5] HADDAD (off-screen, a husky, smoke-worn woman's voice, routine): "I ask everyone, so don't be offended."
SFX: water splashing off-screen.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-17 · 2.25초 · 자리 D

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 하다드, 난롯가, 빅터

```text
Camera: Handheld close-up, 100mm lens, past the blurred dark-green shoulder of the man across from Haddad.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits down at a low table by lamplight, a towel in both hands. A man in a dark-green overcoat sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.55] Haddad dries both hands.
[00:00.55-00:01.75] Haddad asks in the tone of someone filling in a form.
[00:01.75-00:04.0] Haddad waits for the answer.
Dialogue:
[00:00.55-00:01.75] HADDAD (routine, matter-of-fact): "What's your name?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-18 · 3초 · 자리 C

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 난롯가, 하다드

```text
Camera: Handheld close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. Nobody speaks, and the camera's small movements die down with the fire.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate beside an oil lamp, his eyes on the opposite wall. A person in a quilted vest sits in the near foreground with one shoulder to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.6] He does not answer. He looks at the wall.
[00:01.6-00:04.0] His lips part, and close again.
No spoken words.
SFX: the fire seems to go quiet.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-19 · 1.5초 · 자리 B

만들 길이: 4초. 앞의 1.5초만 쓴다.

참조: 보리스, 난롯가

```text
Camera: Handheld shot, 50mm lens, past the black stovepipe, which splits the frame. The left side is empty.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands on the right of the stovepipe, bent toward the stove with a log in his hands.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.5] He has stopped halfway. He does not put the log down.
[00:01.5-00:04.0] He does not breathe.
No spoken words.
Ambient noise: near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-20 · 5초

만들 길이: 6초. 앞의 5초만 쓴다.

참조: 빅터, 난롯가

주의: ‘Victor von Doom’이라는 이름은 모델의 저작권 필터에 걸릴 수 있다. 대체 대사: "Victor."

```text
Camera: Close-up, 85mm lens, very slow push-in, steady.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits beside an oil lamp and looks at no one.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:01.2] He looks past the person in front of him.
[00:01.2-00:03.1] He says the name quietly, as if it belonged to someone who had died.
[00:03.1-00:06.0] He hears it in the air.
Dialogue:
[00:01.2-00:03.1] VICTOR (quiet, unused to it): "Victor von Doom."
SFX: a single ember pops.
Ambient noise: near silence.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-21 · 2초 · 자리 D

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 하다드, 난롯가, 빅터

```text
Camera: Handheld close-up, 100mm lens, past the blurred dark-green shoulder of the man across from Haddad.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits at a low table by lamplight. A man in a dark-green overcoat sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.6] Haddad nods once, as if a box had been ticked.
[00:00.6-00:01.8] Haddad asks in the tone of someone filling in a form.
[00:01.8-00:04.0] Haddad waits.
Dialogue:
[00:00.6-00:01.8] HADDAD (routine, matter-of-fact): "What's today's date?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-22 · 2.25초 · 자리 C

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 난롯가, 하다드

```text
Camera: Handheld close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate beside an oil lamp, his eyes on the opposite wall. A person in a quilted vest sits in the near foreground with one shoulder to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.4] He looks at the wall.
[00:00.4-00:01.9] He answers at once.
[00:01.9-00:04.0] He waits for the next question.
Dialogue:
[00:00.4-00:01.9] VICTOR (prompt): "October nineteenth."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-23 · 1.75초 · 자리 D

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 하다드, 난롯가, 빅터

```text
Camera: Handheld close-up, 100mm lens, past the blurred dark-green shoulder of the man across from Haddad.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits at a low table by lamplight, choosing a curved needle from a small roll of instruments. A man in a dark-green overcoat sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.35] Haddad picks up a needle.
[00:00.35-00:01.45] Haddad asks in the tone of someone filling in a form, eyes on the needle.
[00:01.45-00:04.0] Haddad turns the needle in the light.
Dialogue:
[00:00.35-00:01.45] HADDAD (routine, matter-of-fact): "Are you afraid?"
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-24 · 2.75초 · 자리 C

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 빅터, 난롯가, 하다드

```text
Camera: Handheld close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. In the small pause before the answer the camera leans in a few centimeters.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate beside an oil lamp, his eyes on the opposite wall. A person in a quilted vest sits in the near foreground with one shoulder to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.9] A small pause.
[00:00.9-00:01.8] He answers, a fraction late.
[00:01.8-00:04.0] He goes on looking at the wall.
Dialogue:
[00:00.9-00:01.8] VICTOR (a fraction late): "No."
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-25 · 5초 · 자리 D

만들 길이: 8초. 그림은 앞의 5초만 쓰고, 대사는 5.95초까지 다음 컷 위에 깐다.

참조: 하다드, 난롯가, 빅터

```text
Camera: Handheld close-up, 100mm lens, past the blurred dark-green shoulder of the man across from Haddad. Focus starts on the flame and climbs to the eyes above it.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits at the low table, holding a curved surgical needle with forceps in the flame of a small spirit lamp. A man in a dark-green overcoat sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.65] The needle's tip begins to glow.
[00:00.65-00:02.35] Haddad speaks to the needle.
[00:02.35-00:04.25] Haddad turns the needle once more, then raises both eyes to the person across the table.
[00:04.25-00:05.95] Haddad speaks, not unkindly.
Dialogue:
[00:00.65-00:02.35] HADDAD (to the needle): "The first two are right."
[00:04.25-00:05.95] HADDAD (looking up, not unkind): "The third one's wrong."
SFX: soft hiss of a spirit flame.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-26 · 2.25초 · 자리 C

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 난롯가, 하다드

겹치는 대사: 5-25의 하다드 [00:00.0-00:00.95] "The third one's wrong."

```text
Camera: Handheld close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits on a crate beside an oil lamp, his eyes on the opposite wall. A person in a quilted vest sits in the near foreground with one shoulder to the camera.
Setting: the lived-in corner of a steel warehouse at dusk, an iron wood stove, a wooden table, one oil lamp, deep shadows.
Action:
[00:00.0-00:00.9] He listens, his eyes on the wall.
[00:00.9-00:01.6] For the first time his unscarred left eye turns to the person in front of him.
[00:01.6-00:04.0] He looks, and does not look away.
No spoken words. Nobody on screen moves their lips.
Ambient noise: wood stove ticking and crackling, snow-muffled quiet outside.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 5-27 · 6초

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
[00:00.6-00:02.0] VICTOR (off-screen, a low, dry male voice, reading): "Four people sick."
[00:03.0-00:06.2] VICTOR (off-screen, a low, dry male voice, a test question): "The next day. What color is the third well?"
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

### 8-01 · 3.25초

만들 길이: 6초. 그림은 앞의 3.25초만 쓰고, 대사는 4초까지 다음 컷 위에 깐다.

참조: 빅터, 책상

```text
Camera: Handheld medium shot, 50mm lens, from behind the monitor, its dark back blurred along the bottom of the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at a plank desk, both hands flat on the wood, his scarred face lit from below by an old green monochrome screen. Behind him rows of tiny green lights recede into darkness.
Action:
[00:00.0-00:00.6] He looks at the screen. The hum of the fans drops and deepens around him.
[00:00.6-00:04.0] He gives the order.
[00:04.0-00:06.0] He waits for the machine.
Dialogue:
[00:00.6-00:04.0] VICTOR (calm order): "No predictions yet. Find me the owner of this place."
SFX: the hum of the fans drops a tone and deepens.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-02 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 책상

겹치는 대사: 8-01의 빅터 [00:00.0-00:00.75] "No predictions yet. Find me the owner of this place."

겹치는 대사: 8-03의 빅터 [00:01.35-00:02.25] "The company is gone. The money is not."

```text
Camera: Handheld close shot, 85mm lens, over the shoulder, looking down at the keyboard.
Scene: The scarred hands of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) on the keyboard of an old computer, lines of green text reflected on their backs.
Setting: a plank desk in a dark steel warehouse, one oil lamp, rows of tiny green computer lights out of focus behind.
Action:
[00:00.0-00:02.25] The fingers type, fast and even, without one mistake.
[00:02.25-00:04.0] One finger presses the return key.
No spoken words. Nobody on screen moves their lips.
SFX: a heavy old keyboard.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-03 · 2.5초

만들 길이: 4초. 그림은 1.2초부터 3.7초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 빅터, 책상

```text
Camera: Handheld medium shot, 50mm lens, from behind the monitor, its dark back blurred along the bottom of the frame, close enough to see his eyes move.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands at a plank desk, both hands on a keyboard, his scarred face lit from below by an old green monochrome screen. Behind him rows of tiny green lights recede into darkness.
Action:
[00:00.0-00:00.3] His eyes follow a line across the screen.
[00:00.3-00:03.1] He explains, in no hurry, eyes still on the screen.
[00:03.1-00:04.0] He reads on.
Dialogue:
[00:00.3-00:03.1] VICTOR (dry certainty): "The company is gone. The money is not."
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-04 · 6초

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

### 8-05 · 3.25초

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 빅터, 소남, 창고 통로(켜짐)

```text
Camera: Handheld two-shot, 85mm lens, from across the floor. The camera is watching Sonam and slides over to Victor late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) feeds a yak from his hand on the open floor in front of the computer racks. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) walks up to him from the right.
Setting: an aisle between towering racks of running computers in a huge steel warehouse, tens of thousands of tiny green lights, hay and yaks on the concrete floor.
Action:
[00:00.0-00:00.8] Sonam holds out hay to the yak. A scarred, open hand comes into the frame.
[00:00.8-00:02.9] Victor asks, his palm still open.
[00:02.9-00:04.0] Sonam looks puzzled.
Dialogue:
[00:00.8-00:02.9] VICTOR (formal): "Engineer. Your contract, please."
SFX: a yak chewing hay.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-06 · 2.75초

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 소남, 창고 통로(켜짐)

```text
Camera: Handheld close shot, 50mm lens, going down with the hard hat and looking into its lining.
Scene: The oil-stained hands of SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) take hold of the brim of the sticker-covered hard hat.
Setting: an aisle between towering racks of running computers in a huge steel warehouse, tens of thousands of tiny green lights, hay and yaks on the concrete floor.
Action:
[00:00.0-00:00.9] He takes the hat off and turns it over.
[00:00.9-00:02.75] He pulls a much-folded, grease-stained paper out of the lining.
[00:02.75-00:04.0] He unfolds it.
No spoken words.
SFX: stiff paper unfolding.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-07 · 4초

참조: 빅터, 책상

```text
Camera: Handheld close shot over Victor's shoulder, 85mm lens, the tip of the pen in focus.
Scene: The scarred hands of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) at a plank desk: a sheet of paper, and a blue pen whose cap is covered in tooth marks.
Setting: a plank desk in a dark steel warehouse, one oil lamp, rows of tiny green computer lights out of focus behind.
Action:
[00:00.0-00:01.4] The pen writes a neat column of figures.
[00:01.4-00:02.9] He murmurs the total.
[00:02.9-00:04.0] He underlines it once.
Dialogue:
[00:01.4-00:02.9] VICTOR (to himself): "Twenty-eight months."
SFX: pen nib scratching.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-08 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 책상

```text
Camera: Handheld close-up, 85mm lens, low, from across the desk.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) bends over a plank desk, lamplight on his scarred face, his eyes on a sheet of paper.
Setting: a plank desk in a dark steel warehouse, one oil lamp, rows of tiny green computer lights out of focus behind.
Action:
[00:00.0-00:00.6] He thinks.
[00:00.6-00:01.8] He adds two words.
[00:01.8-00:04.0] The sum is right. Something in his face settles.
Dialogue:
[00:00.6-00:01.8] VICTOR (after a thought): "With interest."
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-09 · 1.75초

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 책상, 빅터

```text
Camera: Handheld extreme close-up, 100mm lens. Focus arrives a moment after the finger does.
Scene: The keyboard of an old computer in green light, one large key in the middle of the frame.
Action:
[00:00.0-00:00.8] A scarred finger comes down onto the key, out of focus.
[00:00.8-00:01.2] Focus catches it. The key goes down.
[00:01.2-00:04.0] The finger stays where it is.
No spoken words.
SFX: one decisive key press.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-10 · 8초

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

### 8-11 · 4초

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

### 8-12 · 8초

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

### 8-13 · 4초 · 자리 A

참조: 빅터, 책상

따로 녹음: 신시아 [00:02.4-00:03.4] "Wrong."

```text
Camera: Handheld close-up, 85mm lens, off-angle from outside the doorway, green machine lights soft behind Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the open doorway of a dark warehouse, looking out at the snow.
Setting: the open doorway of a steel warehouse at blue dusk, snow outside, thousands of tiny green computer lights in the dark behind.
Action:
[00:00.0-00:01.8] There is something close to contentment around his eyes. His mouth cannot smile, but it has loosened a little.
[00:01.8-00:02.4] A loudspeaker crackles above his head.
[00:02.4-00:03.4] It speaks. His face closes.
[00:03.4-00:04.0] He goes on looking at the snow.
No spoken words. Nobody on screen moves their lips.
SFX: loudspeaker crackle.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-14 · 3.25초 · 자리 B

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 책상

따로 녹음: 신시아 [00:00.1-00:02.9] "Someone else's account. No permission."

```text
Camera: Close-up, 85mm lens, slightly low angle, locked off. The camera does not move.
Scene: An old gray horn loudspeaker bolted under a rusted steel beam, a rim of frost on its edge, a thread of cobweb hanging in front of the cone.
Action:
[00:00.1-00:02.9] The cobweb trembles as the voice speaks.
[00:02.9-00:04.0] It hangs still.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-15 · 4.25초 · 자리 A

만들 길이: 6초. 그림은 앞의 4.25초만 쓰고, 대사는 5.65초까지 다음 컷 위에 깐다.

참조: 빅터

```text
Camera: Handheld close-up, 85mm lens, off-angle from outside the doorway, green machine lights soft behind Victor.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in the doorway between blue snow light and green machine light, looking out.
Setting: the open doorway of a steel warehouse at blue dusk, snow outside, thousands of tiny green computer lights in the dark behind.
Action:
[00:00.0-00:00.55] He does not turn around.
[00:00.55-00:05.65] He answers, reasonable and almost cheerful, and does not hear the lightness in his own voice.
[00:05.65-00:06.0] He waits for the reply.
Dialogue:
[00:00.55-00:05.65] VICTOR (reasonable, almost cheerful): "I took it from the owner and gave it to the man who did the work."
SFX: the hum of the fans rising a little.
Ambient noise: low steady hum of thousands of cooling fans, yaks breathing.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-16 · 2.5초 · 자리 C

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 빅터, 골짜기와 창고

겹치는 대사: 8-15의 빅터 [00:00.0-00:01.4] "I took it from the owner and gave it to the man who did the work."

```text
Camera: Wide shot, 50mm lens, from far out in the snow, locked off.
Scene: The end of a long corrugated-steel warehouse in blue dusk, seen across a snowfield. In its one open doorway, against faint green light, VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands, very small. A gray loudspeaker hangs from the beam above his head.
Action:
[00:00.0-00:01.4] He is too far away for his face to be seen.
[00:01.4-00:04.0] He does not move. No answer comes.
No spoken words. Nobody on screen moves their lips.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 8-17 · 4초 · 자리 B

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

### 8-18 · 8초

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

### 10-01 · 3.5초 · 자리 D

만들 길이: 6초. 앞의 3.5초만 쓴다.

참조: 소남, 보리스, 빅터, 책상, 전구와 종

겹치는 대사: 10-02의 빅터 [00:00.8-00:03.5] "Every time Zero rewrites itself, Cynthia reads it first."

```text
Camera: Handheld wide shot, 35mm lens, side-on from across the floor. The camera starts on the unlit lamp and comes down to Victor half a beat after he starts to speak.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a plank desk, wiring up an old railway signal lamp that hangs from a steel beam; its round red lens is as big as a watermelon, dark and unlit. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds the ladder. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below, looking up, hands behind his back.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.8] Sonam twists a wire. The ladder creaks.
[00:00.8-00:04.2] Victor explains the rule.
[00:04.2-00:06.0] Sonam works on, one wire between his teeth.
Dialogue:
[00:00.8-00:04.2] VICTOR (laying out a protocol): "Every time Zero rewrites itself, Cynthia reads it first."
SFX: ladder creaking, pliers twisting wire.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-02 · 4초 · 자리 A

만들 길이: 8초. 그림은 3초부터 7초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 빅터, 전구와 종, 책상

```text
Camera: Handheld close-up, 85mm lens, the rim of a big dark lamp blurred along the top of the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below the lamp with his hands behind his back, looking up.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.3] He looks up at the lamp.
[00:00.3-00:03.7] He explains the rule without a pause, like something decided long ago.
[00:03.7-00:04.5] He lets it stand.
[00:04.5-00:06.7] He finishes. He does not raise his voice.
[00:06.7-00:08.0] He goes on looking up.
Dialogue:
[00:00.3-00:03.7] VICTOR (laying out a protocol): "Every time Zero rewrites itself, Cynthia reads it first."
[00:04.5-00:06.7] VICTOR (absolute): "If Cynthia says stop, we stop."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-03 · 3.5초 · 자리 C

만들 길이: 8초. 그림은 앞의 3.5초만 쓰고, 대사는 6.2초까지 다음 컷 위에 깐다.

참조: 보리스, 책상, 빅터

```text
Camera: Handheld medium shot, 50mm lens, from the far side of the desk.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds a wooden ladder with both hands and squints up at something above the camera.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.1] He tilts his head one way, then the other.
[00:01.1-00:02.4] He asks, suspicious.
[00:02.4-00:03.0] He waits.
[00:03.0-00:06.2] Someone off-screen explains. He listens, still looking up.
[00:06.2-00:08.0] He nods slowly.
Dialogue:
[00:01.1-00:02.4] BORIS (suspicious): "And the watermelon?"
[00:03.0-00:06.2] VICTOR (off-screen, a low, dry male voice, patient): "It lights when there is no time to read."
SFX: ladder creaking.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-04 · 3.25초

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 전구와 종, 책상

겹치는 대사: 10-03의 빅터 [00:00.0-00:02.7] "It lights when there is no time to read."

```text
Camera: Close-up, 85mm lens, from directly below, locked off.
Scene: The round, deep-red glass lens of an old railway signal lamp, as big as a watermelon, dark and unlit, hanging from a steel beam. Three tiny upturned faces are reflected in the glass.
Action:
[00:00.0-00:04.0] The dark glass hangs still. The three tiny faces look up at it.
No spoken words. Nobody on screen moves their lips.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-05 · 5.25초 · 자리 A

만들 길이: 6초. 앞의 5.25초만 쓴다.

참조: 빅터, 전구와 종

```text
Camera: Handheld close-up, 85mm lens, the rim of a big dark lamp blurred along the top of the frame. The camera closes in slowly on his left eye.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) looks up. The big dark round lens of an unlit lamp is reflected, tiny, in his unscarred left eye.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.95] He looks at the lamp.
[00:00.95-00:04.35] He speaks, remembering someone. The scarred corner of his mouth moves a little.
[00:04.35-00:06.0] He goes on looking.
Dialogue:
[00:00.95-00:04.35] VICTOR (remembering someone): "A friend told me to use a bigger red light."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-06 · 4.75초 · 자리 B

만들 길이: 6초. 앞의 4.75초만 쓴다.

참조: 소남, 전구와 종

```text
Camera: Handheld low-angle medium shot, 50mm lens, from the floor, looking up the ladder.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a big unlit railway signal lamp.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.0] He digs in his jacket pocket.
[00:01.0-00:01.4] He pulls out a dented brass yak bell by its leather strap. It clanks once, dully.
[00:01.4-00:04.4] He dangles it in the air and asks, hopeful.
[00:04.4-00:06.0] He raises his eyebrows, waiting.
Dialogue:
[00:01.4-00:04.4] SONAM (helpful): "Want a bell with it? The kind yaks wear."
SFX: one dull clank of a small brass bell.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-07 · 2.5초 · 자리 C

만들 길이: 4초. 그림은 앞의 2.5초만 쓰고, 대사는 3.35초까지 다음 컷 위에 깐다.

참조: 보리스, 책상, 소남

```text
Camera: Handheld medium shot, 50mm lens, from the far side of the desk.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds a wooden ladder with both hands and squints up at something above the camera.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.35] He looks up at the man on the ladder.
[00:00.35-00:03.35] The man above him, off-screen, makes his case. Boris nods: not a bad idea.
[00:03.35-00:04.0] He looks across at the man beside him, off-screen.
Dialogue:
[00:00.35-00:03.35] SONAM (off-screen, a bright, quick male voice, practical): "Just a light, you could sleep right through it."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-08 · 3초 · 자리 A

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 전구와 종

겹치는 대사: 10-07의 소남 [00:00.0-00:00.85] "Just a light, you could sleep right through it."

```text
Camera: Handheld close-up, 85mm lens, the rim of a big dark lamp blurred along the top of the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below the lamp, looking up at something small off-screen and at nothing else.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.05] He does not take his eyes off it.
[00:01.05-00:02.45] He answers a little too quickly.
[00:02.45-00:04.0] He is still looking at it.
Dialogue:
[00:01.05-00:02.45] VICTOR (too quick): "The light is enough."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-09 · 3.25초 · 자리 B

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 소남, 전구와 종

```text
Camera: Handheld low-angle medium shot, 50mm lens, from the floor, looking up the ladder.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a big unlit railway signal lamp, a small dented brass bell hanging from his fingers by its leather strap.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:00.65] He looks down, surprised.
[00:00.65-00:02.75] He makes his case, reasonable.
[00:02.75-00:04.0] He waits, the bell turning on its strap.
Dialogue:
[00:00.65-00:02.75] SONAM (reasonable): "It's noise that wakes people up."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-10 · 3초 · 자리 A

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 빅터, 전구와 종

```text
Camera: Handheld close-up, 85mm lens, the rim of a big dark lamp blurred along the top of the frame. The camera is almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below the lamp, looking up at something small off-screen.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.5] He does not answer. His eyes do not move.
[00:01.5-00:04.0] His jaw is tight.
No spoken words.
SFX: the hum of the fans sinking away.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-11 · 4초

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

### 10-12 · 3.5초 · 자리 A

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 빅터, 전구와 종

```text
Camera: Handheld close-up, 85mm lens, the rim of a big dark lamp blurred along the top of the frame.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below the lamp, looking at nothing.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.0] He comes back from somewhere far away. His jaw is tight.
[00:01.0-00:02.7] He speaks, very low and final.
[00:02.7-00:04.0] He gives no reason.
Dialogue:
[00:01.0-00:02.7] VICTOR (final, almost a plea): "The light is enough."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-13 · 2.5초 · 자리 B

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 소남, 전구와 종

```text
Camera: Handheld low-angle medium shot, 50mm lens, from the floor, looking up the ladder.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a big unlit railway signal lamp, a small dented brass bell hanging from his fingers by its leather strap.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.0] He studies the man below him for a moment.
[00:01.0-00:01.5] He shrugs.
[00:01.5-00:02.5] He drops the bell back into his jacket pocket. It clinks.
[00:02.5-00:04.0] He picks up his pliers.
No spoken words.
SFX: a brass bell clinking into a pocket.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 10-14 · 2초 · 자리 D

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 소남, 보리스, 빅터, 책상, 전구와 종

```text
Camera: Handheld wide shot, 35mm lens, side-on from across the floor. The camera stays on the lamp after the people have turned away.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands high on a ladder beside a plank desk, wiring up an old railway signal lamp that hangs from a steel beam; its round red lens is as big as a watermelon, dark and unlit. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) holds the ladder. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands below, looking up, hands behind his back.
Setting: a plank desk at the end of a steel warehouse aisle, an old beige printer, a neat stack of printed paper, tall racks of tiny green lights behind.
Action:
[00:00.0-00:01.0] All three go back to what they were doing. Victor turns to the desk.
[00:01.0-00:04.0] The unlit lamp hangs over their heads.
No spoken words.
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

### 11-04 · 3.5초

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 보리스, 책상

```text
Camera: Handheld medium-wide shot, 35mm lens, from beside the desk, watching Boris wade in.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) wades through knee-deep printed paper with a steaming bowl of soup in both hands.
Setting: a plank desk in a steel warehouse, an old beige printer, one oil lamp, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.2] He pushes through the paper.
[00:01.2-00:02.9] He asks, gentle for once.
[00:02.9-00:04.0] He stops beside the desk.
Dialogue:
[00:01.2-00:02.9] BORIS (gentle for once): "How far have you read?"
SFX: legs pushing through deep paper.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-05 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 빅터, 책상

```text
Camera: Handheld medium close-up, 50mm lens. Beside Victor an old printer works on, out of focus.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, sits at a plank desk, reading a printed page.
Setting: a plank desk in a steel warehouse, an old beige printer, one oil lamp, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.3] He reads.
[00:00.3-00:01.8] He answers without raising his eyes.
[00:01.8-00:04.0] His finger moves on to the next line.
Dialogue:
[00:00.3-00:01.8] VICTOR (still reading): "November twentieth."
SFX: the printer going on and on.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-06 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 보리스, 책상

```text
Camera: Handheld close-up, 85mm lens, going down with the bowl and coming back up to Boris's face late.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) bends down beside a plank desk with a steaming bowl of soup in both hands.
Setting: a plank desk in a steel warehouse, an old beige printer, one oil lamp, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.25] He sets the bowl down on the paper.
[00:00.25-00:01.45] He asks, carefully. The camera comes up to his face.
[00:01.45-00:04.0] He looks at the man behind the desk and waits.
Dialogue:
[00:00.25-00:01.45] BORIS (careful): "And what's today?"
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 11-07 · 6초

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

겹치는 대사: 13-01의 빅터 [00:00.0-00:01.4] "The lake is coming down. Fifteen minutes."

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

겹치는 대사: 13-03의 소남 [00:00.0-00:00.75] "I'll empty the river! Give the water somewhere to go!"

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
Scene: Inside a tiny stone power station at night, one bare bulb swinging from the ceiling, a green turbine, a rusty iron floodgate lever as tall as a man at the back.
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
Scene: SONAM (wiry Himalayan man, 37, long wool underwear, unlaced boots, white hard hat covered in cartoon stickers) hangs his whole weight on a rusty iron floodgate lever as tall as a man in a tiny stone power station, one bare bulb swinging above him.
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
[00:00.4-00:03.4] BORIS (off-screen, a huge, gravelly male voice, bellowing, echoing across the valley): "Up! Everybody up! Get up the hill!"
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
Scene: SONAM (wiry Himalayan man, 37, long wool underwear, unlaced boots, white hard hat covered in cartoon stickers) kneels alone on the wet floor of a tiny stone power station, holding a tall, rusty iron floodgate lever down with both arms.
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

### 17-01 · 3초 · 자리 D

만들 길이: 6초. 그림은 앞의 3초만 쓰고, 대사는 4.4초까지 다음 컷 위에 깐다.

참조: 하다드, 빅터, 책상, 전구와 종

```text
Camera: Handheld low-angle shot, 28mm lens, from the level of the paper on the floor.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a plank desk, furious. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands behind the desk. A big unlit railway signal lamp hangs above it.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.8] Haddad stabs a finger up at the lamp.
[00:00.8-00:02.0] Haddad shouts.
[00:02.0-00:02.4] The shout echoes off the steel.
[00:02.4-00:04.4] Haddad shouts again, the arm still up.
[00:04.4-00:06.0] The arm drops.
Dialogue:
[00:00.8-00:02.0] HADDAD (furious): "Hang a bell!"
[00:02.4-00:04.4] HADDAD (furious): "That's all you have to do!"
SFX: paper scattering underfoot, an echo off steel walls.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-02 · 5초 · 자리 B

만들 길이: 6초. 앞의 5초만 쓴다.

참조: 빅터, 책상, 하다드

겹치는 대사: 17-01의 하다드 [00:00.0-00:01.4] "That's all you have to do!"

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.4] He takes the shouting without moving.
[00:01.4-00:02.7] He waits until the echo has died away.
[00:02.7-00:04.7] He answers, patient.
[00:04.7-00:06.0] His eyes go to the printer.
Dialogue:
[00:02.7-00:04.7] VICTOR (patient): "A bell rings for one thing."
SFX: an echo dying away between steel walls.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-03 · 2초

만들 길이: 4초. 앞의 2초만 쓴다.

참조: 책상

겹치는 대사: 17-04의 빅터 [00:00.1-00:02.0] "Zero sees ten thousand a night. I read one of them."

```text
Camera: Close-up, 50mm lens, locked off. The camera does not move.
Scene: An old beige industrial printer on a wooden box, printed paper heaped around it.
Action:
[00:00.0-00:01.6] It clatters and pushes out the next sheet.
[00:01.6-00:04.0] The sheet drops onto the heap. Another one is already coming.
No spoken words. Nobody on screen moves their lips.
SFX: printer clattering.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-04 · 2.5초 · 자리 B

만들 길이: 6초. 그림은 2.2초부터 4.7초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 빅터, 책상, 하다드

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. The camera rises with the sheet of paper, a little late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.3] He looks down at the paper around him.
[00:00.3-00:04.2] He explains, patient.
[00:02.4-00:03.4] He picks up a single sheet and holds it in front of him.
[00:04.2-00:06.0] He looks at the sheet.
Dialogue:
[00:00.3-00:04.2] VICTOR (patient): "Zero sees ten thousand a night. I read one of them."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-05 · 3초 · 자리 D

만들 길이: 6초. 그림은 앞의 3초만 쓰고, 대사는 4.1초까지 다음 컷 위에 깐다.

참조: 빅터, 책상, 하다드

```text
Camera: Handheld low-angle shot, 28mm lens, from the level of the paper on the floor.
Scene: Printed paper, knee-deep, runs from wall to wall down the whole length of a dim warehouse aisle. VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands in it, looking down over it as if it were a crowd of people. A gray-haired person in a quilted vest stands facing him.
Action:
[00:00.1-00:04.1] He speaks, level, his eyes moving from sheet to sheet.
[00:04.1-00:06.0] One sheet slides down the heap.
Dialogue:
[00:00.1-00:04.1] VICTOR (level): "The other nine thousand, nine hundred and ninety-nine have people in them."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-06 · 3초 · 자리 A

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 하다드, 책상

겹치는 대사: 17-05의 빅터 [00:00.0-00:01.1] "The other nine thousand, nine hundred and ninety-nine have people in them."

겹치는 대사: 17-07의 빅터 [00:01.5-00:03.0] "They die because I read too slowly."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from the other side of the desk.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a plank desk, an unlit cigarette between two nicotine-stained fingers.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.4] Haddad listens, jaw set.
[00:01.4-00:03.0] Both eyes go down, unwillingly, to the paper underfoot.
[00:03.0-00:04.0] Haddad shifts one boot off a sheet.
No spoken words. Nobody on screen moves their lips.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-07 · 1.5초 · 자리 B

만들 길이: 4초. 그림은 1.8초부터 3.3초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 빅터, 책상, 하다드

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.3] He does not look up.
[00:00.3-00:02.8] He speaks, perfectly level.
[00:02.8-00:04.0] His face does not change.
Dialogue:
[00:00.3-00:02.8] VICTOR (level): "They die because I read too slowly."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-08 · 4.75초 · 자리 A

만들 길이: 8초. 그림은 앞의 4.75초만 쓰고, 대사는 6.8초까지 다음 컷 위에 깐다.

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from the other side of the desk. The camera gives ground as Haddad comes closer.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a plank desk, an unlit cigarette between two nicotine-stained fingers.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.3] Haddad takes a step forward through the paper.
[00:00.3-00:04.1] Haddad counts on the fingers of the same hand, sharp.
[00:04.1-00:04.5] The hand opens.
[00:04.5-00:06.8] Haddad speaks more softly.
[00:06.8-00:08.0] Haddad waits for it to sink in.
Dialogue:
[00:00.3-00:04.1] HADDAD (sharp): "The lake killed them. War does it. Hunger does it."
[00:04.5-00:06.8] HADDAD (softer): "Not you, reading slowly."
SFX: paper crumpling underfoot.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-09 · 7.25초 · 자리 B

만들 길이: 8초. 앞의 7.25초만 쓴다.

참조: 빅터, 책상, 하다드

겹치는 대사: 17-08의 하다드 [00:00.0-00:02.05] "Not you, reading slowly."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. The camera is almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands completely still behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:02.05] He listens.
[00:02.05-00:03.2] The printer behind him stops.
[00:03.2-00:03.85] He does not even shake his head.
[00:03.85-00:06.85] He answers as if stating a law of physics.
[00:06.85-00:08.0] He has nothing to add.
Dialogue:
[00:03.85-00:06.85] VICTOR (certain): "If I could have stopped it, I killed them."
SFX: an old printer clattering, then stopping.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-10 · 4.5초 · 자리 A

만들 길이: 8초. 그림은 앞의 4.5초만 쓰고, 대사는 6.3초까지 다음 컷 위에 깐다.

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from the other side of the desk.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands in front of a desk, an unlit cigarette between the lips, a lighter in one hand.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.2] Haddad strikes the lighter and lifts the flame.
[00:01.2-00:02.6] Haddad looks at the small flame and thinks better of it.
[00:02.6-00:06.3] Haddad takes the cigarette out of the mouth and speaks, dry and tired.
[00:06.3-00:08.0] The flame is still burning.
Dialogue:
[00:02.6-00:06.3] HADDAD (dry, tired): "If every doctor thought like that, the hospitals would be empty."
SFX: lighter striking.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-11 · 2.5초

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 하다드

겹치는 대사: 17-10의 하다드 [00:00.0-00:01.8] "If every doctor thought like that, the hospitals would be empty."

```text
Camera: Handheld extreme close-up, 85mm lens, coming down with the hand a little late.
Scene: A lean, nicotine-stained hand holds a burning lighter, an unlit cigarette caught between two fingers.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.3] The small flame burns.
[00:01.3-00:01.7] The thumb snaps the lid shut.
[00:01.7-00:04.0] The cigarette is still unlit.
No spoken words. Nobody on screen moves their lips.
SFX: a lighter lid clicking shut.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-12 · 4.5초 · 자리 C

만들 길이: 8초. 그림은 앞의 4.5초만 쓰고, 대사는 6.8초까지 다음 컷 위에 깐다.

참조: 하다드, 빅터, 책상, 전구와 종

```text
Camera: Handheld two-shot in profile, 50mm lens, from the side, a big unlit railway signal lamp hanging between the two at the top of the frame.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) face each other across a plank desk in a sea of printed paper.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.4] Neither of them speaks. Behind them an old printer starts up.
[00:01.4-00:02.4] Haddad taps one temple with two fingers.
[00:02.4-00:06.8] Haddad asks, incredulous.
[00:06.8-00:08.0] Victor does not deny it.
Dialogue:
[00:02.4-00:06.8] HADDAD (incredulous): "So I'm to open a healthy head and plug it into a machine."
SFX: an old printer starting up.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-13 · 6.5초 · 자리 B

만들 길이: 8초. 그림은 앞의 6.5초만 쓰고, 대사는 7.3초까지 다음 컷 위에 깐다.

참조: 빅터, 책상, 하다드

겹치는 대사: 17-12의 하다드 [00:00.0-00:02.3] "So I'm to open a healthy head and plug it into a machine."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest. When Victor leans in, the camera gives him room half a beat late.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:02.3] He listens. It was meant as mockery, but a light comes into his unscarred left eye.
[00:02.3-00:02.8] He leans forward over the desk.
[00:02.8-00:05.6] He speaks with contained urgency. It is close to hope.
[00:06.0-00:07.3] He reasons it out.
[00:07.3-00:08.0] He waits.
Dialogue:
[00:02.8-00:05.6] VICTOR (contained urgency): "I would not read. I would simply know."
[00:06.0-00:07.3] VICTOR (reasoning): "It already exists."
SFX: printer in short bursts.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-14 · 2.25초 · 자리 A

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 하다드, 책상

겹치는 대사: 17-13의 빅터 [00:00.0-00:00.8] "It already exists."

겹치는 대사: 17-15의 빅터 [00:01.2-00:02.25] "Paralyzed people write with it."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from the other side of the desk.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a plank desk, an unlit cigarette between two nicotine-stained fingers.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.0] Haddad is already saying no with a slow shake of the head.
[00:01.0-00:04.0] The head goes on shaking.
No spoken words. Nobody on screen moves their lips.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-15 · 1.75초 · 자리 B

만들 길이: 4초. 그림은 1.35초부터 3.1초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 빅터, 책상, 하다드

겹치는 대사: 17-16의 하다드 [00:02.8-00:03.1] "That's a crutch, for people who need one."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.3] He holds out one open hand.
[00:00.3-00:02.6] He presses the point, the hand still open.
[00:02.6-00:04.0] He is cut off. His mouth stays a little open.
Dialogue:
[00:00.3-00:02.6] VICTOR (reasoning): "Paralyzed people write with it."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-16 · 5.25초 · 자리 A

만들 길이: 8초. 그림은 0.6초부터 5.85초까지 쓰고, 그 앞뒤의 대사는 앞뒤 컷 위에 깐다.

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from the other side of the desk. This time the camera holds its ground.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a plank desk, an unlit cigarette between two nicotine-stained fingers.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.3] Haddad raises a hand to stop him.
[00:00.3-00:03.1] Haddad cuts in, firm.
[00:03.1-00:03.9] A pause.
[00:03.9-00:07.1] Haddad speaks slowly, so that every word lands.
[00:07.1-00:08.0] Haddad does not blink.
Dialogue:
[00:00.3-00:03.1] HADDAD (firm): "That's a crutch, for people who need one."
[00:03.9-00:07.1] HADDAD (slow, absolute): "No doctor nails a crutch to a healthy leg."
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-17 · 2.75초 · 자리 B

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 빅터, 책상, 하다드

겹치는 대사: 17-16의 하다드 [00:00.0-00:01.25] "No doctor nails a crutch to a healthy leg."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle past the blurred shoulder of a person in a quilted vest.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), hollow-eyed, stands behind a plank desk. A person in a quilted vest stands in the near foreground with one shoulder to the camera.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.25] He takes every word without looking away.
[00:01.25-00:04.0] His open hand sinks to the desk.
No spoken words. Nobody on screen moves their lips.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-18 · 6.5초 · 자리 C

만들 길이: 8초. 앞의 6.5초만 쓴다.

참조: 하다드, 빅터, 책상, 전구와 종

```text
Camera: Handheld two-shot in profile, 50mm lens, from the side, a big unlit railway signal lamp hanging between the two at the top of the frame. The camera is almost still.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) face each other across a plank desk in a sea of printed paper, their profiles edged with lamplight.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:02.6] The printer stops. Haddad looks him straight in the eye.
[00:02.6-00:03.8] Haddad asks in the tone of someone filling in a form.
[00:03.9-00:04.8] Victor answers at once, too fast.
[00:04.8-00:08.0] Haddad goes on looking at him.
Dialogue:
[00:02.6-00:03.8] HADDAD (routine, matter-of-fact): "Are you afraid?"
[00:03.9-00:04.8] VICTOR (too fast): "No."
SFX: an old printer stopping.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-19 · 6초 · 자리 A

참조: 하다드, 책상

```text
Camera: Handheld medium close-up, 85mm lens, off-angle from the other side of the desk.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands in front of a desk, holding an unlit cigarette and a worn silver cigarette case.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:02.2] Haddad looks at the man across the desk for a long time.
[00:02.2-00:03.4] Haddad puts the cigarette back into the case.
[00:03.4-00:03.8] The case snaps shut.
[00:03.9-00:05.5] Haddad speaks, flat.
[00:05.5-00:06.0] There is nothing left to discuss.
Dialogue:
[00:03.9-00:05.5] HADDAD (flat): "Then I won't do it."
SFX: silver cigarette case snapping shut.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-20 · 2.75초

만들 길이: 4초. 그림은 앞의 2.75초만 쓰고, 대사는 3.7초까지 다음 컷 위에 깐다.

참조: 하다드, 책상

```text
Camera: Handheld medium shot, 50mm lens. Haddad turns to leave before the camera is ready, and it barely keeps up with the back of the quilted vest.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) stands knee-deep in printed paper in front of a desk, already half turned away.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:00.5] Haddad turns and starts wading off through the paper.
[00:00.5-00:03.7] Haddad speaks over one shoulder without stopping.
[00:03.7-00:04.0] Haddad walks out of the frame.
Dialogue:
[00:00.5-00:03.7] HADDAD (over the shoulder): "Nobody who isn't afraid gets on my table."
SFX: legs pushing through deep paper.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-21 · 2.75초 · 자리 B

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 빅터, 책상

겹치는 대사: 17-20의 하다드 [00:00.0-00:00.95] "Nobody who isn't afraid gets on my table."

```text
Camera: Handheld medium close-up, 85mm lens, off-angle. The shoulder that blurred the foreground is gone, and the space in front of the desk is empty.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) stands alone behind a plank desk in a sea of printed paper.
Setting: a dim steel warehouse by day, a plank desk, an old beige printer, the floor buried knee-deep in printed paper.
Action:
[00:00.0-00:01.5] He watches someone off-screen leave.
[00:01.5-00:04.0] Behind him the printer pushes out another sheet. He does not turn around.
No spoken words. Nobody on screen moves their lips.
SFX: footsteps wading away through paper, a printer clattering.
Ambient noise: low hum of cooling fans, an old printer working in short bursts.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17-22 · 6초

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

## 17A씬. 노새

### 17A-01 · 4초

참조: 마을, 보리스, 소남

```text
Camera: Extreme wide shot, 28mm lens, locked off, from across the river.
Scene: Gray winter afternoon. A wide gap of frozen mud, boulders and broken timber lies along the bank of a low, clear river. Higher up the snowy slope, small stone houses stand untouched. In the middle of the mud, very small, BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers with one clean bare patch where a sticker is missing, mustard-yellow padded jacket smeared with dried mud) stand on a long flat steel door and chop at the ground with iron bars. A yak with broken rafters tied to its back waits beside them.
Action:
[00:00.0-00:04.0] The two bars rise and fall in turn. Neither man speaks. The yak does not move.
No spoken words.
SFX: iron bars striking frozen ground, small and far away.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-02 · 4초

참조: 마을, 보리스, 소남

```text
Camera: Close shot at ground level, 50mm lens, locked off.
Scene: A new cast-iron wood stove is stuck upside down in frozen mud, its four legs in the air. Two men, one in shaggy sheepskin and one in a mustard-yellow jacket, stand over it on a long flat steel door and lean on iron bars wedged under its rim. Their faces are out of the frame.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:01.2] They put their weight on the bars.
[00:01.2-00:01.8] The ice cracks. The stove tears loose.
[00:01.8-00:03.2] They heave it over and set it down on its four legs.
[00:03.2-00:04.0] Its small iron door swings open by itself and rattles.
No spoken words.
SFX: ice cracking, two men grunting with effort, a stove door rattling.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-03 · 4초

참조: 소남, 마을

```text
Camera: Extreme close-up, 100mm macro lens, locked off.
Scene: The edge of a hole in dark frozen mud. A plain silver bracelet, half buried, is frozen into it.
Action:
[00:00.0-00:01.2] Oil-stained fingers break the bracelet loose from the ice.
[00:01.2-00:02.8] A thumb rubs the mud off the silver.
[00:02.8-00:04.0] The thumb stops. The hand does not move again.
No spoken words.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-04 · 5.5초 · 자리 B

만들 길이: 8초. 그림은 앞의 5.5초만 쓰고, 대사는 6초까지 다음 컷 위에 깐다.

참조: 보리스, 마을

```text
Camera: Close-up, 85mm lens, over the top of an upright iron stove blurred along the bottom edge of the frame, locked off.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands on the far side of a muddy iron stove, breathing hard, an iron bar in one hand, looking down at a man who crouches off-screen.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:01.2] He sees what the man below him is holding.
[00:01.2-00:02.0] He opens his mouth, and closes it again.
[00:02.0-00:02.6] He clears his throat.
[00:02.6-00:06.0] He speaks to the stove, not to the man, as if it had asked him something.
[00:06.0-00:08.0] He waits, his eyes still on the stove.
Dialogue:
[00:02.6-00:06.0] BORIS (gruff, a little too casual): "Every day, an old man walks a mule across the border."
SFX: a throat being cleared.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-05 · 4.5초 · 자리 A

만들 길이: 6초. 앞의 4.5초만 쓴다.

참조: 소남, 마을

겹치는 대사: 17A-04의 보리스 [00:00.0-00:00.5] "Every day, an old man walks a mule across the border."

```text
Camera: Close-up, 85mm lens, from beside the stove, at the eye level of a crouching man, off-angle, locked off.
Scene: SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers with one clean bare patch where a sticker is missing, mustard-yellow padded jacket smeared with dried mud) crouches in frozen mud beside an iron stove, looking down at a silver bracelet in his palm.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:03.0] He looks only at the bracelet. He does not seem to have heard.
[00:03.0-00:03.9] He speaks without raising his head.
[00:03.9-00:06.0] He goes on looking at the bracelet. His face does not change.
Dialogue:
[00:03.0-00:03.9] SONAM (flat, barely audible): "Yak."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-06 · 1.75초 · 자리 B

만들 길이: 4초. 앞의 1.75초만 쓴다.

참조: 보리스, 마을

```text
Camera: Handheld close-up, 85mm lens, over the top of an upright iron stove blurred along the bottom edge of the frame.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands on the far side of a muddy iron stove, an iron bar in one hand, his eyes on the stove.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:00.4] He turns his eyes to the man who crouches off-screen below him.
[00:00.4-00:01.4] He insists, very quietly.
[00:01.4-00:04.0] He waits and does not give way.
Dialogue:
[00:00.4-00:01.4] BORIS (very quiet, stubborn): "Mule."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-07 · 2.25초 · 자리 A

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 소남, 마을

```text
Camera: Handheld close-up, 85mm lens, from beside the stove, at the eye level of a crouching man, off-angle.
Scene: SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers with one clean bare patch where a sticker is missing, mustard-yellow padded jacket smeared with dried mud) crouches in frozen mud beside an iron stove, a silver bracelet in his palm, his head bowed.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:00.55] He raises his head and looks up at the man above him, off-screen.
[00:00.55-00:01.55] He corrects him again.
[00:01.55-00:04.0] He holds the man's eyes. He does not smile.
Dialogue:
[00:00.55-00:01.55] SONAM (quiet, a little firmer): "Yak."
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-08 · 2.5초

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 마을

```text
Camera: Close-up, 85mm lens, square-on, locked off, deadpan.
Scene: Gray winter light. The broad shaggy face of a black-brown yak, a wisp of dry grass hanging from its mouth, the ends of broken rafters showing above its back.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:00.6] It chews.
[00:00.6-00:01.0] It stops chewing.
[00:01.0-00:01.7] Its eyes move slowly to the left.
[00:01.7-00:04.0] Its eyes move slowly to the right.
No spoken words.
SFX: chewing that stops.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-09 · 3.5초

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 보리스, 소남, 마을

```text
Camera: Handheld two-shot, 50mm lens, across the iron stove. When Sonam stands up, the camera rises after him a little late.
Scene: An iron stove stands upright in frozen mud. On one side of it stands BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat). On the other side SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers with one clean bare patch where a sticker is missing, mustard-yellow padded jacket smeared with dried mud) crouches with a silver bracelet in his hand.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:01.0] Boris gives one short nod, as if the matter were settled, and lifts his iron bar again.
[00:01.0-00:02.0] Sonam puts the bracelet into his jacket pocket.
[00:02.0-00:02.8] Sonam stands up.
[00:02.8-00:04.0] Sonam lets out one long breath. He does not smile.
No spoken words.
SFX: one long breath out.
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-10 · 3초 · 자리 A

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 소남, 마을

```text
Camera: Handheld close-up, 85mm lens, from beside the stove, at the eye level of a crouching man, off-angle. The camera stays on Sonam's face and does not follow his eyes.
Scene: SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers with one clean bare patch where a sticker is missing, mustard-yellow padded jacket smeared with dried mud) bends down beside an iron stove, one hand on the handle of a shovel.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:00.9] He stops halfway and looks up toward the top of the slope.
[00:00.9-00:02.3] He asks without turning to the man beside him.
[00:02.3-00:04.0] He keeps looking up the slope, the shovel still in his hand.
Dialogue:
[00:00.9-00:02.3] SONAM (quiet, worried about someone else): "Is he sleeping?"
Ambient noise: shallow river running over stones, light wind.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 17A-11 · 3초 · 자리 B

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 보리스, 마을

주의: 끝에 들어오는 프린터 소리는 18-01에서 만든 소리를 편집에서 조금 앞당겨 깐다.

```text
Camera: Handheld close-up, 85mm lens, over the top of an upright iron stove blurred along the bottom edge of the frame, almost still.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands on the far side of a muddy iron stove, an iron bar in one hand.
Setting: the frozen mud bank of a low, clear mountain river on a gray winter afternoon, boulders and broken timber, small stone houses on the snowy slope above.
Action:
[00:00.0-00:01.2] He looks up toward the top of the slope, the same way as the man beside him.
[00:01.2-00:04.0] He does not answer. His breath hangs white in the air.
No spoken words.
SFX: a gust of wind.
Ambient noise: shallow river running over stones, light wind.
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

### 18-05 · 5.25초 · 자리 A

만들 길이: 8초. 그림은 앞의 5.25초만 쓰고, 대사는 7초까지 다음 컷 위에 깐다.

참조: 빅터, 책상

```text
Camera: Handheld medium close-up, 85mm lens, low, off-angle. The camera waits for Victor to raise his head.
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

### 18-06 · 3초 · 자리 C

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 책상, 빅터

겹치는 대사: 18-05의 빅터 [00:00.0-00:01.75] "The speed Zero speaks. The speed I hear."

```text
Camera: High wide shot from the steel beam, 28mm lens, locked off, the dark edge of an old loudspeaker in the corner of the frame.
Scene: From high on a steel beam, past the dark rim of an old loudspeaker: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits small and alone at a lamplit desk in a sea of paper far below, head bowed.
Action:
[00:00.0-00:01.75] His voice rises from far below. He does not move.
[00:01.75-00:04.0] Nothing answers yet.
No spoken words. Nobody on screen moves their lips.
Ambient noise: low hum of cooling fans.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-07 · 3초 · 자리 B

만들 길이: 4초. 앞의 3초만 쓴다.

참조: 책상

따로 녹음: 신시아 [00:00.65-00:02.55] "Four million to one."

```text
Camera: Close-up, 85mm lens, low angle, locked off.
Scene: An old gray horn loudspeaker bolted under a steel beam in the dark, lit from below by a single oil lamp far away.
Action:
[00:00.0-00:00.65] A faint crackle.
[00:00.65-00:02.55] The voice speaks. Nothing moves.
[00:02.55-00:04.0] Silence.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-08 · 6.75초 · 자리 A

만들 길이: 8초. 앞의 6.75초만 쓴다.

참조: 빅터, 책상

따로 녹음: 신시아 [00:04.15-00:05.45] "One to one."

```text
Camera: Handheld medium close-up, 85mm lens, low, off-angle. The camera tilts up with Victor's head, a moment behind it.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a desk with his head bowed, lamplight on one side of his face.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.0-00:01.55] He raises his head slowly toward the voice above him.
[00:01.55-00:02.95] He asks, low.
[00:02.95-00:04.15] Silence. A crackle.
[00:04.15-00:05.45] He listens to the answer.
[00:05.45-00:08.0] His lips part. He does not move for a long moment.
Dialogue:
[00:01.55-00:02.95] VICTOR (low): "And if we connect?"
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-09 · 4.5초 · 자리 B

만들 길이: 8초. 그림은 앞의 4.5초만 쓰고, 대사는 6.7초까지 다음 컷 위에 깐다.

참조: 책상

따로 녹음: 신시아 [00:01.0-00:02.2] "One warning."

따로 녹음: 신시아 [00:03.0-00:06.7] "After connection, cannot tell where you end."

```text
Camera: Close-up, 85mm lens, low angle, locked off.
Scene: An old gray horn loudspeaker bolted under a steel beam in the dark, lit from below by a single oil lamp far away.
Action:
[00:00.0-00:01.0] A crackle.
[00:01.0-00:02.2] The voice speaks.
[00:02.2-00:03.0] Silence.
[00:03.0-00:06.7] It speaks again. Nothing moves.
[00:06.7-00:08.0] Silence.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-10 · 3.5초 · 자리 C

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 책상, 빅터

겹치는 대사: 18-09의 신시아 [00:00.0-00:02.2] "After connection, cannot tell where you end."

```text
Camera: High wide shot from the steel beam, 28mm lens, locked off, the dark edge of an old loudspeaker in the corner of the frame.
Scene: From high on a steel beam, past the dark rim of an old loudspeaker: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits small and alone at a lamplit desk in a sea of paper far below, looking up.
Action:
[00:00.0-00:02.2] A flat voice fills the empty hall. He does not move.
[00:02.2-00:04.0] Far below, he goes on looking up.
No spoken words. Nobody on screen moves their lips.
SFX: the voice echoing in an empty steel hall.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-11 · 5.75초 · 자리 A

만들 길이: 6초. 앞의 5.75초만 쓴다.

참조: 빅터, 책상

따로 녹음: 신시아 [00:03.1-00:04.5] "Neither can I."

```text
Camera: Handheld medium close-up, 85mm lens, low, off-angle. The camera leans in a little as Victor does.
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

### 18-12 · 8초

참조: 빅터

따로 녹음: 신시아 [00:01.05-00:02.45] "Can tell now."

따로 녹음: 신시아 [00:03.45-00:06.05] "The one speaking now is you."

```text
Camera: Handheld extreme close-up on Victor's left eye, 100mm lens, barely moving.
Scene: The unscarred skin around the left eye of VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat), wet with lamplight.
Action:
[00:00.0-00:01.05] He listens.
[00:01.05-00:02.45] The voice speaks. The eye does not blink.
[00:02.45-00:03.45] Silence.
[00:03.45-00:06.05] The voice speaks again. The pupil widens a little.
[00:06.05-00:08.0] He closes the eye, and opens it.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-13 · 4.5초 · 자리 B

만들 길이: 6초. 앞의 4.5초만 쓴다.

참조: 책상

따로 녹음: 신시아 [00:01.05-00:03.85] "After connection, can still say stop."

```text
Camera: Close-up, 85mm lens, low angle, a very slow, steady push-in into the dark cone.
Scene: The frost-rimmed cone of an old gray horn loudspeaker, lit by a weak lamp from below.
Action:
[00:00.0-00:01.05] The camera creeps toward its black center.
[00:01.05-00:03.85] The voice speaks.
[00:03.85-00:06.0] The frost glitters in the lamplight.
No spoken words. Nobody on screen moves their lips.
SFX: faint speaker crackle.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-14 · 3.75초 · 자리 A

만들 길이: 4초. 앞의 3.75초만 쓴다.

참조: 빅터, 책상

따로 녹음: 신시아 [00:00.35-00:02.45] "Will not know to whom."

```text
Camera: Handheld medium close-up, 85mm lens, low, off-angle. The camera is almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits in lamplight at a plank desk, his eyes on nothing.
Setting: a plank desk in a dark steel warehouse at night, one oil lamp, an old beige printer, the floor buried thigh-deep in printed paper.
Action:
[00:00.35-00:02.45] The voice above him speaks once more. He does not look up at it.
[00:02.45-00:03.0] A click. Silence.
[00:03.0-00:04.0] He does not move.
No spoken words. Nobody on screen moves their lips.
SFX: speaker crackle, then a click as it goes silent.
Ambient noise: almost silent, cooling fans very faint.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 18-15 · 6초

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

### 18-16 · 8초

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

### 18-17 · 6초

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

### 20-01 · 3.75초 · 자리 A

만들 길이: 6초. 그림은 앞의 3.75초만 쓰고, 대사는 4.8초까지 다음 컷 위에 깐다.

참조: 빅터, 하다드, 보리스, 소남, 규칙 뚜껑, 난롯가

```text
Camera: Handheld medium-wide shot, 35mm lens, from across the table, as if the camera were a fifth person squeezed in around the lamp.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) writes on the torn-off cardboard lid of a ramen box with a blue pen whose cap is covered in tooth marks. A huge bearded man in sheepskin, a man in a mustard-yellow jacket and a gray-haired woman sit around the lamp.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:01.4] The pen scratches out a number. The other three lean in around the lamp to see.
[00:01.4-00:04.8] Victor reads aloud as he writes.
[00:04.8-00:06.0] The pen moves down to the next line.
Dialogue:
[00:01.4-00:04.8] VICTOR (reading as he writes): "One. If Cynthia says stop, we stop."
SFX: a pen scratching on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-02 · 3.5초 · 자리 C

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 보리스, 소남, 난롯가

겹치는 대사: 20-01의 빅터 [00:00.0-00:01.05] "One. If Cynthia says stop, we stop."

```text
Camera: Handheld close-up, 85mm lens, past the flame of the lamp, blurred on one side of the frame. The camera goes from Boris's face to Sonam's, a moment late.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) lean in side by side over a lamplit table, watching someone off-screen write.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:02.0] Boris moves his lips without a sound as he reads.
[00:02.0-00:03.5] Beside him Sonam nods.
[00:03.5-00:04.0] Both keep their eyes on the pen.
No spoken words.
SFX: a pen scratching on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-03 · 2.75초 · 자리 B

만들 길이: 6초. 그림은 앞의 2.75초만 쓰고, 대사는 4.65초까지 다음 컷 위에 깐다.

참조: 규칙 뚜껑

```text
Camera: Extreme close-up, 100mm macro lens, from just above the cardboard lid, locked off.
Scene: The tip of a blue pen in a scarred hand on brown cardboard, starting a second short handwritten line under the first.
Action:
[00:00.0-00:01.55] It writes a number and a full stop.
[00:01.55-00:04.65] It writes on while a low voice reads the words aloud.
[00:04.65-00:06.0] It lifts at the end of the line.
Dialogue:
[00:01.55-00:04.65] VICTOR (off-screen, a low, dry male voice, reading as he writes): "Two. We stop first, and argue after."
SFX: pen on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-04 · 4초 · 자리 C

참조: 하다드, 난롯가

겹치는 대사: 20-03의 빅터 [00:00.0-00:01.9] "Two. We stop first, and argue after."

```text
Camera: Handheld close-up, 85mm lens, past the flame of the lamp, blurred on one side of the frame.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits with folded arms and watches someone off-screen write.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:01.9] Haddad follows the pen and listens.
[00:01.9-00:02.6] One short nod.
[00:02.6-00:04.0] Haddad's eyes stay on the pen.
No spoken words. Nobody on screen moves their lips.
SFX: a pen scratching on cardboard.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-05 · 4초 · 자리 B

참조: 규칙 뚜껑

```text
Camera: Extreme close-up, 100mm macro lens, from just above the cardboard lid, locked off.
Scene: The tip of a blue pen in a scarred hand on brown cardboard, at the end of a short handwritten line. Two finished lines above it; an empty line below.
Action:
[00:00.0-00:00.8] The pen moves steadily along the line.
[00:00.8-00:02.8] It writes the last words while a low voice reads them aloud.
[00:02.8-00:03.2] It sets down a firm full stop.
[00:03.2-00:04.0] It moves to the beginning of the empty line below.
Dialogue:
[00:00.8-00:02.8] VICTOR (off-screen, a low, dry male voice, reading as he writes): "Three. No exceptions."
SFX: pen on cardboard, one firm tap.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-06 · 4.5초 · 자리 D

만들 길이: 6초. 앞의 4.5초만 쓴다.

참조: 빅터, 난롯가

```text
Camera: Close-up, 85mm lens, steady, from across the lamp.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a low table by lamplight, looking down. He has stopped writing.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:02.5] The pen in his hand does not move. His eyes stay on the cardboard.
[00:02.5-00:06.0] He knows what comes next. He does not write it.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-07 · 3.5초 · 자리 C

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 보리스, 소남, 하다드, 난롯가

```text
Camera: Handheld close-up, 85mm lens, past the flame of the lamp, blurred on one side of the frame. The camera goes from face to face, a moment late each time.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat), SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) and HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sit close together at a lamplit table, looking down at something off-screen.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:01.2] Three pairs of eyes rest on a pen that has stopped.
[00:01.2-00:03.5] One after another they look up at the writer's face, off-screen.
[00:03.5-00:04.0] Nobody asks.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-08 · 6초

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

### 20-09 · 4초 · 자리 B

참조: 규칙 뚜껑

```text
Camera: Extreme close-up, 100mm macro lens, from just above the cardboard lid, locked off.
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

### 20-10 · 8초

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

### 20-11 · 3.5초

만들 길이: 4초. 앞의 3.5초만 쓴다.

참조: 소남, 규칙 뚜껑, 난롯가

```text
Camera: Handheld close shot, 50mm lens, following the signing hand.
Scene: The right hand of SONAM (wiry Himalayan man, 37, white hard hat covered in cartoon stickers, mustard-yellow padded jacket), black with turbine grease, holds a blue pen over a cardboard lid with three handwritten lines and three signatures.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:02.4] He signs.
[00:02.4-00:03.5] He lifts his hand. Beside his name there is a perfect black thumbprint.
[00:03.5-00:04.0] He lays the pen down.
No spoken words.
SFX: a pen scribbling.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-12 · 4.5초 · 자리 C

만들 길이: 6초. 앞의 4.5초만 쓴다.

참조: 소남, 난롯가

```text
Camera: Handheld close-up, 85mm lens, past the flame of the lamp, blurred on one side of the frame. The camera finds Sonam's face a beat late.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits at a lamplit table, looking at his own black thumb.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:00.5] He clicks his tongue.
[00:00.5-00:02.8] He looks up at the others with an apologetic grin and speaks.
[00:02.8-00:04.5] Nobody answers. The grin stays a moment too long.
[00:04.5-00:06.0] He looks from one face to another.
Dialogue:
[00:00.5-00:02.8] SONAM (sheepish): "Oops. Thumbprint and all."
SFX: a click of the tongue.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-13 · 4초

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

### 20-14 · 3.25초 · 자리 D

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 빅터, 규칙 뚜껑, 난롯가

```text
Camera: Close-up, 85mm lens, steady, from across the lamp.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a low table by lamplight, staring down at a black thumbprint on a torn-off cardboard lid.
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:04.0] He is the only one not smiling. He does not take his eyes off the thumbprint.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-15 · 4.75초 · 자리 A

만들 길이: 6초. 앞의 4.75초만 쓴다.

참조: 빅터, 규칙 뚜껑, 난롯가, 보리스, 소남, 하다드

```text
Camera: Handheld medium-wide shot, 35mm lens, from across the table, as if the camera were a fifth person squeezed in around the lamp. When Victor stands up the camera stays on his empty stool a moment, then looks for him.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, cropped dark hair, long dark-green felted-wool overcoat) sits at a low table, a blue pen in his hand. Around the lamp with him sit HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) and SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket).
Setting: the lived-in corner of a steel warehouse on a winter night, a low wooden table under one oil lamp, an iron wood stove glowing behind.
Action:
[00:00.0-00:00.35] He lays the pen down very gently.
[00:00.35-00:02.15] He speaks, carefully steady.
[00:02.15-00:03.2] He stands up and turns away from the lamp.
[00:03.2-00:06.0] The other three watch him go and ask nothing.
Dialogue:
[00:00.35-00:02.15] VICTOR (carefully steady): "I need some air."
SFX: a stool scraping on boards.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 20-16 · 8초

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

### 20-17 · 6초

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

### 20-18 · 6초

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
[00:00.8-00:02.0] HADDAD (off-screen, a husky, smoke-worn woman's voice, routine, matter-of-fact): "Are you afraid?"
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

### 22-01 · 4.75초

만들 길이: 6초. 앞의 4.75초만 쓴다.

참조: 소남, 골짜기와 창고

화면 글자: [00:00.4-00:02.0] "MARCH"

```text
Camera: Handheld medium-wide shot, 35mm lens, from the snow in front of the door, starting at knee height.
Scene: Blue dusk, deep snow. SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) stands in front of the open door of a steel warehouse with the snow exactly up to his kneecaps.
Action:
[00:00.0-00:02.0] He wades one step and stops.
[00:02.0-00:02.6] He puts his flat hand level with his own knee, exactly where the snow ends.
[00:02.6-00:04.4] He shouts in triumph.
[00:04.4-00:06.0] He looks back at the door, beaming.
Dialogue:
[00:02.6-00:04.4] SONAM (triumphant): "Look! Up to here!"
SFX: boots in deep snow.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-02 · 3.25초

만들 길이: 4초. 앞의 3.25초만 쓴다.

참조: 보리스, 골짜기와 창고

```text
Camera: Handheld medium shot, 50mm lens, whipping round to the doorway only after the roar has started.
Scene: Blue dusk. BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) stands in the lit doorway of a steel warehouse, deep snow in front of him.
Action:
[00:00.0-00:00.35] The camera is still on the snow.
[00:00.35-00:01.55] Boris throws both arms into the air and roars.
[00:01.55-00:04.0] The roar echoes down the valley. His arms stay up.
Dialogue:
[00:00.35-00:01.55] BORIS (overjoyed): "Finally!"
SFX: a roar of joy echoing down the valley.
Ambient noise: steady high-altitude wind, nothing else.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-03 · 3.5초

만들 길이: 6초. 앞의 3.5초만 쓴다.

참조: 소남, 보리스, 하다드, 빅터(붕대), 난롯가

겹치는 대사: 22-04의 소남 [00:01.6-00:03.5] "So. Twenty years he's been searching that load."

```text
Camera: Handheld wide shot, 28mm lens, slowly closing in from the window side; through the open plank door behind them a big unlit lamp hangs in the dark.
Scene: Four people sit close around an iron stove in warm firelight: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket); BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat); HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest), smoking; and VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat), inside the circle of light with the others.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, an oil lantern; through an open door behind them a big unlit railway lamp and a small brass bell hang over a desk.
Action:
[00:00.0-00:01.6] Sonam rubs his hands. A log settles in the stove.
[00:01.6-00:05.0] He picks up his tale.
[00:05.0-00:06.0] Boris leans in. Victor has not taken his eyes off Sonam.
Dialogue:
[00:01.6-00:05.0] SONAM (picking up the tale): "So. Twenty years he's been searching that load."
SFX: a log settling in the stove.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-04 · 3초 · 자리 A

만들 길이: 6초. 그림은 2.2초부터 5.2초까지 쓰고, 그 앞의 대사는 앞 컷 위에 깐다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:00.3] He looks around at his listeners.
[00:00.3-00:03.7] He picks up his tale.
[00:03.7-00:06.0] He rubs his hands and lets them wait.
Dialogue:
[00:00.3-00:03.7] SONAM (picking up the tale): "So. Twenty years he's been searching that load."
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-05 · 2.75초 · 자리 B

만들 길이: 4초. 앞의 2.75초만 쓴다.

참조: 보리스, 난롯가

```text
Camera: Handheld close-up, 100mm lens, low, over the top of a white hard hat blurred along the bottom edge.
Scene: BORIS (huge man in his mid-60s, full gray beard, shaggy sheepskin coat) sits on a crate in the firelight, leaning so far forward that his beard is nearly in the stove.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:00.4] He leans in even further.
[00:00.4-00:01.8] He cries out, in agony.
[00:01.8-00:04.0] He waits, his mouth open.
Dialogue:
[00:00.4-00:01.8] BORIS (in agony): "Twenty years!"
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-06 · 2.5초 · 자리 A

만들 길이: 4초. 앞의 2.5초만 쓴다.

참조: 소남, 난롯가, 보리스

```text
Camera: Handheld medium shot, 85mm lens, past the sheepskin shoulder of a huge man blurred on the right.
Scene: SONAM (wiry Himalayan man, 37, quick grin, white hard hat covered in cartoon stickers, mustard-yellow padded jacket) sits cross-legged on the floor by the stove, firelight on his face. A huge man in sheepskin sits in the near foreground with his back to the camera.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:00.45] He opens his empty hands with deep sympathy.
[00:00.45-00:01.75] He answers, sorry for everyone.
[00:01.75-00:04.0] He leaves the empty hands in the air.
Dialogue:
[00:00.45-00:01.75] SONAM (sorry for everyone): "Only hay."
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-07 · 2.25초

만들 길이: 4초. 앞의 2.25초만 쓴다.

참조: 하다드, 난롯가

```text
Camera: Handheld close-up, 100mm lens, past the black stovepipe blurred at the edge of the frame.
Scene: HADDAD (Levantine woman, 56, short iron-gray hair, sharp tired eyes, charcoal cardigan under a quilted vest) sits in the firelight, a cigarette between the lips.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:01.2] Haddad is trying not to laugh.
[00:01.2-00:02.25] Haddad turns away and studies the wall.
[00:02.25-00:04.0] Smoke comes out in short puffs.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-08 · 4초 · 자리 D

참조: 빅터(붕대), 난롯가

```text
Camera: Handheld shot, 100mm lens, through the gap between two blurred men by the stove. The camera is almost still.
Scene: VICTOR (gaunt man, 32, pale healed burn scars over most of his face, shaved head with a clean white gauze dressing around brow and temples, long dark-green felted-wool overcoat) sits in full firelight, elbows on his knees, openly listening. Two men by the stove, one in sheepskin and one in a mustard-yellow jacket, blur both sides of the frame.
Setting: the lived-in corner of a steel warehouse on a winter evening, an iron wood stove, a low wooden table, an oil lantern, bunks with heavy blankets.
Action:
[00:00.0-00:01.8] He listens.
[00:01.8-00:04.0] His scarred mouth cannot smile, but the corner of his unscarred left eye does.
No spoken words.
Ambient noise: wood stove crackling, low hum of cooling fans beyond the wall.
Style: photorealistic cinematic drama, natural light, shallow depth of field, slate-blue and amber palette, fine 35mm film grain, 24 fps.
No music, no narration, no subtitles, no captions, no titles.
```

### 22-09 · 8초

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

### 22-10 · 6초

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

### 22-11 · 6초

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

### 22-12 · 6초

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

### 22-13 · 8초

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

### 22-14 · 6초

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

### 22-15 · 4초

검은 화면이다. 영상을 만들지 않고 편집에서 소리만 깐다.
