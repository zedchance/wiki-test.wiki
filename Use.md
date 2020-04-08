Each command starts with `!blue` or `!b`. Summon a list of the bots commands by typing `!blue help`.  
* `!blue help [command]` to see how to use the command  
* `!blue help [Category]` to see a description of the category  

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/help_light.png" width="500">

# Commands

* [Help](#help)
  * [Example usage](#example-usage)
* [Levels](#levels)
  * [**`lvl`**](#lvl)
    * [Example usage](#example-usage-1)
  * [**`combat`**](#combat)
    * [Syntax](#syntax)
  * [**`kc`**](#kc)
    * [Syntax](#syntax-1)
    * [Example usage](#example-usage-2)
  * [**`99s`**](#99s)
    * [Syntax](#syntax-2)
    * [Example usage](#example-usage-3)
  * [**`xp`**](#xp)
    * [Syntax](#syntax-3)
    * [Example usage](#example-usage-4)
* [Scores](#scores)
  * [**`bounty`**](#bounty)
    * [Syntax](#syntax-4)
  * [**`lms`**](#lms)
    * [Syntax](#syntax-5)
  * [**`clues`**](#clues)
    * [Syntax](#syntax-6)
    * [Example usage](#example-usage-5)
* [Calculators](#calculators)
  * [**`tasks`**](#tasks)
    * [Syntax](#syntax-7)
    * [Example usage](#example-usage-6)
  * [**`wines`**](#wines)
    * [Syntax](#syntax-8)
    * [Example usage](#example-usage-7)
  * [**`zeah`**](#zeah)
    * [Syntax](#syntax-9)
    * [Example usage](#example-usage-8)
  * [**`rooftop`**](#rooftop)
    * [Syntax](#syntax-10)
    * [Example usage](#example-usage-9)
* [Links](#links)
  * [**`hiscore`**](#hiscore)
    * [Syntax](#syntax-11)
    * [Example usage](#example-usage-10)
  * [**`wiki`**](#wiki)
    * [Syntax](#syntax-12)
    * [Example usage](#example-usage-11)
  * [**`price`**](#price)
    * [Syntax](#syntax-13)
    * [Example usage](#example-usage-12)
  * [**`rsbuddy`**](#rsbuddy)
    * [Syntax](#syntax-14)
    * [Example usage](#example-usage-13)
* [Other commands](#other-commands)

## Help
**`!b help`. The help command shows a list of all available commands.** 

You can call `!b help` with a command name after to show information on how to use each command. The important information from this command is the syntax of other commands. This also shows any alias a command might have. You can choose any name inside square brackets `[]`, and must add options in angle brackets `<>`. (The asterisk `*` indicates that you can have multiples words for the parameter. This is only shown on username to handle usernames with spaces.)  

### Example usage

```
!b help attack
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/help_att_light.png" width="350">

```
!b help tasks
```

<img src="" width="">

## Levels

Use `!b help levels` to see all level commands

Category | Command | Description
--- | --- | ---
Levels | [`lvl`](#lvl) | shows all available level lookup commands
| | [`combat`](#combat) | shows combat level
| | [`kc`](#kc) | shows boss kill counts
| | [`99s`](#99s) | shows level 99s
| | [`xp`](#xp) | shows weekly activity

---

### **`lvl`**

The `lvl` command shows all the level related commands. This is simply a helper command to keep the main help menu from getting too cluttered. The usage shows how to call any of these command names.  

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/lvl_light.png" width="400">

#### Example usage

After you find the right level you want to look up, you can call the command like so:

```
!b attack bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/att_command_light.png" width="250">

```
!b total zezima
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/total_zezima_light.png" width="250">

---

### **`combat`**

The `combat` command retrieves hiscore data for a user then calculates their combat level.

#### Syntax

`!b [combat|cmb] <*username>`

---

### **`kc`**

The `kc` command retrieves hiscore data and shows all boss kill counts.

#### Syntax

`!b [kc|killcount|boss] <*username>`

#### Example usage

```
!b kc bluetrane`
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/kc_light.png" width="480">

---

### **`99s`**

The `99s` command retrieves hiscore data and displays all of a user's level 99s (and their respective XP).

#### Syntax

`!b [99s|99|max] <*username>`

#### Example usage

```
!b 99s bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/99s_light.png" width="200">

---

### **`xp`**

The `xp` command shows weekly activity for a user. This command retrieves both hiscore data and XP tracking data from Crystal Math Labs to display weekly activity. This includes overall level/XP gain, top 5 skills trained, and recent boss kills.

#### Syntax

`!b [xp|tracker|gains] <*username>`

#### Example usage

```
!b xp bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/xp_light.png" width="430">

> This pulls data from [Crystal Math Labs](https://crystalmathlabs.com).

---

## Scores
`!b help scores` shows a list of the commands available  

Category | Command | Description
--- | --- | ---
Scores | [`bounty`](#bounty) | shows bounty hunter score and rank
| | [`lms`](#lms) | shows LMS scores and rank
| | [`clues`](#clues) | shows clue scrolls for a user

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/scores_light.png" width="350">

---

### **`bounty`**

The `bounty` command retrieves hiscore data for a user and displays Bounty Hunter scores and rank.

#### Syntax

`!b [bounty|bh] <*username>`

---

### **`lms`**

The `lms` command retrieves hiscore data for a user and displays Last Man Standing score and rank.

#### Syntax

`!b lms <*username>`

---

### **`clues`**

The `clues` command retrieves hiscore data for a user and displays clue scrolls.

#### Syntax

`!b [clues|clue|scrolls] <*username>`

#### Example usage

```
!b clues bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/clues_light.png" width="450">

---

## Calculators
`!b help calculators` can be used to see all available calculators with short descriptions.

Category | Command | Description
--- | --- | ---
Calculators | [`tasks`](#tasks) | Calculates estimated slayer tasks remaining
| | [`wines`](#wines) | Calculates wines needed to level 99
| | [`zeah`](#zeah) | Blood and Soul runecrafting calculator
| | [`rooftop`](#rooftop) | Rooftop agility course calculator

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/calculators_light.png" width="400">

---

### **`tasks`**

The `tasks` command shows rough Slayer calculations based on your current Slayer XP and tasks completed.

#### Syntax

`!b [tasks|task] <num_of_tasks> <*username>`

#### Example usage

```
!b tasks call
```

_screenshot_

---

### **`wines`**

The `wines` command retrieves hiscore data for a user and displays relevent information to reach 99 cooking using the wine making method.

#### Syntax

`!b [wines|wine] <*username>`

#### Example usage

```
!b wines zezima
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/wines_light.png" width="320">

---

### **`zeah`**

The `zeah` command retrieves hiscore data for a user and displays relevent Zeah runcrafting data. This includes both Blood and Soul rune information, depending on the level of the user.

#### Syntax

`!b [zeah|bloods|blood|souls|soul] <*username>`

#### Example usage

```
!b zeah call
```

_screenshot_

---

### **`rooftop`**

The `rooftop` command retrieves hiscore data for a user and displays rooftop agility course information. This includes laps until next level, and laps to next course. If the user is above level 90 then it shows laps until level 99.

#### Syntax

`!b rooftop <*username>`

#### Example usage

```
!b rooftop bluetrane
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/rooftop_light.png" width="450">

---

## Links
The bot can return useful URLs for an easy way to share/lookup a link. `!b help links` shows a list of available commands.  

Category | Command | Description
--- | --- | ---
Links | [`hiscore`](#hiscore) | Links to hisore page for a user
| | [`wiki`](#wiki) | Links to wiki page for a search
| | [`price`](#price) | Responds with information about an item from the Grand Exchange 
| | [`rsbuddy`](#rsbuddy) | Links to the RSBuddy page of a search

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/links_light.png" width="550">

---

### **`hiscore`**

The `hiscore` command simply returns a URL to the user's hiscore page. This is a helper command to easily send a link to a users hiscore.

#### Syntax

`!b [hiscore|hiscores|-h] <*username>`

#### Example usage

```
!b hiscore bluetrane
```

This returns:

```
https://secure.runescape.com/m=hiscore_oldschool/hiscorepersonal.ws?user1=bluetrane
```

---

### **`wiki`**

The `wiki` command returns a short description of an item along with an image if available and a URL to the page. 

#### Syntax

`!b [wiki|-w] <*search_description>`

#### Example usage

```
!b wiki call
```

_screenshot_

---

### **`price`**

The `price` command retrieves information from the Grand Exchange website

#### Syntax

`!b [price|-g|ge] <*search_description>`

#### Example usage

```
!b price trident
```

<img src="https://github.com/zedchance/wiki-test/raw/master/screenshots/ge_light_graph.png" width="500">

---

### **`rsbuddy`**

The `rsbuddy` command returns a URL to the RSBuddy page for an item.

#### Syntax

`!b [rsbuddy|-rsb] <*search_description>`

#### Example usage

```
!b rsbuddy call
```

_screenshot_

---

## Other commands

Command | Description
--- | ---
`version` | shows the current version of the bot  
`bug` | links to the [issue/bug](https://github.com/zedchance/blues_bot.py/issues) page