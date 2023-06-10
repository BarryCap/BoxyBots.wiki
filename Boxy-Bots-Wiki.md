# Boxy Bots Wiki
Boxy Bots is a top-down fighting game with a minimalistic design.

## Gameplay
Each player can move their character in all 2D directions along a grid, one cell at a time.

When two players are in front of each other in side to side cells, they can punch each other.

### Attacks
There are two basic attacks: one punch to the left, and one punch to the right. They behave along the same axis as a character’s view and can be blocked by an opponent’s left or right arm defense.

In addition to the two basic attacks and the two defensive moves, each character is capable of two ***effects***, which are defined by the character choosing at the beginning of the game.

### Controls
Each player have four directional buttons (below in white), two attack button (in yellow), two defense buttons (in blue) and two effect buttons (in red).

_Two players setup on a keyboard:_

![keyboard-controls-x3](https://github.com/BarryCap/BoxyBots/assets/63713811/528fbc28-ebd2-4bc0-ac2c-debf5d23ae44)

_Two players setup with controllers:_

![controller-controls-x3](https://github.com/BarryCap/BoxyBots/assets/63713811/befaf580-dafa-4b93-8a27-c59cd477c094)
![controller-controls-x3](https://github.com/BarryCap/BoxyBots/assets/63713811/befaf580-dafa-4b93-8a27-c59cd477c094)

### Characters
Before beginning a fight, each player can chose between different characters, which are defined by their color, their ***effects*** and their ***abilities*** (not all characters have abilities).

#### Base (default character)
| Characteristic | Value          | Description |
| -------------- | -------------- | ----------- |
| Color          | #fff           | White       |

#### Ninja
| Characteristic | Value          | Duration | Refresh time | Damage | Description |
| -------------- | -------------- | -------- | ------------ | ------ | ----------- |
| Color          | #222           |          |              |        | Dark grey   |
| Effect 1       | shuriken throw | ~1s      | 1s           | 8      | Throws one shuriken when pressing the effect 1 key and an attack key at the same time |
| Effect 2       | smokescreen    | 12s      | 32s          | 0      | Fills the map with a dark grey smoke, the same color as the ninja |
| Ability 1      | nocturnal      |          |              |        | The character’s attacks deal 2 more damage in the shadows |

#### Sky
| Characteristic | Value      | Duration | Refresh time | Damage | Description |
| -------------- | ---------- | -------- | ------------ | ------ | ----------- |
| Color          | #8df       |          |              |        | Sky blue    |
| Effect 1       | wind blow  | 0.4s     | 8s           | 1      | Push the opponent 4 cells |
| Effect 2       | fly        | 8s       | 24s          | 0      | During the effect, the character flies and cannot be touched by any attacks |
| Ability 1      | water walk |          |              |        | Water does not have any effect on this character |