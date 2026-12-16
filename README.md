# DEAD DROP — Game Design & Technical Overview

**Project:** DEAD DROP  
**Genre:** Third-Person Extraction Shooter / Survival / Base Management  
**Engine:** Unreal Engine 5.8  
**Perspective:** Third-Person Shooter (TPS)  
**Multiplayer:** PvPvE  
**Network Architecture:** Listen Server / Steam  
**Technologies:** C++, Python, Blueprints, Nanite, Lumen, PCG  
**Status:** Pre-production / Concept Development

---

# 1. Game Vision

## 1.1 General Concept

DEAD DROP is a realistic third-person extraction shooter set in a contemporary Italian criminal underworld.

The player takes on the role of an independent criminal who starts with very limited resources and gradually builds their own criminal organization.

The objective is not simply to become the best fighter, but to build a criminal empire: acquire properties, upgrade a hideout, recruit associates, develop an economy, gain influence, and survive rival organizations.

The game combines several core gameplay pillars:

- **Extraction Shooter:** Raids, exploration, loot, PvPvE and extraction.
- **Base Management:** Hideout construction, upgrades and customization.
- **Economic Progression:** Money, goods, equipment and properties.
- **Criminal Organization:** Recruitment, contacts, reputation and factions.
- **Survival:** Death penalties, loot loss and resource management.
- **TPS Gameplay:** Third-person combat, character customization and immersion.

The goal is to create an original experience inspired by the progression and management mechanics of games such as Rust and other extraction shooters, without copying their settings, visual identities or gameplay directly.

## 1.2 Core Philosophy

Players must have a meaningful reason to return to their hideout after every raid.

The growth of their organization must be just as important as their personal progression.

Every raid should contribute to a larger objective: upgrading the hideout, unlocking new opportunities, expanding their network and increasing their influence.

The hideout is the heart of the experience and the primary element of long-term progression.

---

# 2. World and Art Direction

## 2.1 Setting: La Costa Nera

The game takes place in a fictional region of Southern Italy, inspired by several real-world locations:

- Campania and Naples.
- Sicily.
- Liguria and Genoa.
- The Italian Mediterranean coastline.

The objective is not to recreate an existing city accurately, but to build an original world inspired by Italian architecture, landscapes and atmosphere.

**Time period:** Contemporary, between 2020 and 2026.

**Overall tone:**
- Realistic.
- Mature.
- Dark.
- Cinematic.
- Immersive.

## 2.2 Visual Identity

The environment must have a distinctive and recognizable visual identity.

Architectural elements:
- Traditional Italian streets.
- Mediterranean apartment buildings.
- Luxury villas.
- Isolated estates.
- Industrial ports.
- Warehouses.
- Garages.
- Abandoned factories.
- Underground parking facilities.
- Restaurants and local businesses.
- Private properties.

Dominant materials:
- Weathered concrete.
- Natural stone.
- Marble.
- Dark wood.
- Oxidized metal.
- Damaged plaster.
- Mediterranean ceramic tiles.

Color palette:
- Beige and cream.
- Dark brown.
- Bottle green.
- Deep red.
- Concrete grey.
- Sodium yellow.
- Mediterranean blue.

## 2.3 Atmosphere and Lighting

The atmosphere should change depending on the location and time of day.

Examples:
- Intense Mediterranean sunlight.
- Dark and narrow streets.
- Rain falling on roads and harbor docks.
- Sodium street lighting.
- Warm lighting inside luxury properties.
- Cinematic shadows and realistic reflections.
- Subtle environmental fog and atmospheric depth.

**Technical requirements:**
- Unreal Engine 5.8 Lumen Global Illumination.
- Lumen Reflections.
- Nanite for suitable high-detail assets.
- Volumetric Fog used selectively.
- Physically Based Materials (PBR).
- Optimized lighting and shadow settings.

The environment must remain readable during gameplay. Visual atmosphere should never compromise combat visibility or navigation.

---

# 3. Core Gameplay

## 3.1 Third-Person Shooter

DEAD DROP is designed primarily as a Third-Person Shooter.

The player character must remain visible and customizable throughout gameplay.

Core movement and combat features:
- Over-the-shoulder camera.
- Camera shoulder switching.
- Walking and sprinting.
- Crouching.
- Tactical movement.
- Contextual cover system.
- Shoulder aiming.
- Weapon handling and recoil.
- Reloading and weapon switching.
- Physical inventory and weight management.
- Character clothing and equipment customization.
- Smooth movement and animation transitions.

Combat should feel grounded, tactical and responsive.

The player should be able to recognize other players through their clothing, equipment and visual progression.

## 3.2 Extraction Gameplay Loop

The core gameplay loop is:

1. Return to the hideout.
2. Manage inventory and equipment.
3. Select a raid destination.
4. Prepare weapons and supplies.
5. Enter the raid.
6. Explore the environment.
7. Collect valuable items and complete objectives.
8. Encounter AI enemies and other players.
9. Reach an extraction point.
10. Successfully extract and secure the loot.
11. Return to the hideout.
12. Sell, store or use collected resources.
13. Upgrade the organization.
14. Prepare for the next raid.

Death should create meaningful consequences.

Unsecured loot must be at risk, making extraction an important strategic decision.

---

# 4. The Hideout — Headquarters and Progression

The hideout is one of the most important systems in DEAD DROP.

It is the player's personal headquarters and the physical representation of their criminal organization's growth.

The player should be able to walk through their hideout, interact with its facilities and visually observe its evolution.

## 4.1 Hideout Progression

The hideout evolves through four major stages.

### Level 1 — The Basement

A small, run-down apartment or basement.

Initial facilities:
- Basic sleeping area.
- Small storage space.
- Simple workbench.
- Basic weapon storage.
- Personal desk.

### Level 2 — The Warehouse

A larger industrial property.

Facilities:
- Storage warehouse.
- Weapon workshop.
- Equipment room.
- Personal office.
- Garage.
- Improved security.

### Level 3 — The Villa

A private Mediterranean property.

Facilities:
- Luxury office.
- Large weapon workshop.
- Vehicle garage.
- Secure storage.
- Meeting room.
- Staff facilities.
- Expanded customization.

### Level 4 — The Estate

A large and highly customizable property.

Facilities:
- Multiple buildings.
- Large vehicle collection.
- Advanced workshops.
- Multiple storage facilities.
- Private security.
- Large meeting room.
- Extensive customization.

Progression must be visually represented through the actual environment, not just menus or statistics.

## 4.2 Hideout Facilities

| Facility | Purpose |
|---|---|
| Boss Office | Organization management |
| Armory | Weapons and equipment |
| Garage | Vehicle storage and customization |
| Vault | Money and valuable items |
| Workshop | Crafting and repairs |
| Warehouse | General storage |
| Meeting Room | Recruitment and organization management |

Each facility should provide useful gameplay functionality.

---

# 5. Raid Maps and Territories

The game should feature several distinct environments, each with its own identity, economy and risk level.

## 5.1 Porto Vecchio — Industrial Harbor

**Recommended first raid map.**

An industrial port featuring:
- Shipping containers.
- Warehouses.
- Shipyards.
- Cargo terminals.
- Harbor facilities.
- Industrial buildings.
- Waterfront roads.
- Multi-level structures.

Loot:
- Industrial materials.
- Commercial goods.
- Equipment.
- Valuable cargo.
- Technical components.

## 5.2 San Vittorio — Urban District

A dense Italian urban environment featuring:
- Apartment buildings.
- Shops.
- Parking garages.
- Narrow streets.
- Courtyards.
- Rooftops.
- Underground passages.

Loot:
- Valuable personal items.
- Documents.
- Equipment.
- Electronics.
- Collectibles.

## 5.3 Valle Scura — Countryside Estate

A fictional Sicilian countryside environment featuring:
- Isolated villas.
- Farms.
- Olive groves.
- Rural roads.
- Private estates.
- Abandoned properties.

Loot:
- Rare collectibles.
- Antiques.
- Valuable resources.
- Specialized equipment.

## 5.4 Costa Azzurra — Luxury Coastline

A wealthy Mediterranean coastal area featuring:
- Marinas.
- Yachts.
- Luxury hotels.
- Private villas.
- High-end restaurants.
- Exclusive properties.

Loot:
- Luxury items.
- Jewelry.
- Art collections.
- Rare valuables.

## 5.5 Zona Industriale — Industrial District

An abandoned industrial area featuring:
- Factories.
- Warehouses.
- Workshops.
- Production facilities.
- Industrial machinery.
- Underground infrastructure.

Loot:
- Components.
- Tools.
- Machinery.
- Technical resources.
- Crafting materials.

---

# 6. Factions and Organizations

The world should contain several competing organizations with different interests, territories and relationships.

## 6.1 Famiglia Bellandi

A traditional and influential criminal organization.

Characteristics:
- Strong regional influence.
- Established economic network.
- Private properties.
- Traditional hierarchy.
- Significant local connections.

## 6.2 I Corvi

A younger and more aggressive organization.

Characteristics:
- Strong urban presence.
- Opportunistic behavior.
- Territorial ambitions.
- Unstable alliances.
- Frequent conflicts with rival groups.

## 6.3 Agenzia Vesper

A private security company protecting industrial infrastructure and wealthy clients.

Characteristics:
- Professional security personnel.
- Access to private facilities.
- Advanced surveillance systems.
- Contracts and security operations.

## 6.4 I Lupi di Mare

An independent maritime network.

Characteristics:
- Sailors and transport workers.
- Harbor connections.
- Independent intermediaries.
- Access to coastal locations.

## 6.5 Faction Interactions

Factions should influence:
- Raid encounters.
- Available contracts.
- Merchant relationships.
- Prices and economic opportunities.
- Access to specific areas.
- Reputation and progression.

Faction relationships should evolve according to player actions and decisions.

---

# 7. Economic Progression and Loot

The economy must give meaning to every item collected during raids.

Items should have different uses and values depending on their purpose.

Collected items can be:

- Sold for money.
- Stored for future use.
- Used to upgrade hideout facilities.
- Used for crafting.
- Exchanged with specific contacts.
- Required to unlock new facilities.
- Used to complete contracts.

## 7.1 Progression Categories

| Category | Examples |
|---|---|
| Personal | Equipment, clothing and skills |
| Economic | Money, goods and properties |
| Material | Garage, workshop and storage |
| Social | Contacts, reputation and recruitment |
| Territorial | Access to locations and services |

The economy must create meaningful decisions.

A valuable item should not automatically be sold. The player should consider whether keeping it provides a better long-term benefit.

---

# 8. Multiplayer and Social Gameplay

DEAD DROP is designed around small-group multiplayer.

Initial multiplayer objectives:
- Solo gameplay.
- Duo gameplay.
- Small organized groups.
- PvPvE raids.
- AI-controlled factions.
- Persistent hideouts.
- Persistent inventories.
- Shared economic progression.
- Cooperative raid activities.

**Initial target:**
- 1–4 players per organization.
- 6–12 players per raid.

These are initial design targets and must be validated through performance and network testing.

The game should support cooperation while maintaining the danger of encountering rival players.

---

# 9. Core Design Differentiators

DEAD DROP must establish its own identity within the extraction shooter genre.

The central concept is:

**Your organization is your second character.**

The player's equipment can be lost during raids, but the organization represents their long-term progression.

Important design principles:

1. **Persistent progression:** The hideout evolves through investments and gameplay.
2. **Economic depth:** Items have different uses and values.
3. **Organizational progression:** Contacts, staff and facilities unlock new possibilities.
4. **Meaningful risk:** Death creates consequences.
5. **Visual progression:** The player's success must be visible in the world.

The player should feel that they are building something larger than their personal character.

---

# 10. First Playable Version — Vertical Slice

The initial development target should be a complete and enjoyable gameplay loop.

Do not attempt to build the entire world immediately.

## 10.1 Initial Content

**Hideout:**
- One fully explorable hideout.
- Basic customization.
- Functional storage.
- Armory.
- Workshop.
- Upgradeable facilities.

**Raid Environment:**
- One complete raid map: Porto Vecchio.
- Industrial and harbor environments.
- Multiple buildings and interiors.
- Loot locations.
- AI-controlled enemies.
- Extraction points.

**Player:**
- TPS character.
- Weapon handling.
- Inventory.
- Equipment.
- Character customization.

**Gameplay Systems:**
- Loot collection.
- Inventory management.
- Extraction timer.
- Death and loot loss.
- Persistent saving.
- Basic economic progression.

**Multiplayer:**
- Listen Server.
- Steam integration.
- Server-authoritative gameplay.
- Replicated inventory and loot.
- Replicated extraction system.

## 10.2 Vertical Slice Objective

The player must be able to:

1. Enter their hideout.
2. Prepare their equipment.
3. Join a raid.
4. Explore Porto Vecchio.
5. Collect loot.
6. Encounter AI and other players.
7. Reach an extraction point.
8. Successfully extract.
9. Return to the hideout.
10. Store or sell the loot.
11. Upgrade a facility.

This complete gameplay loop is the first major milestone.

---

# 11. Technical Architecture — Unreal Engine 5.8

## 11.1 Existing Project Foundation

The project starts from an existing multiplayer foundation called **MultiV3**.

Existing foundation:
- Unreal Engine 5.8.
- Listen Server architecture.
- Steam integration.
- SteamSockets.
- Steam AppID 480.
- Custom GameInstance.

The existing architecture should be inspected before introducing new systems.

Preserve functional multiplayer systems whenever possible.

Avoid unnecessary rewrites of existing networking infrastructure.

## 11.2 Core Technologies

| System | Technology |
|---|---|
| Character | C++ / Enhanced Input |
| Environment | Nanite / Lumen |
| Procedural Generation | PCG / Python |
| Inventory | Replicated C++ |
| Loot | Server-authoritative Actors |
| Hideout | Actors / Blueprints |
| Persistence | USaveGame |
| Multiplayer | Listen Server / Steam |
| AI | Unreal AI / Behavior Trees |
| Animation | Animation Blueprints |
| Gameplay Interaction | C++ / Blueprints |

## 11.3 Networking Requirements

All important gameplay operations must be validated by the server.

This includes:
- Loot collection.
- Inventory modifications.
- Item transfers.
- Equipment changes.
- Damage.
- Death.
- Extraction timers.
- Extraction validation.
- Persistent progression.
- Hideout upgrades.

Use authoritative server logic through `HasAuthority()` and appropriate server RPCs.

Clients must never be trusted to independently validate important gameplay operations.

Persistent data must be handled through a reliable saving architecture using `USaveGame` initially, with consideration for a dedicated persistence backend as the project grows.

## 11.4 Python Editor Automation

Python scripts should be used to automate repetitive Unreal Editor tasks.

Examples:
- Creating blockouts.
- Generating modular structures.
- Placing assets.
- Creating folders and organizing actors.
- Configuring lights.
- Creating materials.
- Setting up environmental elements.
- Automating map construction.

Scripts must be compatible with Unreal Engine 5.8 and use the `unreal` Python API.

All generated scripts must include:
- Clear structure.
- Comments.
- Error handling.
- Validation.
- Safe execution practices.
- Idempotent behavior whenever possible.

## 11.5 Environment Rendering

Visual quality is a major priority.

Use:
- Nanite for suitable high-detail geometry.
- Lumen for global illumination and reflections.
- High-quality PBR materials.
- Carefully configured shadows.
- Volumetric Fog where appropriate.
- Optimized vegetation and environmental assets.
- PCG for large-scale procedural placement.

The target is a realistic, cinematic environment that remains performant during multiplayer gameplay.

---

# 12. Development Roadmap

Development should proceed through small, independently testable milestones.

## Phase 1 — Project Inspection and Foundation
- Inspect MultiV3.
- Verify Steam multiplayer.
- Review existing GameInstance.
- Establish project structure.
- Define coding conventions.

## Phase 2 — First Environment
- Build Porto Vecchio.
- Establish the visual identity.
- Create the main level layout.
- Integrate modular assets.
- Configure Lumen and Nanite.
- Optimize the environment.

## Phase 3 — TPS Character
- Movement.
- Camera.
- Aiming.
- Weapons.
- Animations.
- Damage and death.

## Phase 4 — Extraction Gameplay
- Loot spawning.
- Item collection.
- Inventory.
- Extraction zones.
- Extraction validation.
- Death penalties.

## Phase 5 — Hideout
- Initial hideout environment.
- Storage.
- Armory.
- Workshop.
- Upgrade system.
- Persistent progression.

## Phase 6 — Economy and Factions
- Currency.
- Item values.
- Merchants.
- Contracts.
- Reputation.
- Faction relationships.

## Phase 7 — Multiplayer Validation
- Replication testing.
- Server authority.
- Multiplayer inventory.
- Loot synchronization.
- Extraction synchronization.
- Persistence validation.

## Phase 8 — Polish and Optimization
- Lighting.
- Materials.
- Environmental details.
- Audio.
- Animations.
- Performance.
- Gameplay balancing.

Each phase must be validated before moving to the next major phase.

---

# 13. AI Development Assistant — Working Instructions

The AI assistant acts as a Senior Unreal Engine 5.8 Technical Artist, Level Designer and Gameplay Programmer.

Its responsibility is to help build DEAD DROP step by step.

## 13.1 General Rules

1. Never attempt to build the entire game in one operation.
2. Work only on the currently requested module.
3. Inspect the existing project before making architectural changes.
4. Preserve the existing MultiV3 foundation.
5. Always respect multiplayer replication.
6. Prefer reusable and modular systems.
7. Use Unreal Python for editor automation when appropriate.
8. Provide clean and documented C++ code.
9. Clearly explain all manual Editor operations.
10. Wait for validation before moving to the next major module.

## 13.2 Environment Creation Rules

When creating environments:

- Prioritize actual production-quality assets over primitive blockout geometry.
- Use modular environment kits wherever possible.
- Maintain consistent art direction.
- Build believable architecture.
- Avoid repetitive asset placement.
- Create interesting navigation and verticality.
- Design spaces specifically for TPS gameplay.
- Maintain combat readability.
- Optimize for multiplayer performance.

If a suitable asset is unavailable, explain the limitation and propose an appropriate alternative.

Do not pretend that an asset has been imported or that a map has been built unless the operation has actually been completed and verified.

## 13.3 Code Delivery Rules

For every programming task:

- Specify the target file.
- Provide complete scripts when requested.
- Identify dependencies.
- Explain where the code must be placed.
- Explain how to execute it.
- Identify expected results.
- Include validation steps.
- Explain common errors and how to fix them.

Never silently replace existing project files or remove working functionality.

## 13.4 Iterative Workflow

The required workflow is:

**Inspect → Plan → Implement → Execute → Validate → Improve → Wait for Approval.**

Do not proceed to the next major system until the current system has been reviewed and approved.

---

# 14. Overall Project Objective

DEAD DROP aims to create a distinctive, realistic Italian crime-world extraction shooter.

The player begins with almost nothing and gradually builds a criminal organization through exploration, extraction, economic progression and hideout development.

The ultimate goal is to create an immersive world where:
- Every raid has a purpose.
- Every item has potential value.
- Every upgrade changes the player's experience.
- Every successful extraction contributes to long-term progression.
- Every player's hideout reflects their achievements.

**The core identity of DEAD DROP:**

*Enter with nothing. Extract with everything. Build an empire.*

---

**Development priority:** Deliver a visually impressive and fully functional first playable experience before expanding the world.

**Current initial target:** One Italian hideout, one industrial harbor raid map, a functional TPS character, loot, extraction, persistence and multiplayer support.
