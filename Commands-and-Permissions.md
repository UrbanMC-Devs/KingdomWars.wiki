# Commands
KingdomWars only has one command: `/townywar`. The command also has two aliases: `/twar` and `/twars`. However, there are various sub-commands.

## Basic Sub-Commands
| Sub-Command | Description | Permission |
| --- | --- | --- |
| `start [nation]` | Start a war with another nation. The nation must be non-neutral. | kingdomwars.start |
| `end` | End a war you started. Your nation must have started the war and must be winning to end it. | kingdomwars.end |
| `truce` | Declare a truce with the nation you're at war against. Your nation must either have not started the war or be losing to truce. | kingdomwars.truce |
| `status` | Toggle the war scoreboard on/off. Your nation must be at war. | kingdomwars.status |
| `wars` | View a list of all ongoing wars. | kingdomwars.wars |
| `leaderboard` | View a leaderboard of nations that have the most war wins/losses. | kingdomwars.leaderboard |
| `callallies`  | Call for allies in a war. Must be before the war starts during the preparation period. | kingdomwars.callallies |
| `joinwar` | Join an ally's war if they have called for allies. May only join during the preparation period. | kingdomwars.joinwar |
| `war [nation]` | View information about a nation at war! | kingdomwars.war |
| `archive` | Access the war archives to see past wars. | kingdomwars.archive |
| `archive [nation]` | View all wars that a specific nation has participated in. | kingdomwars.archive.nation |

## Admin Sub-Commands
| Sub-Command | Description | Permission |
| --- | --- | --- |
| `forcestart [nation] [nation]` | Force start a war between two nations. | kingdomwars.forcestart |
| `forceend [nation]` | Force-end a war between two nations. | kingdomwars.forceend |
| `reload` | Reload the plugin. | kingdomwars.reload |
| `save` | Save the plugin and its data. | kingdomwars.save |
| `warblocks` | View and modify the townblocks a nation has from fighting in wars. | kingdomwars.warblocks |
| `archive refresh [nation]` | Refresh the archive cache for a specific nation | kingdomwars.archive.refresh |
| `archive remove [id]` | Remove a specific war with the given ID from the archive. | kingdomwars.archive.remove |
| `ally [nation] [add/remove/call] [nation]` | Manage allies for a scheduled war. | kingdomwars.ally |

## Permission Groups
These are specific permissions that can be given to specific towny ranks.
* `kingdomwars.nationres`: This permission should be given to nation residents. Allows the player to toggle war scoreboard, see ongoing wars, and access the war archive.
* `kingdomwars.nationstaff`: This permission should be given to high-ranking nation members. The permission allows the player to start a war, end a war, call for allies, or join a war that requested allies. It also has all the permissions of `kingdomwars.nationres`.




