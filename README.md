# Frozen Fury: Ice Ball Shooting Snow Golem

Frozen Fury is a Minecraft Bedrock Edition behavior pack (format 1.26.70) that overrides the vanilla `minecraft:snow_golem` entity so the Snow Golem shoots `minecraft:ice_ball` projectiles instead of snowballs. All other vanilla Snow Golem behavior is preserved: ranged attack targeting against hostile `monster` mobs within 6 blocks, movement, health, shearing interaction, snow trail, damage sensors, loot table and events. The ice ball lets the Snow Golem deal real damage to hostile mobs instead of the knockback-only snowball, making it a genuinely useful defense golem.

## Install

1. Pack the behavior pack folder (`IceBallSnowGolem_BP`) into a `.mcaddon` or `.mcpack` file.
2. Open the file on a device running Minecraft Bedrock Edition; Minecraft imports the pack automatically.
3. Create or edit a world, open the Add-Ons section and activate the behavior pack.
4. Reload the world (or spawn a new Snow Golem) so the entity uses the updated definition.

## Use

1. Build a Snow Golem as usual (snow block + snow block + carved pumpkin) or summon one with `/summon minecraft:snow_golem`.
2. Let hostile mobs come within 6 blocks; the golem targets the nearest monster and fires ice balls roughly once per second at a range of up to 10 blocks.
3. The ice balls deal real attack damage (2), unlike vanilla snowballs.
4. Everything else works as vanilla: shear the golem with shears to remove its pumpkin, and it leaves a snow trail in cold biomes.

Note: no resource pack is included; visuals and sounds stay vanilla. The pack contains no scripts, only the entity definition override.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/2426326e-0149-490a-835c-a65190e40909?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=2426326e-0149-490a-835c-a65190e40909
