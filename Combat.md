# Understanding the basic combat flow

## The basics of the bubble row
What is most of all important to understand is that the game uses a turn based combat interface.
![image](https://user-images.githubusercontent.com/11202073/166166580-522d4ccf-9584-4080-a08a-9c6243889a5b.png)

The bubbles on top of the screen show you in which order the combatants may make their move. The green bubbles represent party members, the red ones enemies. The gray bubbles are empty and serve no purpose and will be skipped. There is a reason for their existence but I will get to that later.

The order in which combatants may move is determined by their speed. There are a few more parameters added to the calculation that just the order. Faster characters can on the longer run have more turns than slower ones.

## Manipulating things a little

Some special abilities can allow you to gain some extra bubbles to yourself. For example to perform some extra moves. Some abilities will repeat themselves over time and those will also be added on the bubble bar as blue bubbles. The spots taken depend on certain calculations and they must always be empty spots. If the calculation shows a bubble that has already a combatant or action or whatever assigned to it, the first free spot after that will be taken.

## But watch out

Now trying to occupy all bubbles to yourself sounds like fun and a way to win all battles easily, but here's the rub. There are abilities that can cancel some bubbles, putting your hard work in vain. Sometimes enemies can even use "TakeOver" kind of moves overwriting bubbles you claimed for yourself as bubbles for their own actions. If that happens the more bubbles you claimed before, the more the enemy will have to use against you. Therefore being able to do a proper risk calculation is vital.

# Combat commands

Each character has their own combat items. Doctor Sal'pr'drita in particular as a very odd menu. What do all items do

## Shoot (Klahré and Yorno)

Shoot the enemy with a hand gun. Please note you only have a few charges (based on your difficulty setting), but you can use reload to "reload" this weapon. Except for the hard version you will start each new fight with a fully loaded hand gun

## Reload (Klahré and Yorno)

Reload your hand gun

## Items (Klahré, Yorno & Ashley)

Use and item from the inventory.

## Guard (All characters)

Guard and try to lower the damage enemies can deal to you

## ARMS (Klahré)

Klahré has some special guns at her disposal called "ARMS". Read more about that in the dedicated article about them.

## Gadget (Yorno)

Yorno has a gadget that cause all kinds of effects. Experienced RPG players may consider the effects as a kind of scifi replacement for magic

## Tri-Corder (Sal'pr'drita)

Scan the enemy to get all kinds of handy data to know abou them

## Healing Gadget (Sal'pr'drita)

Similar to Yorno's gadget, but only for healing stuff

## Extended Item (Sal'pr'drita)

Use an item from your inventory, however Sal'pr'drita can add extra effects to them, like making them stronger, or to use an item on the entire group in stead of one character, and more kinds of things. Sal'pr'drita is unable to use attacking items, though, and these kinds of things do require extra energy points.

## Attack (Ashley)

Ashley will use her brass knuckles (her preferred weapon) to whack the crap out of her enemies.

## Rage (Ashley)

Ashley can get rage points for attacking or being attacked or seeing her comrades getting hit or being in trouble. She can use these points to perform special abilities.


# End of combat

When all characters of a group have been KO'ed, the battle is over and the other group is the winner. If you win the game will immediately continue. Victories are just shortly announced. Experience points, item drops and money drops, etc. are immediately awarded upon the kill itself so no special screens after combat for that. 

If your group gets KO'ed it will happen on the situation what will happen. On regular encounters or bosses with no special value to the scenario you will be taken back to The Black Box and you will be able to continue the game from there. Please note, depending on the chosen difficulty some penalties can be put in place.

When losing a battle against a boss with a vital meaning to the scenario, the game will be over and end immediately. 




# Instant random encounters

![image](https://user-images.githubusercontent.com/11202073/166167229-f9ad7f2c-325c-4531-8bc6-c1a14f166411.png)
The game DOES work with instant random encounters (unfortunately) but there's a little twist.

- In every room where you can run into an encounter this meter appears
- The pointer will go from green to red as you move around. The speed of this is dependent on your chosen difficulty
- Once in red you can run into an encounter. An alarm will sound and the combat begins
- The number next to this meter shows how many encounters are in this room. When it hits 0, you won't be bothered by enemies anymore in this room. Please note though, if you leave the dungeon and come back this will reset and this number is also NOT taken up in savegame files.
- Based on the level of the LOWEST LEVEL character at the time compared to the secret map-level stat, you may be able to turn encounters off completely by clicking this meter. Of course, your chosen difficulty setting also plays a role here, and you must have completed a dungeon at least once.


# Item and money drops

At random items or money can be dropped when killing an enemy. Items will be added to the first suitable slot the system can find. Money will just be added to your cash flow.

The items that can or will drop depends on the enemy's level. The higher level an enemy is, the more likely you may get really cool items from them.

The chance money drops at all, is bound to the enemy's level. The amount of money (aurinas are used as the game's currency) is NOT based on that. That is based on a secret rate statistic which can increase based on how much aurinas you've spend so far on anything you can do requiring money. How much you need to spend in order for the rate to increase is based on the chosen difficulty setting.
