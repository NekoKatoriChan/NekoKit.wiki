
### calling yur frwend 

```
gameloop start
    read -p "Tap 1 to start" aha
    
    if aha == "1" {
        call Game1    
    }                 
                      
                      
gameloop end

Game1 start
    dialog "Game1!"
    give health=100
Game1 end
```

call for other blok, silly! it will return to gameloop when it's called!
yu can move to callonce if yu want once!