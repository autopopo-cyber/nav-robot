# Nav Robot

Robot dog obstacle avoidance navigation — simulation to real.

## Structure
- `interfaces/` — SIM interface, ObstacleDetector, Nav2 adapter
- `controllers/` — VelocityController, emergency stop
- `tests/` — Integration tests, unit tests
- `gazebo/` — Gazebo simulation worlds and launch files

## Fleet
| Layer | Task | Agent |
|-------|------|-------|
| R1 | SIM interface | #104 |
| R2 | ObstacleDetector | #102 |
| R3 | Nav2 adapter | #103 |
| R4 | VelocityController | #101 |
| R5 | Gazebo verification | #105 |
| R6 | Integration tests | #106 |

Part of the [Agent Kit](https://github.com/autopopo-cyber/agent-kit) + [Fleet MC](https://github.com/autopopo-cyber/fleet-mc) ecosystem.
