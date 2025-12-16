Welcome to the Apocalypse wiki!
Project Study Complete ✅
I've studied your Unity Apocalypse project extensively. Here's what I understand:

Core Game Type
Third-person shooter (TPS) survival game built on JUTPS (Julhiecio TPS Controller) framework
Post-apocalyptic setting with dynamic challenges, survival mechanics, and loot systems
Major Systems
1. Challenge System

Dynamic mission spawning with different types (Rescue, Supply Drop, Boss Fight, Control Point)
ChallengeManager handles world events, daily/weekly challenges
ChallengeSpawner manages enemy/civilian/loot spawning at mission zones
Integration with UI notifications and compass markers
Auto-cleanup when challenges complete/fail
2. Progression System

XP-based levelling (levels 1-10)
Cumulative XP requirements (100 → 4,500 total XP)
Skill points earned per level
Integrated with gear score calculation
3. Loot System

5 rarity tiers (Common → Legendary)
Gear score scaling with player level
PlayerInventory singleton with persistent save/load via PlayerPrefs
Auto-spawning on enemy death
Ground detection and visibility helpers
4. Survival System

Temperature management (0-100%, decreases over time)
Stamina system with regeneration
Infection system (grows over time, causes damage at 100%)
Cold damage occurs when the temperature is < 20%
Safe zone integration
5. Faction System

Player, Rogue, Civilian, Neutral, Enemy, Friendly factions
Configurable enemy/ally relationships
Integration with JU TPS AI systems
6. Character/AI Systems

Built on JUTPS' third-person controller
CharacterSpawner for ambient civilian pooling (max 10 active)
ChallengeSpawner for mission-specific enemies
Mission zones start inactive, activate on demand
Weapon system with inventory integration
7. UI/HUD Systems

HUDManager coordinates all displays
Challenge notifications with progress tracking
Health, stamina, temperature, and infection displays
XP/level progress bars
Loot pickup UI
Key Architecture Patterns
Singleton managers (GameManager, LootManager, ChallengeManager, etc.)
ScriptableObject-based data (ChallengeData, MissionData, LootItemData, SkillData)
Event-driven systems using UnityEvents
Object pooling for performance (civilians, audio, particles)
Modular spawn zones with activation lifecycle
Project Structure
Main scene: Apocalypse.unity
Custom scripts: Scripts
Third-party: JUTPS, Cozy Weather, UGUIMiniMap
Extensive documentation in markdown files