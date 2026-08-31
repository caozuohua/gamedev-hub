魔塔游戏开发提示词

---

Develop a complete classic-style "Magic Tower" (魔塔) HTML5 game in a single HTML file with embedded CSS and JavaScript, featuring rich gameplay across 12 dungeon floors.

## Core Requirements

- **Single file**: All HTML, CSS, and JS in one `.html` file, no external dependencies.
- **Map**: 13×13 grid per floor, border walls `#`, corridors at odd coordinates. Each floor defined as a compact string array.
- **Player**: Arrow keys / WASD + on-screen D-pad. Face direction with visual indicator.

## Game Systems

### Player Stats
- HP, maxHP, attack, defense, gold, exp, level, nextExp threshold
- Level up automatically when exp ≥ nextExp; nextExp grows 1.4× each level
- Each level: +250 maxHP, +250 HP, +3 atk, +3 def
- Start: HP 1000, atk 12, def 8, nextExp 80

### Monsters
- 14 monster types, each a unique lowercase/uppercase letter code with unique emoji
- Fields: `n` name, `hp`, `atk`, `def`, `gold`, `exp`, `e` emoji, optional `spec`
- Monster special abilities: `magic` (defense effectiveness halved) or `first` (strikes first — player takes full rounds of damage)
- Other monsters are normal (player strikes first, monster retaliates on rounds-1)

### Items (all distinct single chars)
- **Keys**: y/b/r/g (yellow/blue/red/green), rendered as 🔑
- **Potions**: p(+300HP❤️) q(+800HP💙) Q(+2000HP💜)
- **Gear**: w(圣剑+18atk⚔️) a(圣盾+18def🛡️) W(神剑+30atk) A(龙鳞甲+30def)
- **Terrain items**: +经验石(+40exp💎) $金币堆(+80gold💰)

### Tile Map
- `#` wall, `.` floor, `>` stairs up, `<` stairs down, `c` hidden wall (looks like wall but passable when discovered)
- `1/2/3/4` doors (yellow/blue/red/green), consumed with matching key
- `S` shop, `N` NPC, `H` spring (full heal), `G` chest (random reward)
- `C` forge (free +15 atk or def, once per forge), `E` teleport (choose any visited floor)
- `T` spike trap (-50HP, absorbed into floor), `@` player spawn (floor 0 only, replaced with `.` at init)
- Monsters use distinct letters from items/terrain — no character collisions allowed

### Combat
- Damage formula: player damage per round = max(1, atk - monster.def). Monster damage = max(0, monster.atk - player.def) for normal; for `magic`, use def×0.5. Rounds = ceil(monster.hp / playerDmg). Player loss = (rounds - 1) × monsterDmg (normal) or rounds × monsterDmg (`first`). Minimum player loss = 0.
- Battle confirmation modal shows monster stats and expected loss. Optional toggle to skip confirmation.
- Combat preview panel always shows forecast for the cell in front of player's facing direction.

### Doors
- Opening a door consumes a key and awards a small bonus: yellow → +5 gold, blue → +100 HP, red → +2 atk, green → +2 def. This creates resource linkage between keys, doors, and stat progression.

### Hidden Walls (`c`)
- Invisible when unrevealed (render as wall `🧱`). Revealed by stepping on an adjacent cell or defeating a monster adjacent to them. Once revealed, becomes traversable `○`.

### NPCs & Shops
- Each floor has an NPC with contextual hint text.
- Shops offer 3 options (atk/def/HP upgrades) priced by floor tier: 5 shop tiers across floors 1,3,5,8,10.

### Death Check
- `updateStats()` checks `if(G.hp<=0 && !G.won) die()` every render cycle to catch death from any source.

### Save/Load
- localStorage, triggered by buttons or spacebar. Game state serialized as JSON including Set→Array conversions for hiddenRevealed/chestOpened/forgeUsed.

### Sound
- WebAudio oscillator beeps for move, pickup, door, fight, hurt, levelup, win, lose, stairs. Toggle on/off.

## Visual Style
- Dark theme (`#0e1117` bg, `#161b22` panels, `#2a313c` borders)
- 38px cells, 13×13 grid with 1px gap
- Each tile type has distinct CSS class (wall, floor, door with color subclasses, various function tiles)
- Player cell highlighted with blue glow and direction arrow
- Side panel: stats with HP/exp bars, key counters, forecast panel, event log, action buttons
- Modal overlay for shops, NPCs, battle confirm, forge, teleport, win/lose

## Map Design Guidelines
- 12 floors minimum, increasing difficulty
- Each floor border = `#`, dimensions exactly 13×13 (validated programmatically)
- Floor 0 is tutorial with slimes, keys, doors, potions, NPC
- Resource balance: total keys (cumulative across floors) ≥ total doors; shops provide gold sinks
- Final boss floor (F11) has: spring for full heal, gear items, NPC warning, boss monster
- Hidden walls (c) placed on ~2-3 floors for exploration surprise
- Unique terrain per floor: traps (F3), ghosts (F4), chest+forge (F5), ice+hidden walls (F6), green door (F7), teleport+forge (F8), dragon corridor (F9), dual shops (F10), boss arena (F11)
- All floors reachable from stairs (BFS connectivity validated)
- No character collision between monster codes and item/terrain codes
