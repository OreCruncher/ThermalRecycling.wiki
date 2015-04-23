The configuration file can be found at `./minecraft/config/recycling.cfg`.  The comments in the file should explain what they do.

    logging {
        # Enables/disables logging of recipes to the Forge log during startup [default: true]
        B:"Enable Recipe Logging"=true
    }

    recycle {
    
        recipe {
    
            control {
                # Controls whether recycling items for diamonds is enabled [default: true]
                B:"Enable Diamond Recycling"=true
    
                # Controls whether recycling items for nether stars is enabled [default: true]
                B:"Enable Nether Star Recycling"=true

                # Amount of Rotten Flesh to use to create a piece of leather (0 to disable) [range: 0 ~ 64, default: 2]
                I:"Quantity Rotten Flesh to Leather"=2
            }
        }
    }
