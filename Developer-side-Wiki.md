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
The energy values are handled via NBT tags. You can copy-paste this into your UpgradedArmorItem.java file inside the chestplate class.
`
		@Override
		public void appendHoverText(ItemStack itemstack, Level world, List<Component> list, TooltipFlag flag) {
			super.appendHoverText(itemstack, world, list, flag);
			list.add(new TextComponent("\u00A76Copper Core")); // Optional, shows "Copper Core" in orange at the first line, indicating the upgrade.
			double currentEnergy = ((itemstack).getOrCreateTag().getDouble("currentEnergy")); // Value of the currentEnergy NBT tag
			double maxEnergy = ((itemstack).getOrCreateTag().getDouble("maxEnergy")); // Value of the maxEnergy NBT tag
			list.add(new TextComponent((("\u00A77Current power: ") + "\u00A7a" + ((currentEnergy)) + "" + ("/\u00A7a") + ((maxEnergy)) + (" kW"))));
                        // If your armor has more lore lines, you can add them after this. The line below is a blank line, to space up your item lore with the energy values.
                        // list.add(new TextComponent(" "));
		}
`