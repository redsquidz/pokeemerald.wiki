# What is it?
It's a craft menu!

Select up to four items and try to craft them together. Add your own recipes and lock them away with flags if you like. Good for survival or other resource-focused hacks!

```
git remote add redsquidz https://github.com/redsquidz/pokeemerald

git pull redsquidz Craft_Menu
```

Recipes should be added in `src/craft_menu.c`. I've left some comments to help point the way once you get there. As far as I'm aware, both the `Craft_Recipes` and `Craft_Flags` arrays can have as many more elements added as you like. Just follow the template! (See code screengrab below)

For in-world use, just add a sign object and reference the handy EventScript below:

`Craft_EventScript_CraftTable`

**NOTE:** If you'd like to remove the Crafting Tutorial, make sure to discard all of the incoming changes for the Route102 scripts, the InsideOfTruck scripts, and keep the Route102 map the same as it changes a couple tiles and adds a sign event.

**Please submit a PR** if you notice anything or have any upgrades. I've done a bunch of bug testing myself but it's always good to have a fresh pair of eyes, and there ain't nothing in this world of ours that can't stand some improvement. [How Does It Work?](https://github.com/redsquidz/pokeemerald/wiki/Craft-Menu/#how-does-it-work)

<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/b5eebac7-24fe-4094-ac66-908d37cf9023" width="250"/>
<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/7546e402-a17b-4a0a-a873-77234ed1e808" width="250"/>
<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/1e7efbd1-ae7f-4248-bf60-252067e0595a" width="250"/>
<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/fd2c8518-6855-4f2a-9c4d-b1ce529b9de0" width="250"/>

***

<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/49d98731-297b-43d4-a8ec-c42872cf0376" width="1000"/>

***

# How does it work?
Hop in and out of your bag to add items, or add/remove multiple of the same item with `SELECT + A/B`. Once the items match a recipe, the user can craft them together! I've tried to make the UI as user-friendly as possible, and wrote up a tutorial for players. Feel free to modify it as you like or drop it entirely.

<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/c9baa5b3-b527-4600-88be-cc4ee6ada646" width="250"/>
<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/8227f516-70a8-4418-9a28-03b66ff9f627" width="250"/>
<img src="https://github.com/redsquidz/pokeemerald/assets/117706036/8e813c4b-b175-4407-8cdf-abcabb56e68d" width="250"/>

# Other
Feel free to modify the strings in `craft_menu.c`, however they might be a bit weird to read since I've added some sound effects and timing in there to make it a more immersive crafting experience. Just do a search for `// Strings`.

I also added an endgame / testing item! (It's a secret, don't tell anyone). This can also be dropped without any hurt feelings.

![craft bundle](https://github.com/redsquidz/pokeemerald/assets/117706036/9702ee99-2285-44e5-927e-0ca710594504)

***

Credit is appreciated if you use! I've got some credits of my own, I tried to keep track during the build process and will expand if more come to me. I kept this in the code too so it's easy to keep together!

Thank you to:

- **TheSylphIsIn**: comparing chosen items against an array
- **Lunos**: ChooseItem
- **Ketsuban**: Debug Menu / basics of windows
- **MrGriffin**: example-screen
- **Ghoulslash**: item icons
- **Grunt-Lucas**: Inspiration & Sample-UI
- & of course the good people of the **PRET** and **Team Aqua** discords! If you're part of those communities and help out, thank you!!!

