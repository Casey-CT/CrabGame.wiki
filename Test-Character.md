# Test Character Moveset
| Move ID | Move Name | Inputs | Wind-Up | Active | Recovery | Transition Window | Min Chain Recovery | Chained From | Cancelled From | Damage | On-Hit Recovery | Special Cost | Chargeable? | Full Charge | Max Charge |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | Left Jab | L | (10) 0.166 | (2) 0.033 | (12) 0.2 | (5) 0.083 | (6) 0.1 | Idle | - | 10 | (10) 0.166 | - | No | - | - 
| 2 | Right Slam | R | (25) 0.416 | (5) 0.083 | (20) 0.333 | (5) 0.083 | (15) 0.25 | Idle | - | 15 | (35) 0.583 | - | No | - | - 
| 3 | Second Left Jab | L | (10) 0.166 | (2) 0.033 | (12) 0.2 | (5) 0.083 | (6) 0.1 | Left Jab | - | 10 | (10) 0.166 | - | No | - | - |
| 4 | Second Right Slam | R | (25) 0.416 | (5) 0.083 | (20) 0.333 | (5) 0.083 | (15) 0.25 | Right Slam | - | 20 | (35) 0.583 | - | No | - | - |
| 5 | Right Haymaker | R | (15) 0.25 | (4) 0.066 | (35) 0.583 | (5) 0.083 | (0) 0 | Second Left Jab | - | 10 (Not Charged), 20 (Charged) | (45) 0.75 | - | Yes | (60) 1.0 | (180) 3.0 |
| 6 | Third Right Slam | R | (25) 0.416 | (5) 0.083 | (30) 0.5 | (5) 0.083 | (0) 0 | Second Right Slam | - | 20 | (35) 0.583 | - | No | - | - |
| 7 | Third Left Jab | L | (10) 0.166 | (2) 0.033 | (15) 0.25 | (5) 0.083 | (0) 0 | Second Left Jab | - | 15 | (10) 0.166 | - | No | - | - |
| 8 | Big Slam | L + R | (20) 0.333 | (5) 0.083 | (45) 0.75 | (5) 0.083 | (0) 0 | Idle, Second Right Slam | - | 15 (Not Charged), 30 (Charged) | (50) 0.833 | - | Yes | (120) 2.0 | (240) 4.0 |
| 9 | Left Dash | Left, Left | (5) 0.083 | (0) 0 | (30) 0.5 | (5) 0.083 | (0) 0 | Idle | - | 0 | (0) 0 | - | No | - | - |
| 10 | Right Dash | Right, Right | (5) 0.083 | (0) 0 | (30) 0.5 | (5) 0.083 | (0) 0 | Idle | - | 0 | (0) 0 | - | No | - | - |
| 11 | Back Dash | Back, Back | (5) 0.083 | (0) 0 | (30) 0.5 | (5) 0.083 | (0) 0 | Idle | - | 0 | (0) 0 | - | No | - | - |
| 12 | Fakeout Jab | L | (10) 0.166 | (2) 0.033 | (15) 0.25 | (5) 0.083 | (0) 0 | - | Right Haymaker (Charging, Charged) | 10 | (10) 0.166 | - | No | - | - |
| 13 | Power Boost | S | (0) 0 | (0) 0 | (5) 0.083 | (5) 0.083 | (0) 0 | Idle | - | 0 | (0) 0 | 100% | No | - | - |

The power boost special move increases the damage dealt by moves by a set amount, for a set duration. The special meter will not increase while this move is active.

| Combo | Moves | Inputs |
| -- | -- | -- |
| Triple Jab | Left Jab, Second Left Jab, Third Left Jab | L, L, L |
| Triple Slam | Right Slam, Second Right Slam, Third Right Slam | R, R, R |
| Double Jab, Haymaker | Left Jab, Second Left Jab, Right Haymaker | L, L, R |
| Haymaker Cancel | Left Jab, Second Left Jab, Right Haymaker, Fakeout Jab | L, L, R (Hold), L |
| Double Slam, Big Slam | Right Slam, Second Right Slam, Big Slam | R, R, L+R |