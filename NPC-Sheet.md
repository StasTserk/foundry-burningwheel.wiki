NPC Actor sheets are meant as a way for the GM to have all the relevant information about a character densely packed enough to be accessible, while forgoing the complexity that full on player characters need to run their game. As such, NPCs do not track advancement for any of their skills and their sheet layout is made more in mind with accessibility and compactness than the full gamut of all possible needs a regular PC might have.

<p align="center">
  <img src="images/npc.png">
</p>

## Sheet Sections:

1. As with the Character, the NPC has an editable portrait section, which can be changed by clicking on it.
2. The Editable Name field of the actor.
3. Clicking the pencil and paper icon will change the sheet into "Edit Mode" where the NPC stats and other aspects can be configured.
4. Editable text area for a short blurb description of the NPC and any relevant notes.]
5. Like with a Character, an NPC may have a store or Artha they may wish to spend on rolls. Unlike PCs, this Artha is never tracked for skills and stats.
6. The core stats and attributes of each character are displayed in a row immediately below the portrait and bio. Each number if clickable and operates with the same mechanics and [roll modes](Rolling-Dice#alternate-rolling-modes) as the character sheet.
7. Instead of a grid of inputs, the PTGS scale on an NPC is reduced to a number of wounds and the relevant wound thresholds. This also much more easily allows for characters with wound thresholds that are spread over multiple shades.
8. The body of the character sheet. Items here are clickable and do different things depending on the context. Skills prompt rolls, equipment opens the item sheet in edit mode, weapons roll tests for attacking etc.

<p align="center">
  <img src="images/npc-edit.png"><br>
  An NPC Sheet in edit mode
</p>

## Configuring Weapons and Spells

Like with the [Character Sheet](Character-Sheet), for spells and skills, it is important to configure each weapon with a skill they will be tested with.
To do this, the sheet must be placed in "Edit" mode. Afterwards, a dropdown should be present on each skill and spell entry on the sheet. For spells, all currently owned Sorcerous skills will be given as options. For weapons, all Martial skills will be likewise set as options.

## Training Skills and Beginner's Luck Test

Though it is possible to test abilities directly, sometimes it is convenient to simply configure some skills as "untrained" so that the system can automate all the exceptions with beginner's luck, etc. To do this, simply mark a skill as `Learning` in its' item page. Once that is done, the skill will be moved to a separate section on the sheet and the correct beginner's luck rules will be applied.

For Training skills and skills that should not be tested in general, setting their exponent to 0 on the sheet will hide the exponent part on the sheet and will disable the ability to test them.
