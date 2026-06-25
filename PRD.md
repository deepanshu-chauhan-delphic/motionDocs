# Motion
## Product Requirements Document
**Working title:** Status AI  
**Version 2.0**  
**Draft**  
**iOS & Android (React Native)**  
**Prepared by DreamLaunch**

---

## Document Control

| Field | Details |
|-------|---------|
| Product | Motion (working title: Status AI) |
| Document Type | Product Requirements Document (PRD) |
| Version | 2.0 |
| Status | Draft |
| Platform | iOS & Android (React Native) |
| Prepared by | DreamLaunch |
| Source date | May 2026 |

---

### Google Docs usage note

This document uses Google Docs-compatible heading levels. After uploading to Google Docs, open the left Outline panel or use Insert > Table of contents to generate a live TOC.

## Contents

1. Product Overview
2. Core Design Principles
3. Game Engine
4. User Flows
5. Feature Specifications
6. Worlds
7. Progression & Economy
8. Multiplayer Layer
9. Monetisation Summary
10. Technical Specifications
11. Infrastructure Requirements from Client
12. Development Phases
13. Out of Scope (v1)
14. Open Questions

In Google Docs, you can replace this with Insert > Table of contents after upload. The document headings are already formatted for the Outline panel.

---

## 1. Product Overview

### 1.1 What Is Motion

Motion is a cross-platform social simulation game where players inhabit a character inside a fictional social media world. The player navigates real drama, makes public decisions, and watches the world react in real time. It is not a social network and not a traditional game — it sits in a new category: interactive social drama.

The core appeal is the same reason people binge reality TV, follow celebrity feuds, and consume gossip content — except the player is no longer a spectator. They are the main character.

### 1.2 Problem It Solves

Social media is one of the most emotionally charged experiences in modern life, but most people experience it passively. They watch others navigate scandals and form opinions about what someone "should have said." Motion makes that experience interactive, frictionless, and available in their pocket.

### 1.3 Reference Product

Motion is being built with feature parity to Status AI unless specified otherwise. The Status AI prototype serves as the primary UX and flow reference throughout development. All major screens, interactions, and progression mechanics are benchmarked against it.

### 1.4 Target Audience

- People who consume reality TV, celebrity gossip, and social media drama
- TikTok-native users who engage with drama, fandom, and pop culture content
- Fans of character simulation games (BitLife, The Sims, Character.AI)
- Anime, fantasy, sports, and pop culture communities
- Ages 16–30, mobile-first

---

## 2. Core Design Principles

- **Drop into the drama.** There is no slow onboarding. The world is already mid-story when the player arrives. This creates immediate urgency and eliminates friction.
- **Every action has a reaction.** The world responds to everything the player does — posts, replies, DMs, event decisions. Nothing lands in a vacuum.
- **Non-deterministic freshness.** NPC reactions and daily events are dynamically generated so no two sessions feel identical and players can maintain their in-game life over long periods.
- **Relationship management is the heart.** Every action shifts the social graph in subtle ways. The engine's primary job is making these shifts feel real and consequential.
- **Light but meaningful progression.** XP, levels, and skills give actions a sense of consequence without requiring deep RPG mechanics.
- **Familiar interface.** The entire experience lives inside a Twitter-style social feed, which requires zero learning curve.
- **Drama intensity is player-driven.** The game supports multiple play styles — from chaotic players who escalate every situation to pacifists who try to maintain peaceful worlds. Drama intensity adapts accordingly.

---

## 3. Game Engine

### 3.1 Overview

The game engine is the core system that drives all narrative, NPC behavior, and player consequence. It is the most technically critical component of the build and will be fully designed and documented before UI development begins.

The engine operates on two layers:

- **Semi-deterministic layer:** Scripted story beats and forced Decision Events that ensure narrative quality and coherent dramatic arcs. These are authored per world and follow a defined sequence.
- **Semi-non-deterministic layer:** Dynamically generated NPC posts, DM responses, engagement numbers, and daily event variations that keep the experience fresh and prevent pattern recognition.

### 3.2 Engine Components

**Event Scheduler**  
Controls when forced Decision Events fire. Events are anchored to day progression and story momentum. Each world has a pre-authored sequence of story beats; the scheduler determines when each fires based on player level, current day, and relationship state.

**NPC Reaction Engine**  
Generates contextual NPC responses to player actions. When a player posts, replies, or makes an event decision, the engine selects and generates appropriate NPC reactions — posts in the feed, DM messages, or notifications. Reactions are persona-consistent per character and vary based on the relationship score between the NPC and the player. Powered by LLM API with per-character persona prompts and world context as system instructions.

**Relationship Manager**  
Maintains and updates relationship scores across the entire social graph. Every player action — post, reply, DM, event choice — shifts scores in real time. Scores range 0–100 across four dimensions: Friendship, Romance, Rivalry, Danger. Changes are surfaced as deltas on profile views.

**Feed Compositor**  
Assembles the social feed on each session load and after each player action. Mixes pre-seeded content (authored NPC posts tied to the story arc) with dynamically generated reactions. Orders content to feel like a real, chaotic social media moment in progress.

**Sentiment Calculator**  
Tracks aggregate public opinion toward the player's character across three dimensions: Love, Chaotic, Hate. Updated after every player action and event decision. Visualized as a segmented bar on the Fallout Dashboard.

**XP & Skill Engine**  
Processes all player actions into XP gains. Awards skill points on level-up. Tracks skill progress per skill (0–100). Evaluates milestone completion criteria. All XP values, skill weights, and milestone thresholds are configurable per world.

**Energy Economy**  
Each player has a daily energy pool that limits free actions. Refreshes fully each in-game day. Can be replenished mid-day via coin spend. Energy limits are configurable per world and player level.

### 3.3 Parallel Worlds

Players can maintain up to 3–5 active worlds simultaneously, each at a different point in its arc. Each world is fully isolated — actions in one do not affect another.

### 3.4 World Architecture

The codebase is built so that worlds are fully componentized. Each world is a self-contained configuration — characters, NPC personas, story beats, skill definitions, milestone sequences, and media accounts — that plugs into the shared engine. This means new worlds can be added post-launch with minimal net new development work, including by the client working independently with AI coding tools.

### 3.5 Content Safety

All AI-generated NPC content passes through a moderation layer before surfacing in-app. A maintained blacklist blocks: hate speech, racism, explicit sexual content, content promoting violence or self-harm. Content is filtered against App Store and Google Play content policies. Real celebrity names are modified to avoid likeness and infringement liability while preserving recognisability for the target audience.

---

## 4. User Flows

### 4.1 Onboarding

**Step 1 — App Entry**  
Three-screen onboarding introducing the concept. Minimal copy, high visual impact. Ends with a call to action to get started.

**Step 2 — Age & Filters**  
Player inputs age and selects content preferences. Used to filter world recommendations and calibrate drama intensity.

**Step 3 — World Selection**  
Player lands on the world selection screen. Displays: featured worlds, top worlds. Each world card shows a title, live status tag, community size, and mood/genre indicator. Player taps a world to preview it. There is no custom world builder — all worlds are preset.

**World Preview**  
A Twitter-style pre-join feed showing the world's existing community and current drama. Posts from key NPCs are visible. The player can see how big the situation is before committing. A Play button and character selection options are surfaced at the bottom.

**Character Selection**  
Player chooses to play as a pre-built character (with an established follower count and reputation) or as themselves (custom name, handle, and photo). If playing as self, a form captures name, handle, and optional avatar.

**Relationship Setup**  
Before entering the world, the player defines their dynamic with key NPCs. For each NPC, the player selects a relationship type: Rival, Lover, Enemy, Friend. This seeds the initial relationship graph and affects the opening state of the story.

**Loading Screen**  
A brief loading sequence previews the world's skill set — the three core skills the player will develop in this world. This frames what the experience will reward before the player sees the feed.

### 4.2 Main Session Loop

1. Player opens the app and lands on the social feed, already mid-drama.
2. Player reads the feed, checks notifications, reads DMs, visits profiles to orient themselves.
3. A forced Decision Event fires, requiring the player to make a high-stakes choice.
4. Player acts freely — posts, replies, browses — consuming energy with each action.
5. Player views the fallout — how the world reacted, what metrics moved, what the sentiment looks like.
6. Player advances to the next day, restoring energy and escalating the story.

---

## 5. Feature Specifications

### 5.1 Social Feed (Home)

The primary surface of the app. A scrollable timeline styled like Twitter/X, always mid-drama on session start.

**Feed Content**

- NPC posts with realistic engagement numbers (likes, reposts, views, reply counts in the millions where appropriate)
- Breaking news posts from world media accounts
- Pinned and live-tagged posts for major story moments
- Thread replies visible inline or via tap-through
- Day indicator in the persistent header
- Energy display in the persistent header

**Post Actions**

- Tap into any post to view the full thread
- Reply inline from the thread view or via full-screen compose overlay
- Like and repost (cosmetic; affects NPC sentiment calculations)

**Compose**

- Always-available compose button
- Free-text input field
- Scenario-voiced suggestion chips (pre-written post ideas in the character's voice)
- "Give me ideas" button surfaces additional suggestions
- Post goes live at top of feed upon submission

**Post Summary Toast**

After posting, a floating card slides down from the top for a few seconds showing: XP gained, follower delta, a key stat change, and flavor text contextualising the impact. Auto-dismisses without interrupting flow.

### 5.2 Decision Events

The signature mechanic. A full-screen overlay that interrupts the player at story-critical moments.

**Structure**

- Cinematic backdrop image from the world
- Dark overlay
- Center card naming the situation and what is at stake
- 3–5 pre-written choice options (e.g., Confirm / Deny / Deflect / Double Down / Go Quiet)
- Free-text field for a fully custom response
- "Give me ideas" chip that surfaces suggestion options

**Outcome**

Each choice path produces a different outcome: a different post from the world's media account, different NPC reactions in the thread, different DM arrivals, different sentiment shift. The result screen shows: XP counter animating upward, follower delta, the most prominent NPC reaction, and flavor text narrating the aftermath.

**Trigger Logic**

Events fire based on: story beat progression (scripted per world), day advancement, or relationship score thresholds being crossed.

### 5.3 DM Inbox

Private conversation threads between the player and NPCs.

- Each key NPC has a dedicated thread
- Messages are authored to feel specific and human — each NPC has a distinct voice (manager = strategic, love interest = nervous, rival = passive-aggressive, ally = supportive but anxious)
- New messages arrive automatically after major player actions or events
- Full conversation history per thread
- Player can reply within the thread; replies affect the relationship score for that NPC

### 5.4 Notifications Feed

A filterable activity feed showing how the world is reacting to the player.

**Filters:** All / Verified / Mentions

**Badge types:**

- Standard activity (likes, follows, reposts)
- Mentions
- SCANDAL DETECTED (amber) — a significant story beat has occurred
- CRISIS (red) — a high-severity event requires attention

### 5.5 Character Profiles

**NPC Profiles**

- Bio, follower count, verified status
- For characters with a defined relationship: relationship badge (Secret Lover / Enemy / Manager / Forbidden Romance / Scandal Source / Rival) and metric bars for Friendship, Romance, Rivalry, Danger (each 0–100 with live deltas)
- Recent posts from that character

**Player Profile**

- Handle, avatar, follower count
- Custom presence metrics: Clout, Aura, Mystique, Chaos — each as a progress bar with percentage delta
- All active relationships listed with current scores
- Post history

### 5.6 Targets / Progression Screen

**Milestones**

- A horizontal milestone track showing arc progress
- Current active milestone with its name and completion criteria
- Each milestone requires specific skill thresholds (e.g., "Get Verified" requires Clutch Posting 4/5 and Trash Talk 4/5)
- Completing a milestone advances the story and unlocks new content

**Skills**

- 3 core skills per world, each scored 0–100
- Displayed as progress bars with tier descriptors at each level
- Skill points earned on level-up; spent here to upgrade
- Skill points balance shown prominently

**Side Quests**

- Optional objectives with bonus XP rewards
- Displayed below the main milestone section
- Generated to feel contextually relevant to current story state

### 5.7 Fallout Dashboard

An analytics-style view summarising the arc's impact on the player's character. Accessible at any time.

- Public sentiment: segmented bar showing Love / Chaotic / Hate percentage breakdown
- Total mentions: volume of the conversation about the player
- Follower delta: net followers gained or lost during this arc
- Trending rank: position in the cultural conversation
- Most viral reaction: the single highest-impact post about the player, shown in full with engagement stats and the poster's relationship badge

### 5.8 Calendar

A screen for viewing upcoming in-game events and scheduled story beats. Gives the player a sense of what is coming without revealing exact outcomes.

### 5.9 Day Progression

- Each in-game day has a specific energy budget, a pending event, and a fresh news cycle
- Advancing to the next day: restores energy to full, awards day-completion XP, fires a push notification, and queues the next Decision Event
- Days are the primary session cadence — the game is designed for daily return visits

---

## 6. Worlds

### 6.1 World Structure

Each world is a self-contained configuration sharing the same engine but with its own: NPC roster and character personas, tone and vocabulary, skill set and tier descriptors, story arc and milestone sequence, media accounts (tabloids, school papers, official bodies, fan accounts), and visual aesthetic.

There is no custom world builder. All worlds are preset. The architecture is componentized to allow new worlds to be added post-launch with minimal development effort.

### 6.2 The 5 Launch Worlds

The specific worlds will be finalized during Phase 1 in alignment with Alex's TikTok audience research and content direction. The initial confirmed world and directions are:

**World 1 — NBA Draft Pick**  
You just got drafted. Welcome to the league. Rivals (established players), sports media, fan accounts, and team management all have opinions about you before you've played a single game. Stakes are professional. Tone is competitive and locker-room intense. Skills: Clutch Posting, Subtweet Defense, Trash Talk.

**Worlds 2–5 — TBD**  
To be defined during Phase 1 based on: TikTok content performance data shared by Alex, fandom and drama categories most relevant to the target audience, and the tone range needed to maximize appeal (celebrity, fantasy, anime, sports, music, etc.). Each world will have a distinct genre, cast, and emotional register.

---

## 7. Progression & Economy

### 7.1 XP & Levels

- XP earned from: posting, replying, event decisions, completing side quests, advancing days
- XP accumulates into levels; each level-up awards skill points and may unlock new story content
- Level displayed in the persistent header and on the player profile
- No level cap

### 7.2 Skills

- 3 core skills per world, each scored 0–100
- Upgraded by spending skill points earned on level-up
- Higher skill levels unlock better NPC reactions, more follower gains, and milestone eligibility
- Skill definitions are world-specific

### 7.3 Energy

- Daily energy pool limits free actions (posts, replies)
- Refreshes fully each in-game day
- Can be replenished mid-day via coin spend
- Limits configurable per world and player level

### 7.4 Coins & IAP

- Coins are the primary in-game currency
- Earned passively through gameplay in small amounts
- Purchased via IAP bundles (RevenueCat handles all cross-platform billing)
- Spent on: energy refills, skill point boosts, world unlocks

**Suggested IAP tiers:**

- Small coin pack — $0.99
- Medium coin pack — $2.99
- Large coin pack — $9.99
- Mega coin pack — $19.99
- Daily subscription (unlimited energy) — $4.99/month

---

## 8. Multiplayer Layer

A light multiplayer awareness layer is present. Player profiles display an indicator showing other real players active in the same world. The specific interaction model (competitive, cooperative, or purely cosmetic) is to be defined during development. The architecture should support this evolving post-launch.

Up to 3–5 parallel worlds can be maintained simultaneously per user, each isolated from the others.

---

## 9. Monetisation Summary

| Stream | Mechanism |
|--------|-----------|
| Energy refills | Buy energy packs mid-day to continue acting |
| Coin bundles | IAP at multiple price points |
| Skill boosts | Spend coins to accelerate skill XP |
| World unlocks | Premium worlds available for coins |
| Subscription | Unlimited daily energy for power users ($4.99/mo) |

---

## 10. Technical Specifications

- **Framework:** React Native (Expo managed workflow) — single codebase for iOS and Android
- **Backend:** Node.js + Express, REST API
- **Database:** PostgreSQL — user data, game state, relationship graphs, world content. Supabase if pre-existing account available from client.
- **AI Layer:** OpenAI API for dynamic NPC content generation. Per-character persona prompts and world context injected as system instructions. All generated content passes through content moderation before surfacing.
- **Auth:** Email and Google OAuth
- **Push Notifications:** Expo Notifications — day advancement alerts, crisis notifications, DM pings
- **Payments:** RevenueCat — cross-platform IAP management for App Store and Google Play
- **Deployment:** Railway or Render for backend. Expo EAS for app builds. Existing client deployment stack will be used if already set up.

---

## 11. Infrastructure Requirements from Client

The following are needed from Alex before or at kickoff:

**Store Accounts (required before Phase 4)**

- Apple Developer Account (developer.apple.com — $99/yr)
- Google Play Console Account (play.google.com/console — $25 one-time)
- Admin/developer access granted to DreamLaunch on both

**Existing Infrastructure (share access if already set up)**

- Supabase or existing database
- Render / Railway / Vercel or any existing deployment setup
- RevenueCat account
- OpenAI API key
- Any existing domain or backend repository

**Content**

- TikTok and reel samples representing high-performing drama content — used to align world tone and NPC voice to the target audience
- Preferences on world themes and fandom priorities for the 5 launch worlds
- Any existing character names, handles, or story arcs from Status AI to carry over

---

## 12. Development Phases

**Phase 1 — Game Engine & Architecture**  
Game engine design and documentation. Event scheduler, relationship graph, NPC reaction system, content safety guardrails and blacklist, database schema, API architecture. World content direction finalized. 5 world configurations drafted.

**Phase 2 — Core App Shell**  
Authentication, onboarding flow (3 steps), world selection screen, social feed, post compose, post summary toast, day header and energy display.

**Phase 3 — Gameplay Mechanics**  
Decision Event overlays, DM inbox, notifications feed, character profiles, relationship badges and metric bars, player profile and presence metrics.

**Phase 4 — Progression, Monetisation & QA**  
XP and levelling system, skill upgrade flow, milestones, side quests, energy economy, RevenueCat IAP integration, Fallout Dashboard. TestFlight and internal Play Store track QA.

**Phase 5 — Cross-Device QA & Submission**  
Dedicated to cross-device consistency testing across iOS and Android form factors. Bug fixes, content population across all 5 worlds, store listings, screenshots, metadata, final submission to both stores.

---

## 13. Out of Scope (v1)

- Custom world builder or world creation tool for the client or end users
- Web application
- Paid advertising or user acquisition
- Advanced CRM integration
- Real-time synchronous multiplayer
- Voice or video content

---

## 14. Open Questions

- Specific themes and fandoms for Worlds 2–5 — pending TikTok content review with Alex
- Skill carry-over between worlds — do skills reset or persist when a player enters a new world?
- Multiplayer interaction model — competitive, cooperative, or cosmetic awareness only?
- Whether real player actions can influence NPC reactions in future versions
- Content moderation — fully automated or human review layer for flagged edge cases?
- App name — Motion, Status, or something else for store listing?

---

*DreamLaunch · Motion PRD v2.0 · May 2026*
