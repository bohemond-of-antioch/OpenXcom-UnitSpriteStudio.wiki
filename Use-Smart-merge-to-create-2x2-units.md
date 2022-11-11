# What
Smart merge can be used with Drawing routines for 2x2 units to create XCom spritesheets from 'flat' sprites.
# How
## Prepare your sprites
Create the sprites for your 2x2 unit by cutting it up into 64x56 pixels and use the Battlescape palette.
If your unit uses a turret, you need to split that into a separate sprite.
You need to do this for all 8 directions.

*Make sure the image is in the correct Battlescape 8-bit palette, otherwise the Copy&Paste feature does not work at all.*
### Example file
![TankBase](https://user-images.githubusercontent.com/79767825/201439395-70da3c91-6b2b-4ca0-9fa4-c349ce6032f3.png)
## Prepare unit sprite studio
Go to File->New->Routine 2 Tank (Or another 2x2 Routine)
## Smart merge
1. Select the direction you are working on.
1. Copy the source sprite into clipboard in your image editing software. (This is the 64x56 image you created earlier.)
1. Go back to UnitSprite studio and paste it in. (Edit->Paste)

    
    ![BeforeSmartMerge](https://user-images.githubusercontent.com/79767825/201441370-f6985013-a627-4142-a527-5c601b9ce94a.png)
1. Smart merge (Edit->Smart merge)

    ![AfterSmartMerge](https://user-images.githubusercontent.com/79767825/201441383-b22affce-a3c0-44db-8447-9283ddc027b0.png)

Repeat for all 8 directions
### Turrets
If your unit uses a turret, you'll have to paste it in too, but **you must not use the Smart merge for the turret**.

The turret has its own layer named 'Turret'. Paste the image into that layer.
### Propulsion
Smart merge for propulsion is not supported yet.
# And then
Afterwards you can use UnitSprite studio to edit the 2x2 unit as you wish. You can use the Frame border and Smart layer features to help a lot with these kinds of units.
The spritesheet will be updated directly, hopefully without the need to go back to the original merged image again.

![HelpfulTools](https://user-images.githubusercontent.com/79767825/201441900-af9da5e3-e8f0-43bd-bc00-f0a43ffdfb93.png)
