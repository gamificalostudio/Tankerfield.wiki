# Index
* [Introduction](#Introduction)
* [Game Pillars](#Game-Pillars)
* [Game Flow](#Game-Flow)
* [Narrative Structure](#Narrative-Structure)
* [Gameplay](#Gameplay)
* [Map Basic Scheme](#Map-Basic-Scheme)
* [Target](#Target)
* [Main Competitors](#Main-Competitors)

## Introduction

Tankerfield is a cooperative survival action tank game where the players will have to face rounds of enemies and stay alive all they can.  The players will have to create a strategy and cooperate in order to survive every round and achieve the highest scores.

## Game Pillars 

* **Cooperative**: The game must be remembered by this aspect of the game. It will be a main focus of the gameplay and will complete the experience of the players by giving them lots of cooperating aspects. The game mechanics will make the players interact between them so the only way to get to a high number of rounds will be by communicating and making strategies between the players.

* **Responsive controls**: The controls of the game must be smooth and very responsive. The player will feel in control all the time and the system must provide an skill-based experiencie.

* **Party Ambient**: The atmosphere of the game must give the sensation of a funny space to the players through the music, mechanics and looking of the game. Although the game should provide a challenge, the fun aspect of the game will come from the cooperative aspect and the sense of humor of the game. The players will feel powerfull as the main sensation in our game, but in specific moments the challenge have to make a great jump to make the players cooperate in order to survive, giving some tension moment that retrofeed the party ambient.

The atmosphere of the game must be engaging with the players. All the music, graphics and gameplay will enforce the same emotions to the player to produce a memorable experiencie. The main emotion to enforce will be this same game pillar: tension. Although when the player completes a big enough challenge, the player will feel powerfull. The Game Flow must be a main focus for the game, so the tension accumulated compensates by feeling powerfull in specific moments.

* **Accessible**: Game is easy to learn, but still mantains a lot of depth so that the players can progressively get better at the game and master all its different aspects.

## Game Flow
<p align="center">
  <img src="https://github.com/gamificalostudio/Tankerfield/blob/master/docs/GDD%20Images/Game%20Flow.png?raw=true">
</p>

## Narrative Structure
### Plot
This story begins after the Soviet Union emerged victorious from the Third World War thanks to its military power. Yuri, who was believed to be dead, returns with Einstein's Chronosphere under his power and declares war on the Soviet Union. Then Yuri shows the power he has and begins to bring Tesla Troopers from the past, to win the war. What Yuri did not know was that the machine was damaged and it becomes unstable and uncontrollable, causing it to bring things from other timelines or making big jumps in time. To counterattack Yuri, the Soviet Union recruited the best tanker drivers to defend themselves from this devastating attack that Yuri is carrying out.

### In Game explanation
The time machine that Yuri have in control will spawn lots of Tesla Troopers to fight for him and then, it overloads and does not work again for a while. In game, this represent a round. Every round, Yuri will refine his machine a little more, so he'll be able to transport more enemies every time, like the Brutes. After a several overloads, the machine fails and go to another timelines or travels a lot to the past, resulting in bringing T-Rexs, the strongest enemies in the game.

## Gameplay
### Mechanics 

* **Shooting**: The most basic mechanic of our game, the player controls a tank so they have to move and shoot with it in order to survive. There are two types of shots, the main one, that is stronger and have a limited quantity of ammunition. The player doesn't start with any main shot and must get it in the *Reward Zones*. The player can only have one ability at the same time. The recharge is automatic when the player have no ammo left on the primary magazine, but he can also recharge by clicking Y on the controller. If the player clicks Y, the tank can't shoot during the same time as the automatic recharge. Recharging will take always 2 seconds.
The secondary shot is weaker and have infinite ammo. The player starts with it.

* **Crushing**: As a tank, when in full speed the player will be able to crush basic enemies and hit Brutes hard. Every time the tank hit an enemy, it slows down, so if the player is not carefull is going to find himself stopped and with enemies all around. When hit a Tesla Trooper, the tank will take a reduction of 20% in his speed. If it hits a Brute, the reduction will be of 60%, and if it hits the T-Rex, will be reduced to 0. With the exception of a speed boost, the damage will boost within the same ratio.

* **Reward Zones**: They are limited areas that appear on the map and give the player a reward when they complete a certain challenge.
The different challenges that this zones can offer are:
  * Kill 15 enemies inside the area.
  * Keep yourself inside the area for 1 minute straight.
  * Defeat the boss inside the area.

<p align="center">
  <img src="https://github.com/gamificalostudio/Tankerfield/blob/master/docs/GDD%20Images/Reward%20Zones%20Exemple.png?raw=true">
</p>

The rewards are random ranging from simple ammo for the weapons to new wepons or upgrades.
If one of the players that complete the Reward Zone don't have an ability, the reward will always be one.
Every Reward Zone can oly be completed once per round.

* **Rounds**: The game is a survival, so the game is going to be based on rounds, everyone more difficult than the previous one. As the player advance, the number of enemies will increase and stronger ones will appear. A round only ends when all the enemies are killed.

| Rounds | Gamemode | Tesla Troopers per Round| Brutes per Round | T-Rex |
|:-:|:-:|:-:|:-:|:-:|
| 1-5| Singleplayer| 10+(Round-1) * 3| (Round-2)| In Round 5: 1|
| 1-5| Cooperative| 10+(Round-1) * 3 * 4| (Round-1)*2 | In Round 5: 2 |
| 6-∞ | Singleplayer| Round * 5+Round * 2| Round | Every 5 rounds |
| 6-∞ | Coopertative| (Round * 4 + Round * 2) * 4  | Round*2 | Every 5 rounds: 4 |

* **Revive**: When a player dies, they will remain *fallen* until the round ends or another player revives them. To revive someone the player will have to hold a button during 5 seconds and they will not be able to move or shoot, so they will be exposed to enemy attacks. If the player stops pressing the button and the revive time isn't finished yet, it will reestart to 0. If a player is *fallen*, they won't be able to move or shoot. Once a player is *fallen*, will lose all the abilities and items in his possession and they fall to the ground and they'll last there for 30 seconds, but will keep the level of upgrades in his future weapons. 

### Movement
The movement of the tank will be responsive. It will start to move as soon as the joystick is dragged to a direction. It will feature a small degree of acceleration to make it feel more real. However, it won't be enought to push the tank when the player wants to stop or turn around.

### Controls
<p align="center">
  <img src="https://github.com/gamificalostudio/Tankerfield/blob/master/docs/GDD%20Images/Controls.png?raw=true">
</p>

### Camera
The camera of our game will be isometric and will keep some distance to the player, similar to the image. When the player moves, the camera will follow keeping itself behind to simulate a velocity sensation. In addition, when the player aims in any direction, the camera will make a little offset in that direction, in the same way as the movement. So if the player moves and aims in the same direction, the player will keep itself in the center of the screen.

<p align="center">
  <img src="https://media.moddb.com/images/downloads/1/15/14025/roachs_mammoth_tanks_144.png">
</p>

In cooperative, the camera will split on 4 and each one will take a corner, as in the image:
<p align="center">
  <img src="https://raw.githubusercontent.com/gamificalostudio/Tankerfield/master/docs/ui_document/HUD.jpg">
</p>

### Game Modes
The game will have two different gamemodes:
* **Singleplayer**
* **4 players local cooperrative**: The objective and the core gameplay will remain the same, but enemies and drop rates are adjusted.

### Weapons
Weapons are abilities which change the player's main shot.
They can be obtained from reward zones or bosses. If the player gets a weapon they already have, their weapon gets an upgraded.
The different abilities will be:
  * **Doble Missile Shot**: Shoots 2 missiles that explote in contact with something. Recharge works like a 2 barrel shotgun, having to recharge each time the player shoots. When upgraded, the explosion covers more ground.  
  * **Laser Shot**: This shot is fast and go throught 10 enemies. It does not have to recharge. Every time the player upgrades this shot, the laser can go thought 10 enemies more.
  * **Charged Shot**: This type of shot consist 3 phases, an the player achieves every phase by mantaining the shot button, it takes 3 seconds to complete a phase. When a face if achieved, it consumes one bullet more, so if the player shoots when fully charged, it will consume 3 bullets. The 3 phases are:
    * The first one: its a weak shot, similar to a pistol one. Don't go thought enemies. Consumes 1 bullet and can be shot immediately.
    * The second one: stronger shot, don't go thought enemies but have some area damage, similar to a wave, so it affects enemies in the first line. Consumes 2 bullets and can be shot after 3 seconds mantaining the shot button.
    * The fully charged: strongest shot: it consumes 3 bullets and requires 6 seconds to charge. It shoots a wave that go thought enemies and do massive damage.
  * **Spectral Shot**: This ability shoots a toxic cloud that don't damage any enemy. If the player hits a basic enemy with it, the enemy become poisoned and die inevitably in 5 seconds. If it hits a Brute, the posion will reduce Brute's life to a half. T-Rex is immune to this weapon.
  * **Healing Shot**: Very weak shot. If a player hits an ally, the ally heals 10% of his healt. When upgrade, it deals double damage and heals the double. If max upgraded, it dels three times more damage and heals 30% of the ally health.
  * **Rear Shot**: The base shot shoots one bullet for the front and one for the back. When upgraded, it shoots 3 bullets to the front and three to the back. If max upgrade, shoots five to the front and five to the back. Each multiple shot only consumes one bullet.
  * **Flamethrower**: Throws a flame with short range but great damage. Basically a fire shotgun. It leaves the enemies burning for 5 seconds. Every upgrade makes the ranger larger by 2 meters. It consumes 1 unit of ammo every 100 miliseconds.


| Shot Type  | Damage| Ammunition| Range(meters) | Recharge Type | Time Between Shots(seconds)
|:-:|:-:|:-:|:-:|:-:|:-:|
| Doble Missile | 200 each |  2/12 | Until hits something| Each time you shoot  | - |
| Laser  | 75 |  25 | Until hits something | - | 0.5 |
| Charged Shot 1| 50 | 3/30| Until hits something | When Primary Magazine empty | 1 |
| Charged Shot 2| 100| 3/30| Until hits something | When Primary Magazine empty | 1 |
| Charged Shot Max| 250 | 3/30| Until hits something | When Primary Magazine empty  | 1 |
| Spectral | 0 | 1/19 | 10 | Each time you shoot | - |
| Healing Shot | 10*upgrade | 20/100 | Until hits something | When Primary Magazine empty | 0.5 |
| Rear Shot | 100 | 30/100 | Until hits something |When Primary Magazine empty | 0.75 |
| Flamethrower | 200 | 300 | 1+2*Upgrade | - | - |
| Secondary Shoot | 25 | 20/∞ | Until hits something | When Primary Magazine empty | 0.75 |

### Items

Items are objects that have specific effects that only last some seconds. It's an active hability and the player will have to decide when to use it. It only effects the player casting the item, if it's not especified the other way. If the player picks an item and already have one, they exchange, so the player keeps the new one and throw the other to the ground. Once a player picks up an item, they have to wait one second to pick another item. Types of items:
  * In Singleplayer:
    * **Happy Hour**: 10 seconds of infinite ammunition.
    * **Blue Speed**: 20 seconds double speed.
    * **Refined Shot**: 10 seconds double damage.
    * **Implosion**: All basic enemies inside 5 meters of radius from the player die.
    * **Health Bag**: Heal the player to full live.
    * **Second Madness**: Automatically shoots the secondary shot of the player for 15 seconds with no reloding and with time between shots of 0.2 seconds.
    * **Should not Pass**: Creates a barrier that blocks 5 meters in the direction perpendicular the player is looking to. This barrier has 2000 health and damage can be dealt only by enemies. Bullets don't go through the barrier.

  * In Cooperative: 
They will work in areas to encourage players cooperation.
    * **Happy Hour**: 10 seconds of infinite ammunition, any ally in a 5 meters radius will have the same effect.
    * **Blue Speed**: 20 seconds double speed. The player with the boost will leave behind a trail. If any ally goes through they will have the same double speed while the maintain themselves in the trail.
    * **Refined Shot**: 10 seconds double damage. The player with this boost will automatically create a screen of 3 meters in each side of the tank, if any ally shot goes through that screen, it will make 150% of the damage.
    * **Implosion**: All basic enemies inside 5 meters of radius from the player die. If an ally is in the same radius, they will receive a _burning_ state. In this state, the will apply the same burning effect to the enemies as the [[Flamethrower Weapon|Game-Design-Document#weapons]].
    * **Health Bag**: Heal the player to full live.
    * **Have Mercy**: Heal all 50% of the total live to the players in a 5x5 area around the player that active the item. 
    * **Instant Help**: Teleports the player to an aimed ally. 
    * **Second Madness**: Automatically shoots the secondary shot of the player for 15 seconds with no reloding and with time between shots of 0.2 seconds. If the player shoots an ally with this boost, the ally will heal 5 units.
    * **Should not Pass**: Creates a barrier that blocks 5 meters in the direction perpendicular the player is looking to. This barrier has 2000 health and damage can be dealt only by enemies. Bullets don't go through the barrier. 

### Game Rewards
This are the types of rewards that the player receives by killing enemies, bosses and completing Reward Zones, or even completing rounds. The majority of them are just random drops that spawn in little occasions.
* **Ammunition (ammo)**: Player's main shot ammunition restores to max. In cooperative, they can be drop of completing Reward Zones, ranging between 1-3 drops of basic units or 1 drop of max ammo for all players.
* [[Weapons|Game-Design-Document#weapons]]
* [[Items|Game-Design-Document#items]]


|   | Ammo  | Items | Weapons| 
|:-:|:-:|:-:|:-:|
| Basic Enemies  | 2% |  1%  | 0%  |
| Reward Zones  | 10% x1 max ammo; individual ammo: 3% x1, 3% x2, 4% x3 | x2 10%; x3 15%; x4 5% | 50% (5% x2)  |
| Completing rounds  | 0% | 25% |  0% |
| Bosses | 0% | 10% x1; 25% x2 | 25%  | 

### Player Stats
| Life | Speed (units/s)| Main Damage | Secondary Damage | Crushing Damage|
|:-:|:-:|:-:|:-:|:-:|
| 1000| 1'5 | Weapon Damage*Active Modifications | Secondary Weapon Damage*Active Modifications | 500 at 100% speed, keeping the relation until 50% speed, that would make 100 damage. Bellow that, the vehicle only stops and does no crushing damage |

When the player haven't been damaged in 30 seconds, he will slowly heal himself. The ratio will be 10 healt units per second (10hu/s).

### Enemies

* **Tesla trooper**: The basic enemy of the game. Is the weakest enemy and will appear a lot of them. They attack sorrounding the tank and doing melee attacks. 
<p align="left">
  <img width="250" height="200" src="https://user-images.githubusercontent.com/25900809/53685173-88ca1d00-3d17-11e9-9c21-0f2636f7f3cb.PNG">
</p>

* **Brute**: This enemy is the mini boss. He will appear in some Reward Zones in the earlier rounds as a boss and will continuously appear in higher rounds to complete the waves of enemies.
<p align="left">
  <img width="300" height="200" src="https://user-images.githubusercontent.com/25900809/53685226-202f7000-3d18-11e9-87dc-23fce0ac5ecf.jpg">
</p>

* **T-rex**: The T-rex is the boss of the game. He will appear every 5 rounds after the round 10 and will be the boss to beat in the Reward Zones after he shows up for the first time.
<p align="left">
  <img width="300" height="200" src="https://user-images.githubusercontent.com/25900809/53685246-6a185600-3d18-11e9-9396-08256deeef8a.PNG">
</p>

* **Enemy Stats**:

|   | Life | Damage| Speed (units/s)| 
|:-:|:-:|:-:|:-:|
| Tesla Troopers  | 100 |  100  | 1  |
| T-Rex  | 5000 |  500  | 2 |
|Brute  | 1000 | 300 | 3  |

### Objectives
* **Short Term Objetive**: Survive the actual round.
* **Mid Term Objective**: Complete the Reward Zones to get ammo, get new abilities or upgrade them.
* **Long Term Objecte**: Survive all the rounds posible and be at the top of the leaderboard.
### Win/Lose Condition:
* **Win**: The player wins when he achieve his goal. The goal is not the same for everyone, but the main goal is get first in the leaderboard and have a great time with your friends.
* **Lose**: The players lose when they all die.

### Teaching the game to the player
Our objective is that the player can learn the game while they are having fun. Therefore we will not have a separate tutorial or a static image which shows the controls.

When the player needs it, a UI image will appear on their screen with an animated button an a very short text (always under 3 words). In this way, the player will have the information when they need it and not have to memorize it from the start.
The images and text that will be shown in each situation are the following:

| Clue | Shown when | Animated image | Text | Disappears when |
|:-:|:-:|:-:|:-:|:-:|
| Move | Play scene loads | Left joystick being turned around | "Move" | Player starts moving |
| Secondary shot | Player first encounters an enemy | Left joystick being turned around and right joystick being pressed | "Secondary shoot" | Player shoots |
| Pick weapon | Player is near a weapon | X button being pressed | "Pick weapon" | Player gets away from the weapon or picks it |
| Primary shot | Player just picked a new weapon | Left joystick being turned around, left trigger being pressed and animation of what the weapom does | "Shoot " + name of the weapon | After clue has been 5 seconds on the screen |
| Reload | Player runs out of bullets | Y button being pressed | "Reload" | Player reloads |
| Pick item | Player is near an item | X button being pressed | "Pick item" | Player gets away from the item or picks it |
| Use item | Player gets a new Item | A button being pressed (and right joystick being turned around for those that are aimed) and animation of what the item does | "Use " + name of the item | After clue has been 5 seconds on the screen. |
| Revive ally | Player is near a fallen ally | X button being held | "Revive" | Player gets away from the ally or ally is revived |

These clues can be toggled off in the setting menu.


## Map Basic Scheme
This is the Scheme we are gonna use for our maps. The Spawn Point is where the players start the game, the red squares possible enemy spawn points and the yellow ones the Reward Zones.
![](https://github.com/gamificalostudio/Tankerfield/blob/master/docs/GDD%20Images/Map%20Scheme.jpg?raw=true)

## Target
That main target for our game will be players with Killer and Sociallizer personality, with the Bartle Type theory as a reference. We'll aim for this target adding features to attract this type of players:
* Socializer: This Bartle Type personality consist in players that enjoy the most when interacting with other players. For this type of players we'll implement the 4 Cooperative system as a Core Feature. This feature will give socializer players tons of mechanics to make easy cooperate, create group strategies and coordinate.
* Killers: This type of players enjoy to dominate mechanics and systems and become the best player possible. To atract this type of players, we'll make and skill-based experiencie, where the players will have to take good decisions and execute them well in order to survive. In addition, we'll add a leaderboard that will show the max rounds reached by another players to stablish an objective for this type of player.

The age of our target will be between 18-30 years old, because many of them have grown with this type of survival round based games.

## Main competitors:

### Panzer Corps

_"Panzer Corps is old school turn-based strategy gaming at its absolute finest. Putting you in the boots of a Wehrmacht general, it is your job to oversee and manage operations across 26 grueling Axis campaigns."_
![Panzer corps](https://cdn.mos.cms.futurecdn.net/6b8dff0f2f625e6357fbaadcd54d941b.jpg)
* More than 100.000 downloads in Steam
* Price: 19.99€


### World of Tanks

_"World of tanks offers fast and frantic gameplay with only a handful of realistic elements thrown in for good measure. This is one of the best tank games for casual gamers looking for an in-road to more tanking action, and yet one with enough depth and progression to keep gamers invested well into the later tiers of unlockable tanks."_
![WoT](https://cdn.gamer-network.net/2018/articles/2018-04-19-18-13/worldoftanksnow.png)
* 21 Millon people in EU servers	
* Free to play

### War Thunder

_"War Thunder favours hardcore tacticians, genius statisticians, and obsessive attention to detail. Unlike rival World of Tanks, War Thunder cannot make any claims to being accessible. There are a ridiculous number of tanks and branches of research; you can easily pour hours of your time into the wrong tank. Additionally, War Thunder boasts a complex and sophisticated armour penetration mechanic, which forces careful consideration before firing a single shot."_

![WT](http://www11.onrpg.com/wp-content/uploads/2014/01/WarThunder.jpg)

* More than 10.000.000 downloads in Steam
* Free to play

_All game descriptions were taken from this [link](https://www.pcgamesn.com/best-tank-games)_

***

<p >
<a  href="https://github.com/gamificalostudio/Tankerfield/wiki/General-analysis-of-the-original-game">
<img align="left" border="0" alt="Next" src="https://github.com/gamificalostudio/Tankerfield/blob/master/docs/GeneralWiki_Images/Left_Arrow.png" width="246" height="88">
</a>

<a  href="https://github.com/gamificalostudio/Tankerfield/wiki/User-Interface-Document">
<img align="right" border="0" alt="Next" src="https://github.com/gamificalostudio/Tankerfield/blob/master/docs/GeneralWiki_Images/Right_Arrow.png" width="246" height="88">
</a>
</p>
