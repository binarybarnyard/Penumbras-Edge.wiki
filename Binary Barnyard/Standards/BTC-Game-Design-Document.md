# Penumbra's Edge Game Design Document

## 1. Title Page

- **Title**: Penumbra's Edge
- **Author(s)**: Nicholas Larsen, aka Skathix
- **Date**: October 31, 2024
- **Version**: 0.2 alpha

## 2. Table of Contents

1. [Title Page](#1-title-page)
2. [Table of Contents](#2-table-of-contents)
3. [Game Overview](#3-game-overview)
   - [3.1 Game Concept](#31-game-concept)
       - [3.1.1 Unique Mechanics](#311-unique-mechanics)
       - [3.1.2 Unique Angle](#312-unique-angle)
   - [3.2 Core Mechanics](#32-core-mechanics)
       - [3.2.1 Movement Mechanics](#321-movement-mechanics)
       - [3.2.2 Combat Mechanics](#322-combat-mechanics)
       - [3.2.3 Progression Mechanics](#323-progression-mechanics)
       - [3.2.4 NPC Interactions](#324-npc-interactions)
4. [Story](#4-story)
   - [4.1 Setting](#41-setting)
   - [4.2 Characters](#42-characters)
   - [4.3 Plot](#43-plot)
5. [Levels](#5-levels)
6. [Art and Sound](#6-art-and-sound)
7. [Technical Specifications](#7-technical-specifications)
   - [7.1 Engine](#71-engine)
8. [Project Timeline](#8-project-timeline)
   - [8.1 Milestones](#81-milestones)
9. [Additional Notes](#9-additional-notes)
   - [9.1 Additional Considerations](#91-additional-considerations)
10. [Elevator Pitch](#10-elevator-pitch)

## 3. Game Overview

### 3.1 Game Concept

**Concept**: *Penumbra's Edge* is a dystopian, female-led Metroidvania where players navigate a city in ruin, balancing survival against mounting psychological stress. With dynamic combat and exploration, players face both inner and outer demons to reclaim the city and Penny's confidence.

#### 3.1.1 Unique Mechanics

- **Bunny Jumping**: Inspired by *Quake 3 Arena* and *Orange Smoothie Productions*, *Penumbra's Edge* includes bunny jumping mechanics, allowing for fast-paced, fluid movement that lets Penny keep momentum through dashes and jumps.
- **Sanity Meter**: To balance Penny’s mental state, players must manage light sources to prevent sanity loss, influencing enemy difficulty and behavior. The mechanic adds urgency to boss battles and exploration.
- **Modern Alchemy**: Scavenged capsule meds can be combined for unexpected effects, adding strategic depth with a twist similar to *Resident Evil*’s resource system.

#### 3.1.2 Unique Angle

*Penumbra's Edge* brings a unique player-centric “enrage timer” via the sanity meter, pushing players to act quickly while managing light sources. This intense, survival-focused mechanic is coupled with a protagonist-driven story that offers a mental health-positive message, emphasizing resilience.

### 3.2 Core Mechanics

#### 3.2.1 Movement Mechanics

- **Jumping**: Basic jump, double jump, and dash mechanics are available, with bunny jumping allowing Penny to maintain momentum. The bunny jump replaces a traditional long jump and integrates with both dashes and double jumps for seamless movement.
- **Wall Slide**: Penny can cling to and slide down walls, adding vertical navigation depth.
- **Fast Travel**: A network of connected areas unlocks as players progress, facilitating navigation.

#### 3.2.2 Combat Mechanics

- **Melee**: Penny’s melee weapon progresses from a basic bat to the fully evolved Vorpal Blade, with four stages enhancing attack power, range, and visual design.
- **Ranged**: Starting with a slingshot, Penny’s ranged weapons progress, ending with dual pistols. Ideas for ranged combat effects and engagement needed.
- **Jump Slash**: A dynamic aerial attack that knocks enemies back, inspired by *Super Smash Bros*’ Kirby move.
- **Dash Slash**: Penny slashes while dashing, generating a temporary defensive shield.
- **Consumables**: Pills and meds can be used to enhance stats or manage sanity.

#### 3.2.3 Progression Mechanics

- **Key Fragments**: Players collect three pieces of a key to unlock the capitol building. Each fragment is guarded by a temple boss and increases Penny’s health or sanity capacity.
- **Vorpal Shards**: Five shards unlock and upgrade the Vorpal Blade, improving damage, range, and attack speed.
- **Hidden Guns**: Optional gun upgrades are scattered across the map, each adding to the progression of Penny’s arsenal.

#### 3.2.4 NPC Interactions

- **Snap**: A medic who provides healing and occasionally advances the storyline.
- **Crackle**: The merchant and innkeeper by the Capitol, Crackle keeps a fire burning and offers items, quests, and consumables.
- **Pops**: The city’s grumpy old engineer, responsible for keeping essential parts of the infrastructure working.

## 4. Story

### 4.1 Setting

The game’s world is a haunting, distorted overlay of two realities—an urban dystopia where buildings merge into each other, twisted and decayed. **Little Rock** is a city in collapse, with broken infrastructure, jutting pink globules corrupting both environment and people, and breathing architecture alive with horrors. Inspired by H.P. Lovecraft and Stephen King, this world is full of twisted, shifting alleyways, flickering streetlights, and suffocating shadows.

### 4.2 Characters

- **Penny (Penumbra)**: Once insecure and sheltered, Penny is forced into survival mode when her father and brother go missing. With a love for apocalypse theory, she’s finally putting her ideas to practice, but she learns the difficulty of real survival. Through her journey, Penny’s confidence grows as she discovers her inner resilience.
- **Supporting Characters**:
  - **Snap**: A rugged medic who administers treatment but often shares rough advice.
  - **Crackle**: A warm but mysterious innkeeper, with a hidden agenda.
  - **Pops**: The cranky engineer, who reluctantly helps Penny navigate the city’s ruins.
- **Villain (The Overlord)**: A twisted version of Penny’s father from a parallel universe, driven by grief over losing his children. The Overlord’s desperation to reunite with his family led to the merge, ultimately consuming his sanity.

### 4.3 Plot

**Plot Summary**: Penny embarks on a mission to rescue her family in a city beset by supernatural horrors. Each dungeon represents aspects of her psyche, with bosses symbolizing her inner battles and fears. Overcoming them grants her newfound strength, preparing her for a climactic showdown with her father-turned-Overlord in the Capitol.

## 5. Levels

- **1. Her Apartment**: A cluttered, nostalgic base where Penny can regroup, surrounded by relics from her past.
- **2. Paranoia Dungeon**: Filled with illusions, mimicry, and ambushes from mutated townsfolk, this place heightens players’ senses.
- **3. Madness Dungeon**: Surreal and chaotic, with shifting walls and grotesque enemies reflecting Penny’s growing turmoil.
- **4. Isolation Dungeon**: Oppressive, labyrinthine corridors where players face enemies that blend into the background, mirroring loneliness.
- **5. Decay Dungeon**: A crumbling expanse with hazards of collapsing debris and mutants, where the decay around echoes inner despair.

## 6. Art and Sound

**Art Style**: The game employs gritty 16x16 pixel art for a distinct, dark aesthetic that brings Little Rock’s dystopian look to life. Characters and environments are crafted with LPC Spritesheet, Tilemancer, and Lospec Pixel Editor for detailed but minimalistic visuals.

**Sound Design**: The soundtrack is ambient and ominous, made with tools like Bosca Ceoil, BeepBox, SFXR, and BFXR. Environmental sounds, from creaking buildings to enemy growls, accentuate the horror theme.

## 7. Technical Specifications

### 7.1 Engine

- **Engine**: Godot (with C# scripting)
- **Primary Tools**:
   - Art: LPC Spritesheet Character Generator, Tilemancer, Lospec Pixel Editor, Piskel
   - Sound: Bosca Ceoil, BeepBox, SFXR, BFXR
- **Platforms**:
   - **Primary**: PC
   - **Potential Expansion**: Mobile (future scope)

## 8. Project Timeline

### 8.1 Milestones

1. **Pre-production**:
    - Complete Game Design Document.
    - Initial Art and Sound Concept.
2. **Production**:
    - Character Animations and Environment Tilesets.
3. **Alpha**:
    - Implement Core Gameplay Mechanics.
    - Initial Testing and Feedback.
4. **Beta**:
    - Complete Gameplay Loop and Refinements.
5. **Release**:
    - Final Polishing and Marketing.

## 9. Additional Notes

### 9.1 Additional Considerations

- **Community Engagement**: Engage players through development updates on forums and social media, incorporating feedback early on.
- **Portfolio Documentation**: Keep a development blog to showcase the process, from concept to launch.

## 10. Elevator Pitch

*Penumbra's Edge* is a haunting Metroidvania set in a distorted, dystopian cityscape. Players take on the role of Penny, a resourceful young woman who must survive mutated horrors, manage her sanity, and uncover her lost family’s fate. Through psychological combat, exploration, and dynamic storytelling, players will experience a world where every encounter brings Penny closer to unlocking both the city’s secrets and her own resilience.

