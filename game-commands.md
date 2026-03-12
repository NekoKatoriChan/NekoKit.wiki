
#### gameloop - the main game loop!

```
gameloop start
  clear
  writeln "still playing..."
  writeln "Ctrl+C to quit!"
read -p "also, type 'quit' to exit: " input
  if input == "quit"{
    susu
    }
    else{
    susu
    }
gameloop end
```

runs forever until you stop it! perfect for games that keep going and going like an energetic kitten~

#### clear - clear the screen

```
clear
```

makes everything disappear! *poof!* 

#### border - draw pretty boxes

```
border simple
border double  
border thick
```

draws ascii art borders! makes your game look all professional-like:
- `simple`: `┌─┐` style (clean and minimal)
- `double`: `╔═╗` style (fancy double lines!)
- `thick`: `▓▓▓` style (EXTRA THICC)

#### dialog - character speech

```
dialog "the cat says: meow meow!"
dialog "hero: i must save the kingdom!"
```

adds `>>>` before text to make it look like important dialog. very dramatic! 🎭

#### prompt - visual input prompt

```
prompt "choose your destiny: "
```

shows ` > ` before the text. makes choices feel official~

#### menu - quick menu display

```
menu options
```

displays a simple numbered menu:
```
[1] Option 1
[2] Option 2  
[3] Option 3
```

(note: you still need to handle the input yourself! this just shows the pretty menu)

### stats and game values 📊

#### stat - display a stat nicely

```
stat "health" $playerHP
stat level $currentLevel
```

formats and prints stats like: `health: 100` or `level: 5`

works with quoted or unquoted names!

#### score - add to score (with auto-declaration!)

```
score points 10
score points 5
```

first time creates the variable, after that it adds to it. smart kitty! 

#### level - set level value

```
level playerLevel 1
level playerLevel 5
```

similar to score but uses `=` instead of `+=` for setting exact values~

#### damage - subtract from health

```
damage playerHP 10
damage bossHP $attackPower
```

reduces a value. ouch! 

#### heal - restore health  

```
heal playerHP 25
heal playerHP $potionPower
```

adds back health! nom nom healing herbs~ 

#### reset - set to zero

```
reset score
```

back to nothing! fresh start like a new day~

### inventory system 

#### inventory add - put item in inventory

```
inventory bag add "sword"
inventory bag add $foundItem
```

adds items to your collection!

#### inventory remove - take item out

```
inventory bag remove "sword"
```

removes items.

### random numbers 🎲

```
random roll 6
random damage 20
```

generates random number from 0 to (max-1). perfect for dice rolls and critical hits!

requires the number to be a max value, so `random roll 6` gives you 0-5 (like a d6!)

### file operations 

#### load - read file contents

```
load ~/saveGame.txt
load config.ini
```

reads file into a variable named after the file (without extension). 

`load saveGame.txt` creates variable `saveGame` with file contents!

#### save - write to file  

```
save gameData ~/saveGame.txt
save config settings.ini
```

writes variable contents to a file. persistence!

#### saveall/loadall

```
saveall ~/fish.json
loadall ~/fish.json
```

BULK load! the cat do it for you, hooman! only with json


### control flow 🔀

#### if/else - decisions decisions

```
if playerHP <= 0 {
  writeln "game over nya..."
  susu
}

if hasKey == true {
  writeln "door unlocked!"
} else {
  writeln "you need a key!"
}
```

standard if/else blocks! just like go but triggered by our silly syntax~

#### susu - exit program

```
susu
```
ends everything! time for a nap~ 😴 (required for most scenario)

#### run - execute command
```
run echo hello!
```

no quote required, the nerd cat already did that for yu, lazy hooman 😹
