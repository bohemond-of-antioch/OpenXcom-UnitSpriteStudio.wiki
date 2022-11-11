# What
Smart merge can be used with Drawing routines for 2x2 units to create XCom spritesheets from 'flat' sprites.
# How
## Prepare your sprites
Create the sprites for your 2x2 unit by cutting it up into 64x56 pixels and use the Battlescape palette.
If your unit uses a turret, you need to split that into a separate sprite.
You need to do this for all 8 directions.
### Example file
![TankBase](https://user-images.githubusercontent.com/79767825/201439395-70da3c91-6b2b-4ca0-9fa4-c349ce6032f3.png)
## Prepare unit sprite studio
Go to File->New->Routine 2 Tank (Or another 2x2 Routine)
## Smart merge
1. Select the direction you are working on.
1. Copy the source sprite into clipboard in your image editing software. (This is the 64x56 image you created earlier.)
1. Go back to UnitSprite studio and paste it in. (Edit->Paste)
1. Smart merge (Edit->Smart merge)

Repeat for all 8 directions
### Turrets
If your unit uses a turret, you'll have to paste it in too, but **you must not use the Smart merge for the turret**.

The turret has its own layer named 'Turret'. Paste the image into that layer.