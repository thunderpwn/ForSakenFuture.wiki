

PlayerState - Should hold score, Name and such things wich are this players info. Playerstate doc

GameState - should keep track of stuff wich concerns all players on server

GameState is a subclass of GameStateBase that behaves like a multiplayer match-based game. It is tied to functionality in GameMode.

PlayerController - should be the one taking care of replicate stuff between client and server as it exist on both.

Playercharacter and HUD is Clientside only and will only affect this player
