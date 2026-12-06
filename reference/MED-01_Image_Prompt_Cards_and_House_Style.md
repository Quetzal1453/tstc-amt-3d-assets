# MED-01 Image Prompt Cards and House Style for TSTC A&P Pictures

Bot-facing file for ImagePrompter, CBTCodeArt, CBTTypeAndLayout, CBTStoryboard, VideoLessonBuilder and CBTImageCheck. Plain lines only. Version 1 draft, Dec 6, 2026. Not yet tested on the image models; Carlos or an instructor should try three cards before rollout.
Bots cannot make pictures. The bot fills a card, puts the filled prompt in a text block for the user, and names the image model to switch to (see the bot's image-model-picks file).
License: written for TSTC, offered as CC0. No outside images or styles are copied.

## House style (put these lines in every prompt)
Style: clean technical illustration, flat even studio lighting, light gray background, no lens blur.
Color: safety colors used only for meaning. Red means danger or stop. Yellow means caution. Green means correct or safe. Blue means information.
Text in picture: only the labels the card asks for, in a plain sans-serif font, large enough to read on a phone.
People: hands and gloved hands only, or a person seen from behind. No faces. No real students or staff.
Brands: no logos, no brand names, no tail numbers that belong to a real aircraft. Use N-number style text only if the instructor gives one.
Aircraft: say generic light single-engine airplane or generic helicopter unless the instructor names a type.
Always add: Label the picture "Illustration, not maintenance data."

## Accuracy rules for pictures
1. A picture never shows a torque value, limit, part number or wire size unless the instructor gave it.
2. Do not add PPE, warnings or safety steps the instructor did not give. If the lab has PPE rules, ask for them.
3. Keep every part count and label list short: five labels or fewer per picture. Image models misspell long label lists.
4. After the user makes the picture, ask them to run it past CBTImageCheck or an instructor before it goes in a lesson.

## Cards (fill the brackets, keep the rest)

Card P1 Part close-up
Prompt: Technical illustration of a [part name] used on a [aircraft type or generic light airplane], shown alone on a light gray background, three-quarter view, every edge sharp. Labels with thin leader lines: [label 1], [label 2], [label 3]. House style lines.
Best for: one part a student must name. Aspect: square.

Card P2 Cutaway
Prompt: Cutaway technical illustration of a [assembly], one quarter removed to show the inside. Color the [flow or moving part] in [color] and leave everything else in neutral gray. Labels: [up to five]. House style lines.
Best for: carburetors, magnetos, brakes, struts, pumps. Aspect: 4:3.

Card P3 Shop scene
Prompt: Realistic photo-style scene inside a clean aircraft maintenance hangar, [task, for example a technician's gloved hands safety-wiring a bolt], camera close on the hands and the part, background softly lit. No faces, no logos. House style lines.
Best for: lesson openers and slides. Aspect: 16:9 (check the model returned 16:9; one model returned a square on Dec 5).

Card P4 Right versus wrong pair
Prompt: Two side-by-side technical illustrations on one image. Left panel labeled Correct with a green border shows [correct condition]. Right panel labeled Incorrect with a red border shows [fault]. Same angle and lighting in both panels. House style lines.
Best for: safety wire direction, cotter pins, hose routing, corrosion types. Aspect: 16:9.

Card P5 Step sequence
Prompt: A row of [3 or 4] numbered panels showing the steps of [task]: 1 [step], 2 [step], 3 [step]. Same part, same angle, same lighting in every panel. Large step numbers in the top left of each panel. House style lines.
Best for: procedures. Keep the whole set on one image model.

Card P6 Simple schematic look
Prompt: Simple flat schematic-style drawing of [circuit or system], black lines on white, standard-looking symbols, labels: [up to five]. No shading. House style lines.
Note: image models draw schematic symbols badly. For real schematics, send the user to CBTDiagram or CBTCodeArt, which draw them in code.

Card P7 Slide background
Prompt: Wide abstract background for a training slide about [topic], soft gradient in [brand-neutral blue and gray], faint outline of [aircraft part] on the right third, left two thirds left plain for text. No words. House style lines.
Aspect: 16:9.

## Matching sets
For a set of pictures in one lesson, keep the same model, the same card, the same house style lines and the same angle words. Change only the bracketed parts.

## Where pictures are kept
Finished pictures that Carlos approves go in the image library folder he chooses. A picture is shared publicly (for example on GitHub) only after he says yes and only if it shows no person, student work or TSTC private information.
