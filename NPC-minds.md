# NPC Minds

The people of this world remember. A bartender knows the face of a regular and what they drink, a carter remembers who pulled his wagon out of the ford last week, a child remembers the stranger who played catch with her and runs up to ask again, and a whole village knows, within a day or two, what the few who saw it saw. Memory is what turns the residents of [Non-Player Characters](NPCs.md) from a crowd into people with whom a story can keep going, over days and weeks, without a quest giver to start it. On top of that memory sits an optional AI layer, in which a player can make small talk with anyone, by keyboard or by voice, and hear an answer that fits who that NPC is, what they remember, and what is in front of them, and in which the people of a town react aloud to what happens around them in their own words.

This document is the conceptual design. Its implementation in Unreal Engine 5, from the memory records to the conversation and voice pipeline and the legal rules they follow, is set out in [NPC Minds (Technical)](<NPC-minds (Technical).md>).

## Who They Are

Every resident is somebody in particular. Each has a profile: a trade, a home, a family and neighbours, habits, opinions about the town and the people in it, and what they know about the world, which is what their life has taught them and little more. On top of the profile sit a few traits of character — brave or timid, warm or wary, greedy, devout, gossipy, proud — and the traits decide much of how a person behaves when something happens. A timid baker bolts her shutters at the first shout and a brave one comes out with a rolling pin; a warm innkeeper knows a newcomer's name by the second evening and a wary one takes a month; a gossip passes on everything they hear and a discreet neighbour keeps it to themselves. Two people with the same trade in the same street are never the same person.

The people who carry a settlement's authored stories, a quest giver, a shrine keeper, a foreman stretched past breaking, are written by hand. Everyone else is drawn from the same pieces: a profile built from the settlement's place, size, and trades and from the family and neighbours a resident already has, so a whole city of thousands is populated by people who fit where they live.

## What an NPC Remembers

Every NPC remembers what happens to them and around them: who they met, what was done, what was given or taken, what was talked about, and how it felt. Most of it is short-term memory. A stranger who bought a drink, a passer-by who asked the way, a neighbour's argument in the street are remembered for a few days and then fade, exactly as they would for a person. Two things move a memory into long-term memory. The first is repetition: the same person coming back to the same stall, the same game of catch played on different days, the same topic raised again and again. The second is weight: a rescue, a theft, a gift that mattered, a fight, a kindness at a bad moment. A single strong moment is remembered for months; the trivial is gone within a week; and the things that defined a relationship, the person who saved a life or killed a brother, are remembered for years.

Memory is about people as much as players. Residents remember each other: who owes whom, who quarrelled, whose child was hurt, who is courting whom. The same memory that lets a guard recognise a returning player lets a widow remember which neighbour sat with her through the winter.

Forgetting is part of the design. An NPC keeps a limited number of people in mind, and those who matter least slip away first. A player who stops visiting a town becomes, over the seasons, a face that someone half remembers, and then a stranger again.

## Stories That Keep Going

Because memories carry what was left unfinished, small stories continue on their own. A child who was promised another game asks for it the next time she sees that player, and if the player keeps coming back, the child comes running when they arrive. A blacksmith who was told about a rare ore in the hills asks, a week later, whether the player found it. A bartender who heard a player was hunting the [Royal Dragon](Creatures/Royal-dragon.md) asks how it went, and says nothing at all if the player is limping. A carter who was robbed on the road remembers the face of the robber and the face of the one who helped him, and treats both accordingly the next time either stops at his yard.

These threads are not quests. They pay nothing and track nothing on any journal. They are how a settlement shows that it noticed a player, and the reward for following one is a person who now knows you.

## Gossip

People talk. Strong memories spread from those who saw something to those they meet: a neighbour over the fence, the regulars at the tavern, a carter passing through the next hamlet. A story weakens as it travels, the second teller less sure than the first, the third repeating a rumour, and after two or three tellings it stops. It stays local, carried around a settlement and to its neighbours along the routes their people walk, so a player's deeds are known where they were done and talked about a day's travel further, and unknown beyond. News of a large event goes further than that. It travels with the refugees, the carters, and the letters it sets in motion, as [A World That Answers](Living-world.md#how-an-event-travels) describes, and what arrives far away is the event itself and seldom who was there.

Gossip shapes how individual people treat a player: whether the baker smiles, whether the guard watches them a little longer, whether a mother calls her child in. It never moves a faction's standing. That stays the work of the [Reputation System](Reputation-system.md#witnesses), which moves standing only from what its own people witnessed, so a rumour cannot ruin a player by itself and a player cannot buy a faction's trust by charming its gossips. Gossip carries what NPCs saw done to their own people; a killing between players is no NPC's business, as the Reputation System already holds, and no rumour turns into a bounty.

## Town Mood

A settlement feels what happens to it, as a whole. Its mood is set by recent events and fades back toward its ordinary self over days: fear after a dragon attack or a raid, grief after deaths, plenty after a good harvest or a profitable season, celebration on feast days, unease when the roads have gone quiet. Mood shows in everything at once. After an attack people keep their doors shut, walk quickly, and talk low, and the tavern is half empty; after a harvest there is music in the square and people linger in the street. It shapes what people say and how readily they talk to strangers, and the [score](Audio-direction.md) follows the town's mood as it follows the land's.

## Lives That Move On

Residents' lives change over the weeks a player knows them. Two neighbours who have been courting marry, and the square is decked for it. A quarrel over a field boundary becomes a feud that the whole street takes sides in. A smith takes on an apprentice, and the boy who used to hang around the forge is now working at it. A raid leaves dead, and the town holds a funeral; the dead baker's stall stands empty until someone new takes it on, and her neighbours remember her. These changes follow from the residents' relationships and the town's mood and fortunes, play out where players can see them, and are remembered like anything else, so a player who was at the wedding is someone the couple remembers.

## News in the Square

In towns and cities, a crier or a notice-reader turns the town's talk into news. At set hours they read out the strongest local news the town has heard — the burned bandit camp, the dragon seen over the eastern farms, the wedding, the price of grain — along with the work that most needs doing, so a player arriving in a town learns what has been happening there and where help is wanted. The crier tells only what the town knows and believes, with the same uncertainty gossip carries, so a rumour is read out as a rumour.

## Remembering Without Knowing Everything

An NPC remembers only what it could know. It saw something, was there when it was said, or heard it from someone who did. It never knows what a player did elsewhere unless the story reached it, and it never recognises a player it has not met, so familiarity grows slowly. A stranger is greeted as a stranger, a regular is known by face, and only someone a person knows well hears that person speak of their own life.

Memory never becomes a lever on the rules. Bringing the same gift every day stops pleasing an NPC long before it becomes a strategy, and no amount of friendship makes a merchant sell below the market or a guard look away from a theft that the Reputation System has already counted.

## Companions on the Road

The people who travel with a player remember the road more richly than anyone else. A hired guard or a companion of [Non-Player Characters](NPCs.md#hired-guards) keeps the trips they shared: the fight at the ford, the night the rain would not stop, the dragon that passed over without seeing them. They bring it up later, by a fire or on a familiar stretch of road, and a guard who has been through hard days with an employer stands by them more steadily than one hired yesterday. A companion remembers the bad too, a comrade left behind or wages paid late, and says so.

## Foes Remember as the World Does

Bandits, raiders, and the people of hostile camps remember too, and what they remember surfaces as information in the world rather than as a change in them. A gang whose camp was burned talks about it, and the story reaches the taverns along the road. A survivor tells others what the stranger who killed their friends looked like. None of them grows stronger, takes a new title, rises in a hierarchy, or changes their look because of a player, and creatures carry no memory of individual players beyond the threats of [Taming and Control](Taming-and-control.md). The game tells the story of a feud through the people who talk about it, not through a foe that remakes itself around the player.

## Talking Freely

Most conversation in the world is written: the greetings, the haggling, the quest dialogue, and the lines with which a child asks for a game or a bartender asks for an empty mug. Those lines are chosen and filled from what the NPC remembers and what is around it, so they already know a player's name and the mug's place on the bar, and they work for every player on every machine.

Players who switch on the AI layer can go further. They type, or speak aloud, and the NPC answers in its own words: a bartender complains about the cold and asks the player to pass the mug to their left, a child asks whether anyone wants to play with the ball at her feet, a ferryman haggles over the price and grumbles about the river. This is small talk, the part of a world that written dialogue can never cover, and it is what the layer is for. The NPC's words come from a language model, and the model is given only what that one person would know: their own profile, written by a designer — their trade, family, home, habits, fears, and what they think of the town — together with what they remember, what they can see around them, and what is common talk in their settlement. A farmer knows crops, weather, her neighbours, and the road to market. She does not know the history of a distant realm, the stats of a sword, or anything outside the world, and asked about such things she says what a farmer would: that she has no idea, or that someone in the city might.

What an NPC does is never decided by what it says. Where it walks, what it picks up, whom it serves, and whether it fights or flees are decided by the same behaviour every NPC runs, and free conversation can only colour that with a few gestures and expressions. Talk cannot create or hand over anything of value, open or change a quest, change a price, or move standing. A player who talks a guard into anything has a nice conversation with a guard who still does their job.

## Voices in the World

The same layer lets NPCs react aloud to what happens around them, in their own words rather than from a short list of stock lines. When a [Royal Dragon](Creatures/Royal-dragon.md) passes low over a market, the stallholders curse and duck, a mother pulls her children under an awning, and an old man swears it is the same beast that took his cattle twenty years ago. When a fire breaks out, people shout for water and name whose house it is. When rain comes, the fishwife complains about her wet stock. The behaviour system decides who reacts and how they move; the model only finds the words, in character, from the event and what each speaker knows and remembers. Players without the AI layer hear the written reaction lines instead, so the town reacts for everyone, and those with it hear it react in more voices.

People also notice the players who pass them, and the ones with something to sell say so. A blacksmith working at an open forge sees a passer-by with a notched sword on their belt and calls out that she can put an edge back on that. A healer at her door notices a limp and offers to look at it, a tanner eyes the pelts on a pack horse and names a price, and a tailor tuts at a torn cloak. They notice only what can be seen or heard from where they stand — the gear a player wears and holds, its wear, a limp or a bandage, a dripping cloak, the load on a mount — never what is packed out of sight, and they call out to the same player only now and then, so a walk down a market street brings a few offers rather than a chorus. The behaviour system decides who calls and to whom; written callouts cover every trade, and with the AI layer on the words are the NPC's own, built from the same cues.

## Work Woven into Talk

Quests reach the player through the people who need them done, and the AI layer lets those people raise them the way people do. The game gives an NPC's model the work that NPC has to offer, the [quests](Quests.md) that belong to them, and the model may bring one up when the conversation turns that way: the bartender who is complaining about the cold mentions that the woodcutter has not come down from the hills in three days, and that someone ought to look. When the player shows interest, the NPC offers the quest itself, exactly as written, with its real terms; the model can open the door to a quest, but the quest, its reward, and its accepting are the quest system's own.

The behaviour system can also lean on a conversation. When something matters — a quest is urgent, a warning must be given, a story thread is due — it tells the model which subject to steer toward and how firmly, so a worried mother keeps returning to her missing son however the player tries to change the subject, and a guard who has been ordered to turn strangers away gets to that point before long.

What the player has counts too. A player who takes on a quest to fetch something and already carries it can show it, and the NPC sees it and answers accordingly: surprised, pleased, a little suspicious of how quickly it turned up. The game confirms that the item is really there before the NPC is told of it, and handing it over still goes through the quest's own steps. Written dialogue covers the same moment with its own line, so the reaction does not depend on the AI layer.

## Speaking Aloud

A player who turns on the microphone can speak to NPCs with push-to-talk, and the NPCs answer aloud in voices of their own. Speech is turned into text and the recording is discarded at once; nothing a player says aloud is kept as sound. NPC voices are made by speech synthesis from voices licensed for the purpose, never copied from a real person. The conversation is also written out on screen as it happens, so it can be followed in a noisy tavern or with the sound off.

## Honesty with Players

The AI layer is switched on by each player, and when they switch it on the game tells them plainly that NPCs will then speak words produced by an AI system, in free conversation and in their reactions to the world; the conversation window carries the same note every time it opens, and the notice stays in the settings. The written lines of the world need no such note, because a person wrote them. A player can see what the world remembers about them and can clear it, and when an account is deleted every memory of that character goes with it. That includes their name in songs, on stones, and in town chronicles, where a stranger takes its place. These rules follow from European law on AI systems and personal data, which [NPC Minds (Technical)](<NPC-minds (Technical).md#9-legal-rules>) sets out.

## Continue Reading

Continue with [NPC Minds (Technical)](<NPC-minds (Technical).md>) for how memory and conversation are built, [Non-Player Characters](NPCs.md) for the people who carry these minds and the living settlements they fill, [A World That Answers](Living-world.md) for how events reach them, the [Reputation System](Reputation-system.md) for how factions judge what their people witnessed, and [Content and Tone](Content-and-tone.md) for the limits every NPC's words stay inside.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
