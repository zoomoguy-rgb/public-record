# PUBLIC RECORD: A First Amendment Auditor Simulator

A 3D browser game about filming in public places, knowing the law, keeping your cool, and editing what happens into a video. It's grounded satire that tries to be fair to everyone on both sides of the camera.

It's one self-contained HTML file. Raw WebGL and canvas, no libraries, no downloads, no assets.

## Play

Open `public-record.html` in Chrome, Safari, Edge or Firefox. If GitHub Pages is on for this repo, the game is also at the Pages link.

It plays on phones too. Hold the phone sideways. On iPhone, Share > Add to Home Screen plays full screen.

## How it works

- Pick one of 14 locations on the Bellmont town map: post office, city hall, public library, DMV, police station lobby, the sidewalk outside a federal building, a shopping plaza, a city park with a permitted festival, the county courthouse, a transit center, a public university quad, a big-box store, a fire station, and Downtown Bellmont.
- Downtown Bellmont is one long Main Street with eight buildings you can walk into. Everything you film goes into one video, which ends when you get back to the bus stop.
- Start at your car, walk the street and head inside with the camera recording. Everyone has something to say, and most conversations run several back-and-forths. Each reply has a tone and a legal accuracy, and the game tells you which it was and why.
- Watch four stats:
  - **Composure:** when it drops, the calm options lock.
  - **Legal Risk:** if it maxes out, you're arrested.
  - **Credibility:** multiplies your long-term growth.
  - **Views:** drama spikes them, but drama without credibility brings a backlash later.
- Edit your footage. Pick your clips and a title, then publish and read the comments.
- If you're wrongfully detained while doing everything right, you can win a settlement.
- Unlock plain-language entries in the legal codex as you go.

## A living town

- **Streets and crowds:** every location has a busy street with traffic and a crosswalk, and pedestrians who notice your camera. Each passerby has a personality (friendly, shy, grumpy, curious, busy, a fan, an influencer, a skeptic, chatty, oblivious, a hothead or paranoid) that shapes what they say, with 190 different reactions. Some do more than talk: they block your shot, follow you, ask for a selfie, rant about the city, run off, dance for the camera, or call the police on you. A hothead might snap the second they see the camera: some yell and storm off, some want to argue it out, and some grab for your phone. People walk at their own pace and take their own routes: joggers, strollers, people in a hurry, and dog walkers with their dogs. Most will stop for a quick interview.
- **Things to film:** posted rules, signs and landmarks. Film the posted rules and you can point to them when staff confront you. You can also pick up complaint forms, file a public records request, and wander into back rooms (employees-only areas count as trespassing).
- **Live events:** traffic stops, fire trucks, protest marches, customer meltdowns, a city council meeting with public comment, a courtroom in session, and trains pulling into the station. Also: an officer sent to check you out after someone calls it in, a passerby who faints, a runaway dog, a street musician, a TV news crew, a fender bender, and skaters cruising through. Every visit plays out differently: most visits have one to three events, and marches vary in size and cause.
- **Random moments:** honking drivers, pigeons, dropped groceries, someone arguing on the phone, a couple bickering, people asking for directions, someone tripping, delivery riders, and the occasional dog that won't wait for the grass. Some places change between visits too: at Fire Station 3 you might find a medical call, someone being checked out on a bench, or a quiet wash day.
- **Side quests:** three bonus goals per location, paid requests from your live chat, a records request that comes back a few videos later, and a rival auditor who shows up to steal your views.
- **Sound:** every place has its own soundscape, and people talk in voices you can follow. See [Sound](#sound) below.

## Sound

Every sound is generated in the browser, so there's nothing extra to download. Turn sound and music on or off on the town map or in the pause menu.

- **Places sound different.** Each location is built in three layers: a steady background (air handling and fluorescent hum indoors; traffic, wind and leaves outside), sounds tied to a spot (fridges humming in the store, the fountain at Trust Plaza, the festival stage in the park, a boat radio at the harbor, music from a café or lounge), and one-off sounds at random times so nothing repeats on a loop. A post office has stamps, receipt printers, tape guns and a "now serving" chime. The library has turning pages, a book cart and a ticking clock. The courthouse has a gavel and a metal detector. The harbor has gulls, buoy bells, rigging and the foghorn. Halvern adds sirens, a jackhammer, a helicopter, steam vents and the elevated train.
- **Loudness follows real measurements.** Places are set relative to each other using published noise levels: a library is quietest, offices and counters are in the middle, and busy streets and the subway platform are loudest. The subway train arrives with a roar, clatter and brake squeal.
- **Rooms echo.** Each room has its own echo based on typical reverb times: short in an office, longer in the courthouse rotunda and the subway. Walls muffle the street when you're inside, and you hear the door as you go in or out.
- **Footsteps match the floor:** marble, tile, carpet, vinyl, wood, grass, asphalt or concrete. Other people's footsteps are audible too.
- **Voices.** Everyone speaks in a soft made-up babble built from the actual words of their line, timed to the text as it appears, so long lines sound long and questions rise at the end. Each person has their own pitch and speed, and kids sound younger. Mood changes the voice: angry lines are louder and sharper, nervous ones waver, happy ones bounce, and library talk drops to a whisper. Your own character has a voice too. PA announcements and police radios sound like they come through a speaker.
- **People talk to each other.** Crowd chatter grows with the size of the crowd near you. People standing together hold back-and-forth conversations, and customers and clerks talk across the counter while the register and printer go. They stop when you walk up to talk to one of them.
- **The crowd reacts.** Bystanders gasp when an argument turns heated, go "ooh" at an escalation or an arrest, sometimes clap when you cite the law correctly, shout when a fight starts and murmur after it ends. Start recording near someone and they might say "huh?". In the library, someone shushes a loud argument. Dogs bark when you get close.
- **Talking takes the focus.** Background sound dips while someone is speaking to you so you can follow the conversation.
- **Answer and fight cues.** A short sound tells you how each answer landed: a bright chime when you're right (with a page flip when you cite the law), a soft bonk when you're wrong, a sour slide when you overstep, and a tense low note when you escalate. When someone squares up to you there's a tension sting, a sharp alert the moment they actually swing (that's when self-defense is lawful), and a relief chord when they back off.

The approach borrows from how other games handle sound: layered beds plus placed loops and random one-shots, crowd chatter that scales with how many people are nearby, and character voices built from the text with a pitch for each character and emotion in the delivery rather than real words.

## The AuditKing story

After a couple of videos, AuditKing, a rival auditor with a big channel, crashes one of your audits. That starts a four-part story:

1. **The run-in.** AuditKing tries to take over your video. How you handle it shapes the first upload AuditKing posts about you.
2. **The collab.** AuditKing invites you to film together, then starts screaming at the staff. Step in, join in, or stay out of it.
3. **The fan swarm.** AuditKing's fans, the KingCrew, track you down on your next audit and try to bait you on camera.
4. **The showdown.** A live debate in front of a crowd. A crowd meter tracks every answer: get the law right and keep your cool to win the crowd. Lose and you can come back for a rematch.

Between visits, AuditKing's uploads and DMs pop up on the town map, and a strip at the top shows where to go next. Win the debate and AuditKing comes around, stops by your audits now and then, and gives you shoutouts that bring in subscribers.

## Getting attacked

Some people lose it. When someone comes at you, the game drops into a slow-motion first-person view with pepper spray in your hand (if you've bought it).

- While they're only yelling, don't spray. Back up or wait. Spraying someone for words is assault, and you'll be arrested.
- Once they actually swing, self-defense is lawful. Aim for the face and hold spray.
- The moment they back off or walk away, stop. Spraying someone who is leaving is assault too.
- You can also back up, block, or try to talk them down. Police and security never attack you.

## Gear and wardrobe

You start with a cracked phone. Videos pay ad money, tips and, once you're big enough, a sponsor.

- **Cameras** (phone stick, gimbal, mirrorless, cinema rig) boost views and battery life.
- **Mics** (clip-on, shotgun, wireless lav) boost subscribers.
- **Extras:** pepper spray, a power bank, a rights card that hints the best reply once per level, cloud backup so you can post after an arrest, a chest mount for an extra clip, and an editing app.
- **Gadgets:** 12 one-time buys that change how you play: a travel mug (start at full composure), a first aid kit (help people who faint), channel stickers (friendly people subscribe), comfy insoles (walk faster), spare batteries, noise-cancelling earbuds, a pocket law book (use the rights card twice), a police scanner (one more live event per visit), a ring light, a camera drone that follows you outside, a livestream backpack (bigger tips) and a 360 camera (one more clip).
- **Channel upgrades:** six tracks you keep leveling: thumbnail artist, community team, ad sales, fan club, legal hotline and media training. Each level costs more than the last, so there's always something to save for.
- **Wardrobe:** about 120 items across hats, face, tops, pants and shoes (varsity and puffer jackets, blazers, hi-vis vests, cowboy hats, headphones, shorts, high-tops and more), plus free skin tones, 11 hairstyles, 12 hair colors and 5 facial hair options. Try things on before you pay.

Gear, gadgets, channel upgrades and your outfit travel with your save code.

## Tip line, sponsors and HQ

After your third video, viewers start sending tips. Each tip is an assignment at one location, with something waiting for you there:

- **A supervisor who orders you to delete your footage.**
- **A brand-new NO FILMING sign.** Whether it counts depends on the place: a park or sidewalk is a public forum, a store is private property.
- **A nervous employee with a tip.** Protect your source and they hand you a lead for a follow-up records request at City Hall.
- **A clerk who refuses public records requests.**
- **AuditKing,** your rival, filming at the same place.

Finish an assignment's goals and it pays when you publish, plus a subscriber bonus. New tips keep coming, so there is always something to do after you've seen every location.

At 1,000 subscribers, **sponsors** offer deals with conditions, like "no sarcastic replies" or "get an A". Keep the deal and they pay. Break it and they pull out for a while.

**Headquarters** is where the money goes once you own all the gear:

- **Crew:** a lawyer on retainer (no subscriber loss on arrests, footage returned, full settlements), a camera operator who follows you and adds a clip slot, and a video editor. Each one is paid every time you publish. If you can't pay them, they quit.
- **Upgrades:** three studio tiers and a merch store.
- **Free Press Fund:** donations unlock milestones that help your channel and the town.
- **Awards** at 100K, 1M and 10M subscribers.

Your crew, upgrades, fund total and AuditKing story progress travel with your save code too.

## Port Calder

Once you have **25,000 subscribers** and **5 tip-line assignments** done, the **🧭 TRAVEL** button on the map lets you move up the coast for $25,000. Your subscribers, money, gear and crew come with you. After the move, travel between towns is free, and each town keeps its own grades.

Port Calder is in a different (fictional) state, and its laws change how you play:

- **Stop and identify.** If police lawfully detain you, you have to give your name. Refusing gets you arrested here. You still don't have to answer other questions.
- **All-party consent.** Recording a private conversation, like a closed-door talk in a manager's office, needs everyone's permission. Open filming in public places is still fine.
- **A 25-foot buffer.** When an officer is working, like a traffic stop or a detention, a ring shows the 25-foot line. After a warning, staying inside it gets you arrested. Film from outside it.

The 13 familiar places are reskinned for a harbor town, and there are three new maps:

- **Port Calder Waterfront:** Water Street, with the boardwalk, two piers and five buildings you can walk into (the ferry terminal, post office, City Hall, police department and library). It all goes into one video, like Downtown Bellmont.
- **Ferry Terminal:** buy a $6 ticket to get past the passengers-only gate, then film the ferry coming and going.
- **State Capitol:** a domed rotunda, a security checkpoint, lawmakers talking in private, and a committee hearing where you can testify.

## Halvern City

After you live in Port Calder, reach **75,000 subscribers** and finish **8 tip-line assignments**, the **🧭 TRAVEL** box lets you move to Halvern City, a big (fictional) city, for $60,000.

Halvern's laws:

- **Permits are for productions.** Crews with trucks, lights and closed sidewalks need a film permit. Someone filming with a phone or a handheld camera doesn't, even for a paid channel. Officers and building staff will tell you otherwise.
- **Right to Know.** When police stop you, they have to give their name, rank and badge number, tell you why they stopped you, and tell you that you can refuse a search. Halvern has no stop-and-identify law.
- **Privately owned public plazas.** Some plazas belong to a building but have to stay open to the public in exchange for a bigger tower. The owner can post reasonable rules, but can't close the plaza or throw out people who are following them, filming included. The building's lobby is still private.

The 13 familiar places get city looks and names (Midtown Precinct, Union Green, Federal Plaza and more), the sky is full of towers, and the streets are busier. New events: a TV show filming on your street (walk into a take and the director yells cut), officers telling you that you need a permit, and street stops. Three new maps:

- **Halvern Avenue:** a long avenue with seven doors you can walk into (the subway, post office, permits office, City Hall, Midtown Precinct, library and Trust Plaza), food carts, newsstands and an elevated train that rumbles past.
- **14th Street Subway:** buy a $2.90 ride to get past the turnstiles, film the trains coming in, tip the musician, and deal with a transit officer who says filming isn't allowed.
- **Trust Plaza:** a privately owned public plaza under the Halvern Trust tower, with a fountain, a security guard, a private party roped off across half the plaza, and the PUBLIC PLAZA sign that says what the owner can't do.

In Halvern, the AuditKing showdown happens in Trust Plaza.

## Controls

| Key | Action |
|---|---|
| WASD / arrows | Move |
| Z / X or drag | Turn camera |
| V | Switch between chase cam and chest cam |
| E | Talk / continue |
| 1-5 | Pick a reply |
| R | Start / stop recording |
| Q | Use the rights card |
| B (hold) | Breathe to recover composure |
| Tab | Legal codex |
| Esc | Pause |

In a fight: mouse to aim, hold click or Space to spray, S to back up, hold B to block.

On a phone or tablet:

| Touch | Action |
|---|---|
| Left thumb | Joystick to walk |
| Drag on the right side | Look around |
| TALK | Talk to the person nearby, or wrap up at the exit |
| Reply cards | Tap one to say it |
| BREATHE (hold) | Recover composure |
| VIEW | Switch cameras |
| REC pill | Start / stop recording |
| Book / pause buttons | Codex / pause |
| In a fight | Drag anywhere to aim, hold SPRAY, hold BLOCK, tap BACK UP |

## Saving

The game saves by itself in your browser: after every video, every finished conversation, and whenever you pause or leave the page. Pause > **Save and quit** keeps your place mid-level, and the title screen offers **Continue**.

Saves live in each browser on each device. To move your channel between your phone and your computer, or to keep a backup, use **Save code** on the title screen, the town map or the pause menu: copy the code, then paste it with **Load a save code** on the other device. Clearing your browser data erases the save in that browser.
## Disclaimer

This is a game, not legal advice. Laws vary by state and change over time, and real situations turn on details. Talk to a lawyer about anything real. The game takes place in Bellmont, a fictional town in a fictional state.
