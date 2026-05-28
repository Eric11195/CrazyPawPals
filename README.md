# Crazy Paw Pals

> Project 2 for the Video Game Design degree at UCM (Universidad Complutense de Madrid).  
> A 2D top-down roguelite deck-builder shooter built from scratch in **C++** with **SDL2**, a **custom ECS**, a **custom event system**, and a **custom physics layer**.

![C++](https://img.shields.io/badge/Language-C%2B%2B17-blue?logo=cplusplus)
![SDL2](https://img.shields.io/badge/Framework-SDL2-red)
<!--![Engine](https://img.shields.io/badge/Engine-Custom_ECS-orange)-->
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey?logo=windows)

---

## Screenshot

![Gameplay](docs/gif/cartas.gif)

*Card draw, card use, and mana management mid-wave. Each card fires a distinct projectile pattern toward the mouse cursor.*

---

## What this project is

A strange plague of creatures has invaded a cat café. As one of the café's guardian cats, the player defends against 10 escalating waves of enemies using a combination of a main weapon and a spell deck. The card deck is the heart of the system: spells must be cast from a single visible card drawn from a shuffled deck, spent cards go to a discard pile, and the player must manually (or automatically) reload before the deck runs out.

The game was designed and built by a 9-person team. All underlying technology — ECS, physics, event system, rendering pipeline, and card engine — was written in C++ with SDL2. No game engine was used.
For a more detailed explanation see [GameDesignDocument.md](GameDesignDocument.md)

**Why it is technically interesting:**
- Every system is from scratch: ECS, event bus, physics integration, 2D renderer, and card state machine
- The pub-sub **event system** decouples game-wide signals (enemy died, card milled, shuffle started) from the systems that react to them — including movement, wave progression, and card effects
- The **deck** manages three zones (draw pile, hand, discard pile) plus a `mill` action that fires top-of-deck cards with secondary effects, wired entirely through the event system
- **Movement** uses a separate acceleration/deceleration model per axis with smoothstep-interpolated dashing
- **Mythic items** and **wave events** create emergent build variance across runs without any procedural content

---

## Key Technical Highlights

| Area | What was built |
|---|---|
| **Custom ECS** | C++ entity-component-system with typed component storage, component-id bitmasks, and a singleton `Manager` |
| **Event system** | Pub-sub bus with typed `event_name` enum, `event_receiver` base class, `forward_list` subscriber chains, and an `event_manager` singleton |
| **Deck engine** | Three-zone card state machine (draw pile → hand → discard) with shuffle, reload timer, mill, and per-card play/discard/mill destinations |
| **Card archetypes** | 13+ cards across archetypes: Cycle, Multi-hit, Mill, Prime, High Costs — each with distinct `on_play`, `on_mill`, `update` overrides |
| **Movement** | Acceleration/deceleration velocity model; smoothstep dash (`t²(3−2t)` lerp); freeze; event-driven deceleration modifier |
| **Mythic items** | 9 passive items with positive + negative trade-offs; modify mana regen, speed, health cap, deck behaviour |
| **Wave event system** | Token-based enemy spawning; pity counter (max 3 waves without event); 2 active wave modifiers (ice skate, star shower) |
| **Custom physics** | Rigidbody integration, AABB collision, trigger/solid modes, velocity-based movement |
| **Fog mechanic** | End-of-wave hazard that covers the map and deals 8% HP/s to the player, forcing engagement |
| **Data-driven config** | JSON loader for all game parameters; CSV log writer for playtesting analytics |

---

## My Contributions

I was **main designer** of the game and implemented the following systems.

### 1 — Event System

A lightweight publish-subscribe bus decoupling game-wide signals from their consumers. Any class can subscribe by inheriting `event_receiver` and overriding `event_callback0`/`event_callback1`. Firing an event dispatches it to all live subscribers immediately.

```cpp
// EventsSystem.hpp — subscriber chain per event
class event_triggerer {
    std::forward_list<std::pair<event_receiver*, ev_rec_func>> suscribers_vec;
public:
    void suscribe(event_receiver* e, ev_rec_func f) {
        suscribers_vec.push_front({e, f});
    }
    void trigger_event(const event_receiver::Msg& m) {
        for (auto& [recv, fn] : suscribers_vec)
            (recv->*fn)(m);
    }
};
```

Events in use: `mill` (card milled from deck, carries mana cost in payload), `shuffle` (reload started), `change_deccel` (movement speed modifier), `enemy_dead`, `player_dead`.

The `Msg` struct carries a `float_value` and `int_value` so events can pass numeric payloads without allocation.

**Example — movement reacts to events:**
```cpp
// MovementController subscribes on construction, unsubs on destruction
MovementController::MovementController(...) {
    event_manager::Instance()->suscribe_to_event(
        event_system::change_deccel, this, &event_receiver::event_callback0
    );
}
void MovementController::event_callback0(const Msg& m) {
    _decceleration *= m.float_value; // e.g. ice skate wave event slows turns
}
```

---

### 2 — Card Management System

The deck has three zones. The player always sees exactly one card (the **hand**). Using it consumes mana and fires the card's effect; discarding it fires the weapon instead and advances the hand. When the draw pile empties the deck automatically reloads.

```
[draw_pile]  →  pop_first()  →  [hand]
                                   │  use_card()   → fires on_play() → [discard / draw / destroy]
                                   │  discard_card() → fires weapon  → [discard / draw / destroy]
                                   │  mill()       → fires on_mill() → [discard / draw / destroy]
                                                       fires event_system::mill(mana_cost)
[discard_pile] ──── reload() ────► [draw_pile] (shuffled, 1000 ms timer)
```

The `mill` action (used by cards like `Commune`, `EldritchBlast`) pops the top of the draw pile and fires its `on_mill()` — a secondary effect that can be distinct from `on_play()`. It then broadcasts the `mill` event with the card's mana cost, which other cards subscribe to for synergy effects.

```cpp
// Deck.cpp — mill fires both the card effect and the event
std::pair<bool, Card*> Deck::mill() noexcept {
    if (!_draw_pile.empty()) {
        _last_milled_card = _draw_pile.pop_first()->on_mill(*this, &_tr->getPos());
        event_system::event_receiver::Msg mill_msg;
        mill_msg.int_value = _last_milled_card->get_costs().get_mana();
        Game::Instance()->get_event_mngr()->fire_event(event_system::mill, mill_msg);
        sdlutils().soundEffects().at("card_mill").play();
    }
    return {milled, _last_milled_card};
}
```

Card play destinations are per-card (not hardcoded): each card sets its own `get_play_destination()` and `get_mill_destination()` to `DISCARD_PILE`, `DRAW_PILE`, or `DESTROY`. This gives each card precise control over its lifecycle without Deck needing special cases.

---

### 3 — Movement

360-degree movement with a separate acceleration/deceleration model. The controller distinguishes acceleration (speeding up or turning sharply) from deceleration (slowing down) and applies different rates:

```cpp
// MovementController.cpp
Vector2D expected_speed = _input * _max_speed;
Vector2D speed_dif = expected_speed - _tr->getDir();

float accelRate = (speed_dif heading away from current dir || sharp turn)
    ? _decceleration
    : _acceleration;
accelRate *= delta_time / 1000.0f;
_tr->add_directional_speed(speed_dif * accelRate);
```

**Dash** uses a smoothstep (`t² (3−2t)`) interpolation between start and target positions so it eases in and out rather than teleporting:

```cpp
float t = 1.0f - (float(_time_remaining) / float(_dash_duration));
t = t * t * (3.0f - 2.0f * t);          // smoothstep
Vector2D newPos = _start_pos + (_dash_pos - _start_pos) * t;
_tr->setPos(newPos);
```

During a dash, the collider switches to trigger mode so the player passes through enemies rather than blocking against them.

---

### 4 — Cards Implemented

Each card inherits from `Card` and overrides `on_play()`, optionally `on_mill()` and `update()`. The following are cards I designed and implemented:

| Card | Archetype | Effect |
|---|---|---|
| **Fireball** | — | Fires a large slow projectile to the cursor |
| **Lighting** | — | Fires a fast thin projectile |
| **Minigun** | Multi-hit | Fires 10 bullets over 1.5 s; `update()` loop; fires double if primed |
| **Fulgur** | Prime, High Cost | Fires 8 bullets in 0.5 s burst after a windup |
| **EldritchBlast** | Mill | Gains an extra shot each time it is milled |
| **Primordia** | Mill, Prime | Different `on_mill()` from `on_play()`; has `update()` for timed effects |
| **Commune** | Mill, High Cost | Mills the top card and applies its effect |
| **Evoke** | Mill, High Cost | Summons a projectile pattern based on milled cards |
| **Kunai** | Cycle | Low cost, fast cycle tool |
| **CardSpray** | Mill | Fires in a spread pattern from milled cards |
| **QuickFeet** | — | Temporarily boosts `_max_speed` via `MovementController` for 1 s |

The `Prime` mechanic lets certain cards check `deck.get_primed()` for an enhanced version of their effect.

---

### 5 — Artifacts (Mythic Items)

Mythic items are powerful passives earned from event waves and boss kills. Each has a positive effect and a drawback, inspired by Risk of Rain 2's lunar items.

| Item | Effect |
|---|---|
| **Blood Claw** | Kill → gain shield; max HP halved |
| **Blood Pact** | Melee on mill; mana regen halved |
| **Claw File** | Max speed +; turn speed reduced |
| **Dream Recycler** | Discarded cards cycle back sooner |
| **Incense** | Passive mana regen boost; max mana reduced |
| **Quick Draw Deck** | Reload time halved; discard pile cards skip draw pile |
| **Uranium Socks** | Dash travels farther; cooldown tripled |
| **Zoomies Inducer** | Movement speed burst on card use; control reduced |
| **Curtain Reaper** | Boss-exclusive: a second life with altered stats |

Items modify live component values (movement speed, reload time, mana regen) at pickup time via direct component access through the ECS `Manager`.

---

## Game Design — How the Systems Connect

```
[Player input]
       │
       ├── LMB → weapon fire (triggered by discard_card())
       └── RMB → use card (use_card()) → on_play() → spawns projectile ECS entities
                                        → fires event if card has mill/effect chain

[Enemy killed]
       └── WaveManager::event_callback1(enemy_dead) → decrement enemy count
                                                     → if zero → end wave → rewards menu

[Reload started]
       └── event_system::shuffle → any subscriber (e.g. UI animations) reacts

[Wave event active]
       └── IceSkate → fires change_deccel → MovementController slows turning
       └── StarShower → spawns periodic projectiles from above
```

---

## Enemy Roster

| Enemy | Behaviour | Spawn cost |
|---|---|---|
| **SarnoRata** | Charges player, AoE melee after delay | 1 |
| **MichiMafioso** | Backs off, shoots at player's 1-second-old position | 1 |
| **PlimPlim** | Fires 3-shot arc toward nearest player | 1 |
| **Boom** | Seeks player; explodes on contact | 2 |
| **Ratatouille** | Orbits player; damages on touch (spawns in groups of 3) | 2 |
| **Basurero** | Spawner; low HP → summons Rey del Basurero | 4 |
| **CatKuza** | Boss: complex multi-phase attack patterns | 3 |
| **SuperMichiMafioso** | Boss: AoE patterns + spawns MichiMafiosos | 3 |

Waves use a **token budget** that grows by 3 each wave (starting at 3). Each enemy type costs tokens to spawn, creating natural difficulty scaling without hardcoded wave tables.

---

## Code Structure

| Path | Responsibility |
|---|---|
| [`src/utils/EventsSystem.hpp`](project/src/utils/EventsSystem.hpp) | Pub-sub event bus: `event_manager`, `event_triggerer`, `event_receiver` |
| [`src/our_scripts/components/cards/Deck.cpp`](project/src/our_scripts/components/cards/Deck.cpp) | Three-zone deck state machine, mill, reload, use/discard |
| [`src/our_scripts/card_system/Card.hpp`](project/src/our_scripts/card_system/Card.hpp) | Base card class with play/mill/discard destination enum |
| [`src/our_scripts/card_system/PlayableCards.hpp`](project/src/our_scripts/card_system/PlayableCards.hpp) | All 13+ card implementations |
| [`src/our_scripts/components/movement/MovementController.cpp`](project/src/our_scripts/components/movement/MovementController.cpp) | Acceleration model, smoothstep dash, freeze, event subscription |
| [`src/our_scripts/mythic/MythicItems.cpp`](project/src/our_scripts/mythic/MythicItems.cpp) | 9 mythic item definitions and pickup effects |
| [`src/our_scripts/components/WaveManager.h`](project/src/our_scripts/components/WaveManager.h) | Token spawner, event pity, fog activation, wave event selection |
| [`src/our_scripts/wave_events/`](project/src/our_scripts/wave_events/) | `IceSkate`, `StarShower` wave modifier implementations |
| [`src/our_scripts/states/`](project/src/our_scripts/states/) | Enemy state machine: Walking, Waiting, Attacking, Dashing, Rotating |
| [`src/ecs/`](project/src/ecs/) | Custom ECS: `Entity`, `Component`, `Manager` |
| [`src/physics/`](project/src/physics/) | Custom physics: rigidbody, AABB collision, velocity integration |
| [`src/rendering/`](project/src/rendering/) | Camera, camera follow, card rendering |
| [`src/json/`](project/src/json/) | Custom JSON parser for data-driven configuration |

---

## How to Run

**Executable:** download from [`docs/CPP_Installer_multi.exe`](docs/CPP_Installer_multi.exe) (includes all SDL2 DLLs).

**From source:** requires CMake 3.30+ and MSVC. Run `build_debug_x64.bat` or configure via `CMakePresets.json`. SDL2 libraries are bundled under `project/lib/`.

---

## Author

**Izan de Vega López** — main designer and programmer.

Core systems designed and implemented: event system, deck engine, card management, player movement, 11 playable cards, mythic items.

Team project — UCM Video Game Design degree, Project 2 (C++ Programming subject). Team: Curtain Reaper (9 members).

---

## References

- **Risk of Rain 2** — mythic item trade-off design
- **One Step from Eden** — card-as-spell + basic attack split; deck reload mechanic
- **Magic: The Gathering** — mill mechanic
- **Plants vs. Zombies GW2** — wave event modifiers
