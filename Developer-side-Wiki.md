In this wiki you will find simple guides to make your own mods compatible with Copper Overhaul.



# How to make an armor set of your mod conductive
Making an armor set conductive so players can get magnetized while using it is really easy. All you have to do is tag every armor piece with the "forge:metallic" tag.




# How to make a block conductive
If you want to make conduits from a block from your mod (or any other), it is as simple as the armor. The only difference is that you have to tag the block(s) with the "forge:conductor" tag.




# Integrating armor mechanics


## Enabling the lightning mechanics
1- Create the upgraded chestplate item

2- Add it to the "copperoverhaul:lightning_armor" tag. Copper Overhaul will handle the hard part for you.

3- Define a number NBT tag named "maxEnergy" which will define the max energy stored in the armor (in kW)

4- (Optional) Add Copper Overhaul as a dependency in your mods.toml


## Making the energy visible in item lore
The energy values are handled via NBT tags. You can add them into your UpgradedArmorItem.java file inside the chestplate class.

<img width="1069" alt="Java Code" src="https://user-images.githubusercontent.com/98945196/170253485-95805aa4-592f-4e7e-89e6-2c042c5df393.png">


