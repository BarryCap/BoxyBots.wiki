Before beginning a fight, each player can chose between different characters, which are defined by their color, their basic attacks’ damage, their ***effects*** and their ***abilities*** (not all characters have abilities). Every character has 64 health points.

#### Bot
| Characteristic | Value          | Damage | Description |
| -------------- | -------------- | ------ | ----------- |
| Color          | #fff           |        | ![](https://github.com/BarryCap/BoxyBots/assets/63713811/e1c1fb7b-89ec-4f8a-86a6-63d1f49ebb3b) white       |
| Basic attacks  |                | 4      | Left and right punches |

#### Ninja
| Characteristic | Value          | Duration | Refresh time | Damage | Description |
| -------------- | -------------- | -------- | ------------ | ------ | ----------- |
| Color          | #222           |          |              |        | ![](https://github.com/BarryCap/BoxyBots/assets/63713811/0a983880-4d14-4f14-842e-ec40e65619e9) dark grey |
| Basic attack   |                |          |              | 3      | Left and right punches |
| Effect 1       | shuriken throw | instant<sup>1</sup> | 1s | 8     | Throws one shuriken when pressing the effect 1 key and an attack key at the same time |
| Effect 2       | smokescreen    | 12s      | 32s          | 0      | Fills the map with a dark grey smoke, the same color as the ninja |
| Ability 1      | nocturnal      |          |              |        | The character’s attacks deal 2 more damage in the shadows |

#### Sky
| Characteristic | Value      | Duration | Refresh time | Damage | Description |
| -------------- | ---------- | -------- | ------------ | ------ | ----------- |
| Color          | #8df       |          |              |        | ![](https://github.com/BarryCap/BoxyBots/assets/63713811/d419b5d4-46c1-41e3-8270-6d0f1cd9e875) sky blue |
| Basic attack   |            |          |              | 4      | Left and right punches |
| Effect 1       | wind blow  | instant<sup>1</sup> | 8s | 1     | Push the opponent 4 cells |
| Effect 2       | fly        | 8s       | 24s          | 0      | During the effect, the character flies and cannot be touched by any attacks |
| Ability 1      | water walk |          |              |        | Water does not have any effect on this character |

#### Flame
| Characteristic | Value      | Duration | Refresh time | Damage | Description |
| -------------- | ---------- | -------- | ------------ | ------ | ----------- |
| Color          | #f00       |          |              |        | ![](https://github.com/BarryCap/BoxyBots/assets/63713811/21f1a4df-c19d-45e6-b4bf-bc506c818aba) red |
| Basic attack   |            |          |              | 4      | Left and right punches |
| Effect 1       | fireball   | 10s      | 15s          | 4 on impact and gives fire<sup>2</sup> | Throws a fireball that sets the opponent on fire |
| Effect 2       | flame      | 6s       | 35s          | 6/s in the flame and gives fire<sup>2</sup> | Throws a big flame in the two cells in front of the character |
| Ability 1      | fire resistance |     |              |        | Fire damages on this character are reduced by 50% and the character cannot be set on fire<sup>2</sup> |
| Ability 2      | fear of water   |     |              |        | When the character stand on water it is dealt 1 damage per second |

###### <sup>1</sup>Activated instantaneously, but can take some time to reach the opponent.
###### <sup>2</sup>When on fire, a character is dealt 2 damage per second during 8 second. Can be canceled by walking into water.
