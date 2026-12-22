---
layout: project
short_name: rally-legacy
name: Rally Legacy
client: Personal Project
category: personal
tagline: A roguelike rally sim set in the 1960s and 70s, built solo in Unreal Engine
technologies:
  - Unreal Engine 5
  - C++
  - Chaos Physics
  - Blueprint
  - MetaSounds
role: Solo Developer
team_size: Just me
duration: 2026 - Present
---

Rally Legacy is a PC rally game I'm building in my own time. You drive a fragile period car down narrow gravel roads with no driver aids, then try to keep the car, the crew and the budget alive until the end of the season.

It's still in development and planned for release on Steam.

### The Idea

I wanted the heavy, momentum driven handling of Rally Trophy and the physical damage of Viper Racing, inside a roguelike campaign. There are no restarts and no rewinds. Damage, worn tyres and lost time all carry forward, so every service stop is a choice about what you can afford to fix.

### Handling

The car runs on a custom tyre model written in C++ on top of Unreal's Chaos physics. It is based on the Pacejka "Magic Formula" and works out the forces at each wheel from slip, load and surface.

Suspension damage feeds into the same model. Springs, dampers and wishbones can bend or break at each corner, and that changes the numbers going into the physics. There is no scripted penalty, so a bent wishbone pulls the car to one side because of the geometry.

### Generated Stages

Stages are generated from a seed and a region, so the same seed always gives the same road. Corners, elevation, terrain and hazards are built up in order, and the co-driver's pace notes are generated from the finished road.

The co-drivers are characters too. Each one has their own way of calling the notes, so part of the game is learning how they talk.

### The Campaign

Between stages you choose how hard to push on the road to the next one, then spend the time you earned on repairs and tyres. Mechanics, sponsors, specialist parts and changing weather all feed into those decisions.

### Testing

The physics and campaign rules are covered by a suite of more than 900 automated tests that runs without opening the game. It lets me change something like the tyre model and know quickly if I have broken anything else.
