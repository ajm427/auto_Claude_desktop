# A new way of making cut scenes

Dec 29, 2026

Cut scenes for Castaway: Challenger Deep should be planned shot by shot and animated by hand in Blender, then played live inside Unity. Recording gameplay stops. The game takes over wherever the player can act.

## What went wrong in the squid video

The video is the real game with a camera pointed at it: four long shots, 22.5 seconds. Within each shot the speed is normal. The time-lapse feeling comes from what happens at the cuts and from the squid’s uneven pace.

| Time | What you see | Why it feels wrong |
| --- | --- | --- |
| 5.5 s | The submarine suddenly faces the other way | The camera jumped to the other side of it. About 1.5 seconds of the squid’s pass were also skipped. |
| 8.9 to 9.1 s | Loose arms become fully wrapped in about a quarter of a second | The game blends quickly from one arm pose to the next. Nothing reaches, lands or pulls tight. |
| 9.5 s | The same picture, closer | The camera moved only about 20 degrees, so the cut reads as a skip. |
| 9.5 to 18.9 s | The squid hangs on while little changes | Nine seconds, 40% of the video, with no new event. Two tentacles wave in empty water. |
| 18.9 to 19.2 s | It lets go all at once | The release takes about 0.3 seconds, with no strain before it. |
| 22.0 s | Half a second of empty blue | A mistake left at the end. |

- **Bending:** the game squid has four bones in each arm, so a wrapped arm bends at corners instead of curling.
- **Sound:** it stays at nearly the same loudness from start to finish, so the hit has no impact.
- **Since then:** the squid’s grab in normal play was reworked on December 28. The normal play camera stays.

## The method

Use the third row below: animate in Blender, then play the scene live in Unity. All of these tools are free.

| Route | Looks | Fits the game | Main cost | Use it for |
| --- | --- | --- | --- | --- |
| Film gameplay (today) | Lowest | Exact match | Little work, but nothing is staged | Checks and quick clips only |
| Finished film made in Blender, played as a video | Highest | Can’t show the player’s own person, upgrades or submarine without a separate film for each. The switch to the game shows. | Hours of rendering, bigger download | Trailers, or if a live scene can’t look good enough |
| **Animated in Blender, played live in Unity** | High, with closer models and film lighting for a few seconds | Shows the player’s own person and submarine, and flows straight into play | Careful animation for each shot | **Every story scene, starting with the squid and the opening** |

Naughty Dog made the same move for Uncharted 4. Its lead designer called the effect of dropping the cut to a movie [“kind of profound”](https://www.gamespot.com/articles/uncharted-4s-real-time-cutscenes-are-profound-dev-/1100-6438881).

### The steps for every scene

1. **Shot list.** One line per shot: what the player learns, where the camera is, and how long it lasts.
2. **Rough test.** Plain models, real cameras, real timing and rough sound. The owner watches this before anything is polished.
3. **Animation.** Key poses by hand in Blender, one shot at a time, made for that shot’s camera only.
4. **Assembly in Unity.** Timeline holds the shots, sounds and effects on one track sheet. Cinemachine holds one camera per shot.
5. **Finish.** Light each shot separately, then add focus, motion blur, bubbles and sound.
6. **Handover.** The last camera eases into the normal play camera and the controls come back, with no black screen.

The game already has Cinemachine 3.1.8. It still needs Unity’s Timeline package. The current opening is one long script of formulas, which is why it is hard to direct shot by shot.

## Rules for cameras, cuts and creatures

### Cameras and cuts

- **Keep one direction.** The submarine always travels left to right on screen. Flipping it is [“jarring and confusing”](https://www.studiobinder.com/blog/what-is-screen-direction-in-film/) unless it is meant to be.
- **Make every cut a real change.** Move the camera [at least 30 degrees](https://en.wikipedia.org/wiki/30-degree_rule) around the subject, or change the shot size clearly.
- **Hide no missing time.** The action carries on across a cut. If time passes, show that it passed.
- **Vary the size.** Go from very wide to very close. Wide shots give scale, and close shots give feeling.
- **Vary the length.** Films since 2000 average [under 4 seconds a shot](https://pmc.ncbi.nlm.nih.gov/articles/PMC3485803), and their shorter shots tend to hold more motion. Calm shots here run 2 to 3 seconds and hits run about 1.
- **Give each shot one job.** If a shot tells the player nothing new, cut it.

### Creature attacks

- **Hide it first.** Jaws shows its shark for [about four minutes](https://nofilmschool.com/jaws-screenwriting-masterclass) and builds dread with hints. Start with a shadow, then one arm, then the eye.
- **Wind up, strike, follow through.** [Speed and timing carry weight](https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games). A pause before the strike makes the strike feel faster.
- **Arms act one at a time.** The team behind a giant film octopus gave each arm [“its own senses, its own brain”](https://beforesandafters.com/2023/11/02/need-to-create-a-giant-cg-octopus-why-not-start-with-the-real-thing/). Each arm feels, lands, then tightens.
- **Everything answers a hit.** When an arm lands, the hull rocks, the camera shakes, bubbles burst and a low thud plays on the same frame.
- **Use the real animal.** The first giant squid photographed alive [came at its bait side-on](https://pmc.ncbi.nlm.nih.gov/articles/PMC1559985) and wrapped its two long tentacles round it in a ball. The strike from below in this plan is the game’s own invention.

## The squid attack, shot by shot

Nine shots lead up to the fight, the player fights in the normal play view, and two shots close it. The scene is 24.7 seconds plus the fight. The submarine travels left to right throughout.

*Image: One still from each of the 11 shots in the rough test, numbered in order*

These stills are from the rough test, made in Blender with the game’s submarine and squid body and new arms. It checks cameras and timing only. The blocky suckers, the seam behind the squid’s head and the plain pilot are not the final look. Its short black moment stands for the fight, and the game itself will have no black screen there.

The video, the Blender script and the sound script are in the project files, under Motherload ocean/Cut scenes/Squid attack.

| Shot | Length | Camera | What happens | Sound |
| --- | --- | --- | --- | --- |
| 1. Small in the dark | 3.0 s | Very wide, 27 m to the side, slow push in | The submarine is tiny. A huge dark shape crosses in front of us and blocks its lamp. | Motor hum, one deep swell |
| 2. Through the glass | 3.0 s | Pilot’s own eyes | The lamp finds an arm covered in suckers. It curls and slips away. | A faint creak |
| 3. Behind the hunter | 2.2 s | Over the squid’s arms, looking at the submarine’s tail | The arms open slowly. The submarine drives on, unaware. | Hum fades, low rumble grows |
| 4. The eye | 1.3 s | Extreme close-up | The pupil tightens as the light reaches it. | Almost silent |
| 5. The strike | 1.5 s | Low and tilted, below the submarine | The squid shoots up past us, arms closed like a spear. They open at the last moment. | A rush that builds, then cuts |
| 6. Contact | 0.9 s | Close on the hull plates | One arm slaps on. The hull rocks and bubbles burst. | The loudest thud |
| 7. The grip | 2.8 s | From the front corner, swinging slowly round | The other arms land one after another, each with its own rock of the hull. | Eight thuds, metal groaning |
| 8. The glass goes dark | 1.8 s | Pilot’s own eyes | Three arms slap across the dome. The lamp dims. | Muffled hits, creaks |
| 9. Dragged down | 3.4 s | Wide, easing into the normal play view | Tail first, she is pulled down while the lamp swings up. | Hull groans, bubbles |
| **The fight** | Up to the player | **Normal play view, with the “squid is attacking” text and controls** | Full thrust to break free, as now | Game sound |
| 10. It lets go | 2.0 s | Side on, wide enough to see the whole squid leave | Arms peel off one at a time. The squid jets away and she bobs up. | One last thud, a rush of water |
| 11. Alone again | 2.8 s | Matches shot 1, pulling back | The lamp flickers, then steadies. She is tiny again. | Hum returns, then quiet |

The full scene plays the first time only. Later attacks go straight to the normal play view, so it never gets in the way.

## The opening, on the same method

The opening stays in first person from start to finish, like Skyrim’s. So it plays as one long take, and the cuts hide inside blinks, spray, lightning and black water. Only the camera’s path, the friends’ acting and the light are new. The story and the lines stay.

| Beat | Length | Through your eyes | How it is made |
| --- | --- | --- | --- |
| 1. Wake on deck | 10 s | Engine and rope sounds in the dark, then your eyes open at dusk. Your own hands are in view. | Hand-animated head and hands with breathing |
| 2. The friends | 20 s | Mara steers, Jonah checks the submarine’s straps, Inés reads the chart, Tevita coils rope. Each looks at you to speak. | A separate animation for each friend. Nobody stands with arms at their sides. |
| 3. The sign | 8 s | Tevita stops and looks past you. You turn, and the horizon is black. | The look leads your head round |
| 4. The storm | 10 s | A blink, then night. Your hands clip a line to the rail. | Rain, spray and lightning on the track sheet |
| 5. The straps go | 10 s | The submarine’s straps snap one at a time. It slides at you, misses and goes over. Jonah goes after it. | The same reach, hit and shake rules as the squid |
| 6. The quiet | 6 s | The wind drops. Everyone looks left. Lightning shows a wave taller than the mast. | Hold still. Sound nearly stops. |
| 7. The roll | 5 s | The deck turns on its side. A friend’s hand slips out of yours. | One fast, continuous move |
| 8. Under | 8 s | Muffled water. The boat’s lights go out above you. | Slow drift, light fading |
| 9. The beach | 15 s | Black, then surf, sand and Tevita’s hand reaching down. You stand, and the controls are yours. | Ends at the player’s own eye height |

That is about 92 seconds, against 86 today. Jonah’s last seen moment lands in beat 5, which fits the story where Jonah is lost.

## Build order for the PC

1. **Film version of the squid, in Blender.** Keep the game squid for play. Give the film one at least 24 bones an arm, suckers as real shapes, and a detailed eye. The rough test draws all three and its script can be reused.
2. **Animate shots 1 to 11 in Blender.** Start from the rough test’s timing. Arms follow drawn paths round the hull. Save the motion onto every bone and every frame before export, because Unity can’t read Blender’s curve controls.
3. **Add the Timeline package** and make one reusable cut scene player. It starts and skips a scene, hides the game’s own screen text, and hands the camera and controls back.
4. **Put in shots 6 and 7 first.** Contact and grip are the hardest. If they don’t look good live in Unity, stop and render those two in Blender instead.
5. **Add the other shots**, one camera each, with their own lights, focus and sound.
6. **Join it to the game.** Shot 9 must end on the play camera’s exact position, with the squid holding on in the same place.
7. **Then the opening**, beat by beat, with the same player.

### Done means

- No cut flips the submarine’s direction.
- No arm passes through the hull, and no tentacle waves in empty water during the grip.
- Every landing moves the hull, the camera, the bubbles and the sound on the same frame.
- The step from shot 9 to play can’t be spotted.
- The scene can be skipped at any time, and play carries on correctly.
- It runs smoothly at 1080p on the PC.
- It shows the submarine and upgrades the player really has.

## Sources

- Shot length and motion in films: [Cutting and others, 1935 to 2010](https://pmc.ncbi.nlm.nih.gov/articles/PMC3485803)
- Cutting rules: [30-degree rule](https://en.wikipedia.org/wiki/30-degree_rule), [screen direction](https://www.studiobinder.com/blog/what-is-screen-direction-in-film/)
- Real giant squid: [first live photographs, 2004](https://pmc.ncbi.nlm.nih.gov/articles/PMC1559985), [observations off Ogasawara](https://churashima.okinawa/userfiles/files/page/ocrc/p22-42.pdf)
- Creature animation: [giant film octopus](https://beforesandafters.com/2023/11/02/need-to-create-a-giant-cg-octopus-why-not-start-with-the-real-thing/), [octopus arms rigged on curves](https://history.siggraph.org/wp-content/uploads/2022/09/2016-Talks-Talbot_Designing-an-Interaction-with-an-Octopus.pdf), [animation principles in games](https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games)
- Hiding the monster: [Jaws](https://nofilmschool.com/jaws-screenwriting-masterclass)
- Live cut scenes: [Uncharted 4](https://www.gamespot.com/articles/uncharted-4s-real-time-cutscenes-are-profound-dev-/1100-6438881), [God of War’s staging](https://blog.playstation.com/2018/09/28/the-art-of-the-scene-cinematic-challenges-in-god-of-war/)
- Unity tools: [Cinemachine shots in Timeline](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/setup-timeline.html), [Timeline](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/manual/wf-overview.html), [which film packages Unity is keeping](https://discussions.unity.com/t/cinematics-virtual-production-package-deprecation-in-unity-6-1/1553433), [motion blur in Unity 6.7](https://docs.unity.com/en-us/engine/6000.7/manual/post-processing-and-full-screen-effects/urp/effect-list/motion-blur)
