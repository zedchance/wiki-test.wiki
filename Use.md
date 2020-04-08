Each command starts with `!blue` or `!b`. Summon a list of the bots commands by typing `!blue help`.  
* `!blue help [command]` to see how to use the command  
* `!blue help [Category]` to see a description of the category  

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/help_light.png" width="500">

# Commands

* [Commands](#commands)
  * [Help](#help)
  * [Levels](#levels)
  * [Scores](#scores)
  * [Calculators](#calculators)
  * [Links](#links)
  * [Other commands](#other-commands)

## Help
`!b help`. The help command shows a list of all available commands. 

You can call `!b help` with a command name after to show information on how to use each command.  

### Example usage

```
!b help attack
```
<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/help_att_light.png" width="350">

## Levels

Use `!b help levels` to see all level commands

Category | Command | Description
--- | --- | ---
Levels | `lvl` | shows all available level lookup commands
| | `combat` | shows combat level
| | `kc` | shows boss kill counts
| | `99s` | shows level 99s
| | `xp` | shows weekly activity

`!b lvl` shows all the available commands.  

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/lvl_light.png" width="400">

### Example usage

```
!b attack bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/att_command_light.png" width="250">

```
!b total zezima
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/total_zezima_light.png" width="250">

```
!b kc bluetrane`
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/kc_light.png" width="480">

```
!b 99s bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/99s_light.png" width="200">

```
!b xp bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/xp_light.png" width="430">  
> This pulls data from [Crystal Math Labs](https://crystalmathlabs.com).

## Scores
`!b help scores` shows a list of the commands available  

Category | Command | Description
--- | --- | ---
Scores | `bounty` | shows bounty hunter score and rank
| | `lms` | shows LMS scores and rank
| | `clues` | shows clue scrolls for a user

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/scores_light.png" width="350">

### Example usage

```
!b clues bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/clues_light.png" width="450">

## Calculators
`!b help calculators` can be used to see all available calculators with short descriptions.

Category | Command | Description
--- | --- | ---
Calculators | `tasks` | Calculates estimated slayer tasks remaining
| | `wines` | Calculates wines needed to level 99
| | `zeah` | Blood and Soul runecrafting calculator
| | `rooftop` | Rooftop agility course calculator

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/calculators_light.png" width="400">

### Example usage

```
!b wines zezima
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/wines_light.png" width="320">

```
!b rooftop bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/rooftop_light.png" width="450">

## Links
The bot can return useful URLs for an easy way to share/lookup a link. `!b help links` shows a list of available commands.  

Category | Command | Description
--- | --- | ---
Links | `hiscore` | Links to hisore page for a user
| | `wiki` | Links to wiki page for a search
| | `price` | Responds with information about an item from the Grand Exchange 
| | `rsbuddy` | Links to the RSBuddy page of a search

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/links_light.png" width="550">

### Example usage

```
!b price trident
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/ge_light_graph.png" width="500">

```
!b wiki rune plate
```

Returns:
```
https://oldschool.runescape.wiki/?search=rune+plate
```

## Other commands

Command | Description
--- | ---
`version` | shows the current version of the bot  
`bug` | links to the [issue/bug](https://github.com/zedchance/blues_bot.py/issues) page