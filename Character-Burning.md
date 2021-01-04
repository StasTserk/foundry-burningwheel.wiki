Creating a character via character burning is a complicated process in Burning Wheel. This system aims to leverage as much automation as possible to make this process as easy as possible. It is possible to perform this process manually without creating any compendiums or doing any data entry beforehand, simply with the book in hand, but the character burner works best when there is an already established set of compendiums prepopulated with skills and traits to be used.

## Getting Started

![Message when creating a character](images/basics/burning/launch.png) ![Clickable icon for launching the burner manually](images/basics/burning/icon.png)

When a Character Actor (not an NPC) is first created, the system prompts the creator if the want to immediately launch the character burner. Hitting `Yes` immediately goes into the next step of the process. Hitting `Later` closes the popup but keep the pulsing flame icon -- which also launches the burner -- in the top right hand corner of the sheet visible. Hitting 'No' closes the popup and also hides the icon.

### Picking Compendiums

![Selecting compendiums to be used](images/basics/burning/comps.png)

When launching the character burner, the first window that pops up asks the user to pick the compendiums that will be imported for the burning process. `World Content` will always appear as an option and enabling this will also include every item that has been defined in the Items directory of the hosted world.

The two main reasons to limit compendiums here is to reduce the amount of items that have to be cached prepopulating the options for each of the character burner sections and to allow users to filter out any items that are not options for their specific character (for example, a player burning a human will not want any dwarven only skills and traits to appear as options).

### The Actual Burning

<img src="images/basics/burning/blanksheet.png" width="455" height="405">

Once the content sources are configured, the character burner worksheet will appear. The exact rules for creating a character are covered in the rules of the game and are out of scope for this wiki but the sections in the worksheet are marked corresponding to the steps in the Character Burning chapter.

![Selecting compendiums to be used](images/basics/burning/adding.png)

When selecting skills, traits, and spending resource points, if the items imported from the various content sources are available, they will appear as searchable dropdown options in their respective sections.

<img align="right" src="images/basics/burning/status.png">
To accommodate usage without relying on data entry, the character burner also accepts arbitrary text in the names fields for the different sections. It will indicate the loading status with the icon displayed at the end of an item.

 - `…` indicates the input is awaiting entry
 - `✓` indicates the data corresponding to the item name has been found in the item cache. Clicking on the icon will open an item sheet for more detailed examination of the item's data.
 - `?` indicates the data corresponding to the item name has not been found. Once the character burning process is complete an item will still be created with the corresponding data, but it may need to be adjusted by the player later on to fully flesh out the item.

## Advanced Burner Use

<video controls preload width="1524" height="626">
  <source src="images/basics/burning/burner-lifepath.webm">
</video>