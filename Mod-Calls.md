Mod Calls are special functions that can be used with tModLoader's `.Call()` function to get or set different values from other mods. Kirin chat lines added by other mods can be turned off in the config.
___
##### Mod Calls Table
| Function | Returns | Parameters |
| --- | --- | --- |
| KirinStatus | (bool) Whether the specified value is true or false. | (string) The event you want to have queried. |
| DiscoveredPlant | (bool) Whether the plant specified is being sold by the Kirin. | (string) The plant to check for. |
| AddKirinChatMessage | Adds a chat line to the Kirin. | (string) The chat line to add.<br>(int) Where it will appear:<br> 0 = normal chat message<br> 1 = player clicks heal<br> 2 = player gives a plant<br>(bool) What conditions the line appears in.<br>(double) The weight of the chat message (OPTIONAL) |
| GetKirinHealCost | (int) The price that the Kirin would heal you for. | (Player) The player to check. |
___
##### Aliases
| KirinStatus |
| --- |
| Arrived |
| Teleported |
| Dead |
| Permadeath |

| DiscoveredPlant |
| --- |
| EvilPlant |
| Bloodlily |
| Ebonstalk |
| Fairymint |
| Skynip |
| Lavashine |
| Glowthistle |
| BurningMushroom |
| IlluminatedMushroom |
| StoneMushroom |
___
##### Adding a chat line
Adding a chat line is easy, you just add some code to the `GetChat()` part of your GlobalNPC that invokes `Mod.Call()` for the Rin Satsuki mod.

An example of such:

```C#
using Terraria;
using Terraria.ModLoader;

namespace Example.NPCs
{
    public class ModGlobalNPC : GlobalNPC
    {
        Mod rinSatsukiMod = ModLoader.GetMod("RinSatsukiMod");

        public override bool InstancePerEntity => true;

        public override void GetChat(NPC npc, ref string chat)
        {
            if (rinSatsukiMod != null && npc.type == rinSatsukiMod.NPCType("Rin Satsuki"))
            {
                Player player = Main.player[Main.myPlayer];

                // Get the Kirin's heal cost for the current player
                int healCost = (int)rinSatsukiMod.Call("GetKirinHealCost", player);

                // Add a chat line that appears in day time
                rinSatsukiMod.Call("AddKirinChatMessage", "Hi!", 0, Main.dayTime);

                // Add a chat line that appears when the player clicks heal and is at half health
                // The line only appears if the player can afford healing
                rinSatsukiMod.Call("AddKirinChatMessage", "You're almost dead", 1, player.statLife < player.statLifeMax2 / 2 && player.CanBuyItem(healCost));

                // Add a line that appears when the player clicks Give
                // Setting the 4th argument to true will make it conditionless
                rinSatsukiMod.Call("AddKirinChatMessage", "UwU wats dis?", 2, true);

                // Add a line that appears twice as often
                rinSatsukiMod.Call("AddKirinChatMessage", "Why don't cats fly.", 2, true, 2.0);

                // Add a line that appears half as often
                rinSatsukiMod.Call("AddKirinChatMessage", "Why is my cat floating?", 2, true, 0.5);
            }
        }
    }
}
```
[Download example.](https://cdn.discordapp.com/attachments/701832459917983747/726924042434773073/Example.tmod)