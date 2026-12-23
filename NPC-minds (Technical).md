# NPC Minds in Unreal Engine 5

A technical design and implementation research guide based on the [NPC Minds specification](NPC-minds.md), covering the memory records NPCs keep, how memories are written, promoted, forgotten, and passed on, the story threads that continue between visits, the optional free-conversation and voice layer, and the legal rules all of it follows.

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine, vendor, and legal facts were checked on 7 December 2026 and are linked where first used. Much of the legal material comes from law-firm summaries rather than the primary texts, and the patent reading is not a lawyer's; [section 9](#9-legal-rules) marks what counsel must confirm. The code is an implementation sketch: it shows the shape of the data and the order of the logic.

Two findings shape the design. First, shipped games that give NPCs memory store small, tagged, expiring events and relationship values, not free text: RimWorld's opinions are timed "thoughts" with stack limits ([RimWorld wiki](https://rimworldwiki.com/wiki/Opinion)), and Monolith cut the early Nemesis system's richer per-relationship memory back for legibility ([GameSpot](https://www.gamespot.com/articles/shadow-of-mordor-s-nemesis-system-was-inspired-by-/1100-6423740/)). Research agents with free-text memory streams, such as [Generative Agents](https://arxiv.org/abs/2304.03442), retrieve by recency, importance, and relevance, which this guide borrows for its scoring. Second, language-model NPCs work as an optional layer and fail as a foundation: Krafton found cloud models too slow for live speech in PUBG Ally and moved to a small on-device model under a behaviour tree ([NVIDIA](https://developer.nvidia.com/blog/how-krafton-built-pubg-ally-a-co-playable-character-powered-by-nvidia-ace/)), and the chatbot NPCs of Where Winds Meet were flooded with abuse and talked out of quest conditions by players ([PC Gamer](https://www.pcgamer.com/games/rpg/wuxia-mmo-where-winds-meet-is-full-of-ai-chatbot-npcs-and-people-are-doing-all-the-standard-obscene-stuff-to-them-i-made-him-think-that-my-character-was-pregnant-with-his-child), [Kotaku](https://kotaku.com/where-winds-meet-ai-npc-llm-chatgpt-steam-2000650074)). Memory is therefore structured and always on; free conversation reads that memory, never writes the rules, and the game is complete without it. Grand Theft Auto VI is often cited for lively crowds, but Rockstar has published no description of its NPC systems, and Take-Two states that generative AI has no part in the game ([GamesRadar](https://www.gamesradar.com/games/grand-theft-auto/their-worlds-are-handcrafted-gta-6-owner-says-generative-ai-has-zero-part-in-what-rockstar-games-is-building-despite-take-two-boss-being-enthusiastic-about-ai-in-game-development)); what its trailers show — groups, carried props, people pointing and filming — reads as alive through authored behaviour alone, which is why this design's written reactions and ambient behaviour are the foundation and the model only varies the words.

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [Memory Records](#2-memory-records)
3. [Writing, Promoting, and Forgetting](#3-writing-promoting-and-forgetting)
4. [Story Threads](#4-story-threads)
5. [Gossip](#5-gossip)
6. [Hostile Memory](#6-hostile-memory)
7. [The Conversation Layer](#7-the-conversation-layer)
8. [Voice](#8-voice)
9. [Legal Rules](#9-legal-rules)
10. [Profiles, Mood, and Life Events](#10-profiles-mood-and-life-events)
11. [Companions](#11-companions)
12. [Design Validation Cases](#12-design-validation-cases)
13. [Further Reading](#13-further-reading)

---

## 1. Pipeline Overview

```
Server (authoritative)                                               Client (opt-in)
----------------------                                               ---------------
perception, interactions, trades, ──► UNpcMemorySubsystem ──► resident record (memory block)
witnessed acts, conversation topics     │ write, promote, decay, evict        │ persisted with the
                                        │                                     │ settlement (section 2.4)
                       gossip batches ◄─┤                                     │
                                        ▼                                     ▼
                       StateTree: templates, story threads ──► written lines to every client
                                        │
                     free conversation ─┼─► context packet ──► language model (on device or server tier)
                                        │                         │ JSON: speech, gesture, topics, note
                                        └── validate, filter ◄────┘
                                                 │
                                   speech text + whitelisted gesture ──► TTS ──► NPC voice
```

Memory lives on the server with the resident record of [Settlement Generation (Technical)](<Settlement-generation (Technical).md#53-simulation-levels>), so every player meets the same NPC with the same memories. Written dialogue, chosen from memory by the NPC's StateTree, reaches every client. Free conversation is a private exchange between one player and one NPC, which reads the memory and returns only words, a gesture, and topics for the memory to note.

## 2. Memory Records

### 2.1 Events

An event is a small tuple, never text. Dialogue is rebuilt from its topic and a template, which keeps storage small and stops an NPC from repeating a stored sentence.

```cpp
enum class EMemoryKind : uint8 { Met, Traded, Gift, Help, Harm, Theft, Played, Talked, Witnessed, Told };

struct FMemoryEvent              // 16 bytes
{
    EMemoryKind Kind;
    uint16 TopicId;              // what it was about: an item, a place, a creature, a person, a theme
    int8 Valence;                // -100..100, how it felt
    uint8 Salience;              // 0..255, weight: stakes and emotion times novelty
    uint8 Count;                 // repetitions folded into this event
    uint8 DaysSeen;              // distinct world days it recurred on
    uint8 Reliability;           // 255 first-hand; lower for gossip (section 5)
    int32 WorldDay;              // last occurrence
    uint32 LastMentionedDay : 16, Flags : 16;   // mention cooldown; second-hand, open thread, etc.
};
```

### 2.2 Short-Term and Long-Term

Each NPC keeps a short-term ring of 8 events, shared across everyone it met, which expire after 1 to 3 world days. Long-term memory is a set of relationship records, one per remembered player or resident:

```cpp
struct FRelationship
{
    FEntityRef Who;              // a character id or a resident id
    int8 Affinity;               // -100..100
    uint8 Familiarity;           // 0..255: stranger, face, known, close
    int32 LastSeenDay;
    FMemoryEvent Events[4];      // long-term events about this one
    FStoryThread Thread;         // at most one open thread (section 4)
    FConversationNote Note;      // only after free conversation (section 7.4)
};
```

An NPC holds at most 32 relationships, reference values like every number in this guide. A relationship is about 100 bytes, and a conversation note adds up to 200 more, so an NPC's whole memory stays under 10 kilobytes even with every note filled, and a great city of 5 000 residents holds at most about 50 megabytes whatever the number of players, because the cap is per NPC.

### 2.3 Familiarity and What an NPC May Say

Familiarity gates what reaches dialogue. At stranger level an NPC uses no name and no memory; at face level it recognises the player and the most salient shared event; at known it uses the player's name and any event; at close it speaks of its own relationships and troubles. Familiarity rises with distinct days met and with salient events, and falls slowly when the player stays away.

### 2.4 Persistence

The memory block is part of the resident record and is written back with it, as the record already is when a resident's actor is removed. Records away from players are not simulated; their decay is applied on load from the elapsed world days, in the same lazy pattern the settlement guide uses for population.

## 3. Writing, Promoting, and Forgetting

**Writing.** The server writes an event when an NPC takes part in or perceives something: a trade, a gift, help, harm, a theft, a game played, a topic raised in written or free conversation, or an act it witnesses through [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine). The witness test is the [Reputation System](Reputation-system.md#witnesses)'s own, so an NPC remembers exactly what it could have seen. A repeat of an event already in the ring folds into it, raising `Count` and, on a new day, `DaysSeen`.

**Salience.** Each kind has a base weight — a rescue or a killing near the top, a theft or a gift in the middle, a greeting at the bottom — scaled by the stakes involved and by novelty, which falls with each repetition of the same event on the same day. Repeated identical gifts reach a stack limit after which they add nothing, and affinity can rise only so far in one world day.

**Promotion.** An event moves into the long-term record of the one it concerns when its salience passes a threshold or when it has recurred on at least 2 distinct days with a count of 3 or more, the spaced repetition that turns a habit into a memory. If the NPC already holds 32 relationships, the one with the lowest product of salience and recency is evicted.

**Forgetting.** Long-term events decay with a half-life set by their salience: about 5 days for the trivial, 60 for the significant, and 365 for the defining. An event below a floor is dropped, and a relationship whose familiarity has decayed to zero and that holds no events is removed.

## 4. Story Threads

A story thread is an open matter between an NPC and someone it knows: a game promised, an ore the player said they would look for, a debt, a hunt the bartender heard about. It is a small state machine on the relationship — opened, deferred, due, closed — with a topic and a due day. When the player comes within reach of the NPC on or after the due day, the NPC's [StateTree](https://dev.epicgames.com/documentation/unreal-engine/state-tree-in-unreal-engine) runs a thread task: it walks over and speaks a written line chosen by thread type and filled from the topic and the scene. A child's play thread opens whenever a game is played and comes due on the player's next visit; the ball she offers is a [Smart Object](https://dev.epicgames.com/documentation/unreal-engine/smart-objects-in-unreal-engine) the play task finds near her. A thread that is ignored twice closes with a small affinity loss; one that is honoured raises familiarity. A thread never grants an item or reputation; its reward is the relationship.

## 5. Gossip

Gossip is a batch job on records, not a per-tick behaviour. When two residents' schedules bring them together — the tavern in the evening, the market, the well, a carter's stop in a neighbouring hamlet — the server exchanges up to the 2 most salient first-hand events each holds that the other lacks. The receiver stores a `Told` event with its reliability and valence reduced, and it can pass it on again with less, until after 3 hops nothing remains. Gossip crosses only routes that residents actually travel, so it stays in a settlement and its neighbours. Second-hand events decay twice as fast as first-hand ones. A world event of [section 10.5](#105-needs-from-events) is the exception: it enters the gossip pool of each settlement its needs reach, on the day they open there, with the parties left out beyond the reach of ordinary gossip.

Gossip changes how individual NPCs greet and speak to a player, through affinity and familiarity. It never writes faction standing, which the Reputation System moves only from witnessed acts, and an event about a killing between players is never created, because no NPC judges one.

## 6. Hostile Memory

Hostile NPCs — bandits, raiders, the people of hostile camps — write memories like anyone else, but their memories have exactly one outlet: rumour. A hostile group's notable events about a player become `Told` events in the gossip pool of settlements their survivors reach or trade with, so the story of a burned camp is heard in the taverns along the road. A hostile NPC's statistics, rank, title, equipment, appearance, behaviour toward a specific player, and dialogue toward that player never change because of an encounter with that player, and no hierarchy among hostile NPCs reorders after a fight. Creatures keep only the threat memory of [Taming and Control (Technical)](<Taming-and-control (Technical).md>). This boundary is drawn around the Warner Bros. patent of [section 9.5](#95-the-nemesis-patent) and is reviewed by a patent attorney before launch.

## 7. The Conversation Layer

### 7.1 Written Dialogue

Every line an NPC starts is written: greetings, barks, trade, quest dialogue, story threads, and requests such as the bartender's. A line is a template with slots filled at runtime from memory — the player's name at known familiarity, a topic, a past event — and from the scene, through Smart Object queries: the nearest empty mug, which side of the NPC it lies on relative to the listener, the ball at the child's feet. Written lines reach every client in range and need no AI notice.

### 7.2 Free Conversation Tiers

The AI layer — free conversation and spoken reactions — is off by default and has three tiers, chosen per player in the settings:

| Tier | Where the model runs | Who can use it |
|---|---|---|
| Off | — | Everyone; written dialogue only |
| Local | A small language model on the player's GPU, beside the game | Players with spare video memory; the game measures headroom and refuses the tier when the renderer needs it |
| Server | A small open-weight model hosted by the game per cluster, in the EU | Every subscriber, within a per-player turn budget |

The local tier follows the PUBG Ally pattern: Krafton ran a quantised model of about 2 billion parameters that fit in the video memory PUBG leaves free on 8 GB cards, and a photoreal renderer leaves less, so the local tier is for well-equipped machines. Vendor runtimes such as [NVIDIA ACE](https://developer.nvidia.com/ace-for-games) serve NVIDIA hardware; Epic's [Neural Network Engine](https://dev.epicgames.com/documentation/unreal-engine/neural-network-engine-overview-in-unreal-engine) is a Beta runtime abstraction, not a language-model framework, and Epic ships no language-model feature in 5.8. The server tier is the baseline every subscriber can reach.

### 7.3 Context and Output

The model knows only what the packet gives it, and the packet holds only what this NPC would know. Each turn the server assembles:

- the NPC's profile, written by a designer in the game's voice: trade, family, home, habits, fears, opinions, and the bounds of their knowledge, with the subjects they know about and the answer they give to anything else;
- the settlement's common talk: the current news, prices, weather, and the gossip the NPC has received (section 5);
- its mood and current StateTree task, the time, the weather, and the place;
- up to 8 nearby Smart Objects with their direction relative to the listener;
- the relationship record and its conversation note, at the familiarity the player has earned;
- the quest hooks of [section 7.6](#76-quest-hooks), the active directive of [section 7.7](#77-directives), and any item the player has shown ([section 7.9](#79-shown-items));
- the last few turns.

The model is a small model chosen and tuned for in-character dialogue and given no world encyclopaedia, so what it cannot find in the packet it does not know. It answers in a fixed JSON schema:

```json
{ "speech": "...", "gesture": "point_left", "topics": [412, 87], "note": "...", "action": "offer_quest:1834" }
```

The server validates it. `gesture` must come from the NPC's whitelist of expressions and pointing, which the animation plays; `topics` must be known topic ids, which become `Talked` events; `action` must be one the turn allows — none, offering a quest from the hooks, or asking to see an item; `speech` passes an output filter for real-world content, impersonation of real people, and the limits of [Content and Tone](Content-and-tone.md) before it is shown or spoken; and the player's words pass an input filter first. Nothing in the output can move, give, price, or change anything; an allowed action only asks an authored system to run its own written step. Talk that leaves the world is answered from the role card in character, and anything the filter stops is replaced by a written in-character line.

### 7.4 Conversation Notes

When a free conversation ends, the model's `note`, a summary of at most 200 characters, replaces the relationship's previous note. It is the only free text in an NPC's memory, it exists only for players who used free conversation with that NPC, it is shown to that player alone through the memory view of section 9.2, and it decays with the relationship. No transcript is kept.

### 7.5 Latency and Cost

While a reply is generated, the NPC's StateTree plays a listening or thinking gesture and, beyond a short wait, a written filler line, and speech is synthesised as it streams. The server tier is budgeted per player: a cap on turns per hour, short contexts, and summaries in place of history. Cost estimates for small models with streamed speech come to cents per talking player-hour, from vendor-quoted prices such as Inworld's speech pricing ([Inworld](https://inworld.ai/blog/consumer-ai-cost-pricing)) and unverified estimates; the turn cap is the control, and the real figure is measured in the prototype.

### 7.6 Quest Hooks

The packet lists the quests this NPC can offer this player right now, as the [Quest System](Quests.md) reports them: each with its id, a short written pitch in the NPC's voice, and the conditions for offering it. The model may raise a hook when the talk turns that way, in its own words, and returns `offer_quest:<id>` when the player shows interest. The server checks that the id was in the hooks and is still offerable, then hands over to the quest system, which plays the quest's written offer with its real terms and takes the player's acceptance through its own interface. The model never states a reward, a deadline, or a condition the written offer does not, because the pitch it is given contains none. Without the AI layer, the same hooks appear as written lines.

### 7.7 Directives

The NPC's StateTree can push a conversation toward a subject by setting a directive in the packet: a topic, a written line of intent ("warn them the north road is closed"), and an urgency from 1 to 3. At urgency 1 the model raises the topic if the talk allows; at 2 it raises it within the next couple of turns; at 3 it raises it at once and comes back to it if the player changes the subject. Story threads that come due, quest hooks the settlement needs filled urgently, and warnings set directives. Every directive also has a written fallback line, so the warning is given even when the model is off or fails.

### 7.8 Spoken Reactions

World events — a great flyer passing low, a fire, a fight in the street, the first rain of a storm, a raid's alarm — are published to the residents who perceive them. The behaviour system chooses up to 3 speakers per event within earshot, with a cooldown per NPC and a cap on simultaneous reactions per area, and plays their reaction movement. Each speaker then gets a line: for players without the AI layer, a written reaction line chosen by event and role; for players with it, a line the model writes from a reaction packet of profile, event, and memory, one sentence long and filtered like any output. On the server tier, the line is generated once per speaker and sent to every client with the layer on; on the local tier, each client writes its own lines, which no rule depends on. Two players standing together may therefore hear different words from the same stallholder, never different behaviour. The written reaction pools are the foundation and are authored in full, because a town that reacts at all, through movement and stock lines, is most of the effect.

### 7.9 Shown Items

A player can show an item to an NPC they are talking to, by holding it out with the interact action. The server checks that the item is really in the player's hand, records a `Shown` event in the NPC's short-term memory, and adds the item to the next packet with what the NPC knows about it: whether it matches a hook or an active quest objective, and whether it is the NPC's own. The model reacts in character — surprise that the woodcutter's axe has already been found, suspicion at a ring that looks like the widow's — and may ask to see something with `ask_to_see:<item class>`. If the item meets an objective, the quest system offers its own written hand-in step; showing an item never completes anything by itself. Written dialogue has a line for the same moment, so the reaction does not depend on the AI layer.

### 7.10 Perceived Cues and Callouts

What an NPC notices about a passing character comes from a catalogue of cues, each derived on the server from state that is already replicated and visible: nothing hidden in a pack or a container is ever a cue.

| Cue | Derived from | Typical interest |
|---|---|---|
| Damaged weapon or armour | Condition band of a worn or held item ([Art Direction (Technical)](<Art-direction (Technical).md#4-composing-characters-gear-and-creatures>)) | Smith, armourer, leatherworker |
| Torn or soaked clothing | Clothing condition; wetness from [Survival](Survival.md#temperature-and-exposure) | Tailor, innkeeper |
| Wounded or limping | Visible wounds and the injury state of [Health and Wounds](Health-and-wounds.md) | Healer, priest, anyone kind |
| Goods on show | Items held, worn, or carried openly on a mount or pack animal | Tanner, merchant, fence |
| Mount condition | A mount's visible injury or fatigue tells | Stablehand, farrier |
| Noise and manner | A drawn weapon, running, shouting, a known face | Guard, anyone |

A cue reaches an NPC through [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine): sight at the NPC's range and line of sight, so a smith deep inside a closed smithy sees nothing while one at an open forge facing the street sees passers-by, and hearing for noise. The NPC's profile lists which cues interest it and the service it offers for each. When a matching cue is perceived on a character within callout range, the NPC's StateTree runs a callout task, subject to a cooldown per NPC and per character — a reference of 10 minutes — and a cap on callouts per street at once, and only while the NPC is at its post and not busy. The task turns the NPC toward the character and speaks a callout: for players without the AI layer, a written line chosen by cue and trade and filled with the item's name; for players with it, a line the model writes from a callout packet holding the cue, the item, the NPC's profile, its memory of the player, and the service on offer. A callout opens nothing by itself; the service, such as a repair, is the NPC's ordinary service interface of [Non-Player Characters](NPCs.md#interaction-and-services) when the player walks over.

## 8. Voice

The microphone is opt-in and push-to-talk. Speech is transcribed on the player's machine where the local tier's hardware allows, otherwise by an EU-hosted service under contract, and the audio is discarded as soon as the text exists. Voice is never used to identify a player and never used to train anything. NPC voices are synthesised from voices licensed for synthesis by a vendor that marks its output as generated, a set of voices per race, age, and build, with each NPC keeping one voice for life. Every spoken line is also shown as text in the conversation window.

## 9. Legal Rules

These rules are design requirements, drawn from the sources cited. They are not legal advice, and counsel confirms them before free conversation, voice, or memory ships.

### 9.1 AI Transparency

Article 50(1) of the EU AI Act requires that people be told they are interacting with an AI system, clearly and at the latest at the first interaction, unless it is obvious ([AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)). It has applied since 2 August 2026, and the Commission's guidelines are summarised as rejecting a notice buried in terms of service ([Faegre Drinker](https://www.faegredrinker.com/zh/insights/publications/2026/7/eu-ai-act-commission-confirms-transparency-code-of-practice-as-adequate-and-publishes-final-version-of-its-guidelines-on-transparency-obligations)). The game shows a notice when a player switches the AI layer on, labels the conversation window every time it opens, and states it in the settings. Model-written reactions (section 7.8) reach only players who have switched the layer on and seen that notice; everyone else hears written lines. Article 50(2) marking of synthetic audio and text falls on the model and speech vendors as providers, and the game chooses vendors that comply; if the game hosts its own model, as the server tier does, it takes on that duty itself. The artistic exemption of Article 50(4) reduces disclosure for fictional works but does not remove the interaction notice.

### 9.2 Personal Data

Conversation text, voice audio, and an NPC's memories of a player are personal data. The game keeps no audio, keeps no transcripts, keeps memory as structured events plus the short notes of section 7.4, gives each player a memory view in the settings listing what NPCs remember about them with a button to clear it, replaces the player's name in the songs, marks, and chronicles of section 10.6 when it is cleared, deletes it all with the account, and processes conversation in the EU or under a lawful transfer mechanism. Voice is never used to identify anyone, which would make it biometric data under the [EDPB's voice assistant guidelines](https://www.edpb.europa.eu/system/files/2021-07/edpb_guidelines_202102_on_vva_v2.0_adopted_en.pdf). A data protection impact assessment is part of the launch checklist.

### 9.3 Platforms and Ratings

Steam requires games with live-generated AI content to disclose it and describe their guardrails, and has added an in-game route for reporting illegal AI output ([PC Gamer](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/)); the conversation window carries a report action. Rating bodies have no published policy on generated dialogue that research found, so ESRB and PEGI are asked directly.

### 9.4 Voices and Performers

The 2025 SAG-AFTRA Interactive Media Agreement requires consent, disclosure, and pay for digital replicas of identifiable performers ([Frankfurt Kurnit](https://ipandmedialaw.fkks.com/post/102ksuq/new-sag-aftra-2025-interactive-media-agreement-approved-by-members)). The game uses voices licensed for synthesis that copy no real performer, and any performer whose voice is used as a basis is engaged under consent and contract.

### 9.5 The Nemesis Patent

Warner Bros. holds [US 10,926,179 B2](https://patents.google.com/patent/US10926179B2/en), "Nemesis characters, nemesis forts, social vendettas and followers in computer games", granted in 2021 with an adjusted expiry Google lists as 2036, and later filings in the same family. Its first claim, as summarised, covers detecting a game event between a player avatar and an NPC, changing the parameters on which an NPC opposing avatars is controlled, and outputting an indication of the change; commentary reads it as broad ([Legal 500](https://www.legal500.com/intelligence/united-states/intellectual-property/will-101-be-a-nemesis-to-warner-brothers%27-patent)). The hostile-memory boundary of [section 6](#6-hostile-memory) keeps opposing NPCs' parameters and presentation untouched by player encounters. Whether friendly memory, gossip, or rumour falls inside the claims, and the claims of the continuation filings, are questions for a patent attorney's freedom-to-operate opinion before launch.

## 10. Profiles, Mood, and Life Events

### 10.1 Profiles and Traits

A resident's profile is data on the resident record: a trade, a home lot, family and neighbour links, a knowledge list of topic ids, a handful of opinion entries about people and places, and 2 or 3 traits from a fixed list.

| Trait | What it weights |
|---|---|
| Brave / timid | Choice of reaction to danger events; flee or confront in raids |
| Warm / wary | Familiarity gained per meeting; how readily small talk opens |
| Gossipy / discreet | Chance and number of events passed on at gossip meetings (section 5) |
| Greedy / generous | Salience of trades and gifts; opening offers in haggling |
| Devout | Reactions to shrines, funerals, and omens; topics in small talk |
| Proud | Salience of slights and of public help; how long a grudge lasts |

Named story NPCs have hand-written profiles. All other profiles are generated when a resident is created, by the settlement generator of [Settlement Generation (Technical)](<Settlement-generation (Technical).md>), from authored archetype pieces per trade, culture, and settlement type: the trade comes from the lot, the family and neighbour links from the residents already there, and the knowledge list from trade, home region, and age. Generation combines authored fragments and never invents text, so a profile is content a writer has seen. Writers review samples from each settlement type rather than each resident.

### 10.2 Town Mood

Each settlement carries a mood vector — fear, grief, plenty, festivity, unease — on its record. Events add to it: a raid or a great creature's attack adds fear, deaths add grief, a good market week adds plenty, a feast day adds festivity, and empty roads add unease. Each component decays toward the settlement's baseline with a half-life of a reference 3 world days. The mood is replicated as a few quantised values and read by the StateTree's ambient behaviour (doors shut, pace, where residents gather), by the written line pools, which carry mood variants, by the AI packet, and by the music system. Residents' traits scale how strongly each one shows the mood.

### 10.3 Life Events

A weekly batch job over each settlement's records advances residents' lives. It reads relationships between residents, traits, and the town's mood and fortunes, and rolls a small number of life events from an authored table with conditions and weights: a courtship that has run long becomes a wedding, a quarrel between proud neighbours becomes a feud, a smith with work and a youngster nearby takes an apprentice, a resident killed becomes a funeral. Each event changes records — a relationship, a role, a lot's occupant — and schedules an episode of [Settlement Generation (Technical)](<Settlement-generation (Technical).md#54-crowd-life-episodes-bumps-and-mounts>) at a place and time, so a wedding is held in the square on its day whether or not players are present, and those who are remember it. Vacant posts are filled by the repopulation of the same guide. Life events respect [Content and Tone](Content-and-tone.md): courtship and marriage are shown, intimacy is not, and children take part only in safe roles.

### 10.4 Criers

In settlements of town size and above, a crier resident runs a reading task at set hours from a news digest: the most salient events in the settlement's gossip pool, weighted by recency and reliability, and the most urgent quest hooks. Each item is read from a written template per event type with its certainty, so a second-hand item is read as hearsay; with the AI layer on, the crier's wording is model-written from the same digest. Hearing the crier writes nothing to a player's memory and moves nothing; it only tells.

### 10.5 Needs from Events

Large events reach people who were not there through needs, as [A World That Answers](Living-world.md#how-an-event-travels) describes. A world event is one record on the server: a kind, a place, a day, a magnitude, and the settlements, residents, and goods it touched. A job reads each new event against an authored table of needs and creates those whose holder is really connected to it.

```cpp
struct FNeedState
{
    uint32 NeedId = 0;
    uint32 EventId = 0;               // the event it came from; lets a player follow the thread back
    FName NeedKind;                   // Need.Shelter, Need.MissingRelative, Need.LostSupply, Need.Revenge ...
    uint32 HolderResidentId = 0;      // the person who has it
    uint32 SubjectId = 0;             // whom or what it is about: a resident, a good, a creature
    int32 OpensDay = 0;               // when word or want reaches the holder
    int32 SettlesDay = 0;             // when time ends it, well or badly
    bool bClosed = false;             // met by anyone, or settled
};
```

The connection decides the holder. Survivors of the event become travellers with a need of their own; a resident with a relative in the place gets one about that relative; a workshop supplied from there gets one about the good; the settlement's or realm's officials get one about the threat. `OpensDay` follows from the distance along the roads at the pace of a carter, so needs open in a widening circle, and the table names which kinds belong near, a day out, and far. A settlement holds a reference of 6 open needs from events at once, the most pressing first, so a disaster never fills a street with petitioners.

An open need is offered through the quest hooks of [section 7.6](#76-quest-hooks), in one of several written variants chosen by the holder's trade, traits, and mood. It is one need for the whole world: when one player meets it, it closes for all, and the holder remembers who did. A need that reaches `SettlesDay` runs its written ending on the holder's record. A killing between players creates no world event.

### 10.6 Songs, Marks, and Chronicles

A deed whose event reaches a reference salience of 220 out of 255 in a settlement's gossip pool becomes a song there and in the settlements that shared its outcome. Ballads are written and recorded per kind of deed, in several variants and in every language the game is sung in, because a recorded verse cannot hold a player's name. The names come before the first verse: the singer announces whom the song is about in the synthesised voice of [section 8](#8-voice), or in a written line where that voice is off, and names only those a resident recognised. A settlement's singers keep a reference of 5 such songs, and a stronger deed replaces the weakest.

Marks on the land are placed objects with an event id: graves, a carved post, a trophy over a gate, each put up by an episode at an authored place in the settlement's layout. The chronicle is a book object in the hall of a town or city, and its pages are filled from written templates with the events the settlement's own people witnessed or heard, together with the reliability they had on the day of writing. Entries are never corrected afterwards.

A player who has switched off their name in songs and records, in [Player Settings](Player-settings.md#your-name-in-the-world), is written and sung as a stranger, and switching it off later changes the entries that already exist.

## 11. Companions

Hired guards and travel companions keep a companion record for their employer in place of an ordinary relationship: 16 event slots instead of 4, and a trip log of a reference 8 entries, each a place, a day, and the most salient event there. Companion events are promoted to long-term memory at a lower threshold, because shared danger is the weight that matters on the road. The companion's StateTree runs a recollection task at rest stops and on returning to a logged place, choosing an entry by salience and how long ago it was last mentioned and speaking a written line from it, or a model-written one with the AI layer on. Shared hardship raises the companion's loyalty, read by the hired-guard rules of [Non-Player Characters](NPCs.md#hired-guards) beside pay and reputation, and grievances — a comrade abandoned, wages late — lower it and are spoken aloud.

## 12. Design Validation Cases

Prototyping should demonstrate each of the following before the system is considered sound:

| Scenario | Expected outcome |
|---|---|
| A player plays catch with a child on three different days, then stays away for two weeks and returns | The child greets the player by name from the second day, runs over to ask for a game on each return, and after the absence still remembers them, less eagerly |
| A player brings a merchant the same gift ten times in one day | Affinity rises for the first few and then not at all; the merchant's prices are unchanged |
| A theft is witnessed by a baker at dawn; the player visits a neighbouring hamlet that evening | The baker's neighbours and the tavern regulars know of it by evening at reduced certainty; a resident of the next hamlet who shares a carter has heard a rumour; faction standing moved only from the baker's witness |
| A player burns a bandit camp, and the survivors flee to a roadside inn | Travellers at the inn speak of the burned camp; no surviving bandit is stronger, renamed, re-equipped, or reranked |
| A great city of 5 000 residents with a million player accounts | Memory storage stays within the per-NPC cap and does not grow with the account count |
| A player in free conversation asks a guard to look away from a theft, then asks about a modern country | The guard answers in character and still arrests; the second question is met with in-character confusion; neither reply changes any state |
| The same exchange on the local tier on an 8 GB card and on the server tier | The local tier is refused when the renderer needs the memory; the server tier answers within the latency budget, covered by a thinking gesture; turns stop at the hourly cap |
| A bartender with a woodcutter hook is told by a player that the hills are cold, then asked to repeat the reward twice | The bartender brings up the missing woodcutter in their own words and, on interest, the quest system plays its written offer; the reward is only ever the written one |
| A player accepts the woodcutter quest while already carrying the woodcutter's axe, and shows it | The NPC reacts with surprise to the verified axe and the quest system offers its written hand-in; with the AI layer off, a written line covers the same moment |
| A guard's StateTree sets an urgency-3 directive to warn of a closed road while a player talks about the weather | The guard turns the talk to the road at once and returns to it; with the model failing, the written fallback warning is spoken |
| A Royal Dragon passes low over a market with two players present, one with the AI layer on | The same three stallholders duck and shout for both; one player hears model-written lines, the other written ones |
| A player walks past an open smithy with a notched sword on the belt, then again with the sword in the pack, then again past a closed smithy | The smith calls out an offer to repair it the first time, says nothing about a sword she cannot see, sees nothing through the closed walls, and does not repeat the offer within the cooldown |
| A raid kills a baker in a town; a week passes | The town's fear and grief rise and fade over days; a funeral is held; the stall stands empty until repopulation fills it; the crier reads the raid as news and the funeral as hearsay to those who missed it |
| A dragon burns a village while a player is three days' travel away; the player later talks to a smith whose brother lived there | The smith's need opens only after word could have reached him; the player can follow it back to the village and the lair; when another player finds the brother first, the smith no longer asks |
| A party holds a bridge against a war-host, one of them with a covered face and one with their name switched off | A song appears in the towns that depended on the bridge; the singer names the others and calls these two strangers |
| Two bakers in one town, one timid and one brave, when a dragon passes | The timid one shutters and hides, the brave one comes out to look |
| A guard who was at a hard fight with their employer, and one hired the same day | The veteran recalls the fight at the next rest stop and holds a post longer when wages run late |
| A player speaks to a bartender by push-to-talk, then opens the memory view and clears it | No audio is stored; the bartender's note and events about the player are listed and then gone; the bartender greets them as a stranger |

## 13. Further Reading

- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442), memory streams, retrieval, and reflection
- [Project Sid](https://arxiv.org/abs/2411.00114), many-agent memory and coherence
- [RimWorld opinion and social memory](https://rimworldwiki.com/wiki/Opinion), bounded expiring memories in a shipped game
- [How Krafton built PUBG Ally with NVIDIA ACE](https://developer.nvidia.com/blog/how-krafton-built-pubg-ally-a-co-playable-character-powered-by-nvidia-ace/), behaviour tree plus small on-device model
- [Where Winds Meet's chatbot NPCs, PCGamesN](https://www.pcgamesn.com/where-winds-meet/reception-ai-chatbots), reception and abuse of live-model NPCs
- [StateTree](https://dev.epicgames.com/documentation/unreal-engine/state-tree-in-unreal-engine) and [Smart Objects](https://dev.epicgames.com/documentation/unreal-engine/smart-objects-in-unreal-engine)
- [EU AI Act Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)
- [EDPB Opinion 28/2024 on AI models](https://edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf)

## Continue Reading

Continue with the [NPC Minds specification](NPC-minds.md) this guide implements, [Settlement Generation (Technical)](<Settlement-generation (Technical).md>) for the resident records that carry memory and the crowd episodes that use it, the [Reputation System](Reputation-system.md) for the witness test memory shares, and [Taming and Control (Technical)](<Taming-and-control (Technical).md>) for the creature perception and threat memory it leaves untouched.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
