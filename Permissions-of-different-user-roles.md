# Consumer Roles
### Games Consumer
* -> Fetch the list of games
* -> Create Player
* -> Make the game playable for the player
#### Recommended Usage
##### As Machine User / Service Account
* = Can be used in lobby/website/web application/mobile apps, for fetching list of paginated games to be shown.
* = Can be used in microservice depending upon you application design.


### Register Player
* -> Create Player.
* -> Make the game playable for the player.

**This role is helpful when your application has list of games and their configuration from other mechanism and now you required to register and get token for the player to make the game play happen.**
#### Recommended Usage
##### As Machine User / Service Account
* = Can be used in lobby/website/web application/mobile apps, for registering new player.
* = Can be used in microservice depending upon you application design.

_This user is limited to player registration so, will not be able to fetch any game directly._