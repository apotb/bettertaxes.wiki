If you are a mod author and would like to add support for your mod into BetterTaxes, you can use Mod.Call to achieve just this. For this article to make sense, you should skim through the [Config File Format](https://github.com/atenfyr/bettertaxes/wiki/Config-File-Format) first.

Here's a code snippet to give you an idea:

```cs
Mod betterTaxes = ModLoader.GetMod("BetterTaxes");
if (betterTaxes != null)
{
    // Adding a brand new list with conditions
    betterTaxes.Call("AddList", "YourListName"); // redundant
    betterTaxes.Call("AddKey", "YourListName", "YourCondition1", (Func<bool>)delegate(){return YourModWorld.downedYourBoss1;});
    betterTaxes.Call("AddKey", "YourListName", "YourCondition2", (Func<bool>)delegate(){return YourModWorld.downedYourBoss2;});
    
    // Adding a statement to flexible config files
    betterTaxes.Call("AddStatement", "YourListName.YourCondition1", 9999);
}
```

There are seven "methods" supported by BetterTaxes, each of which can be called by specifying the name of the method in the first parameter of Mod.Call:
- `AddList` adds a new list that can be used by the config file if the mod in question is installed. The only parameter is the name of the list. If a list already exists with the name requested, the old list will be replaced with the new list; as such, you should make the name of your list unique to your mod to avoid another mod accidentally overriding your list.
- `AddKey` adds a new key to a list that can be used by the config file if the mod in question is installed. The second parameter of Mod.Call here is the name of the list, the third parameter is the name of the condition, and the fourth parameter is a delegate which returns a boolean that represents whether or not the condition evaluates to true. If a condition already exists with the name requested under the list specified, the new condition will replace the old condition. If the list in question does not exist, this method will call `AddList` before performing any actions.
- `AddStatement` forcefully adds a new statement to the config file's `TaxRates` field. The second parameter is the statement to add to the config file, and the third is the rent measured in copper coins to map to the statement. If the statement is already present in the config file, this call will be ignored.
- `GetConfig` returns the value of a certain field in the config file that is currently loaded. The only parameter is the field in the config file to return.
- `GetTaxes` returns an integer that corresponds to the amount of money in copper coins stored at the time that the method is called. The second parameter is the instance of `Player` to act upon.
- `GetPaycheck` returns an integer that corresponds to the amount of money in copper coins given per paycheck at the time that the method is called.
- `SetTaxes` and `ResetPlayerModData` set the current amount of taxes stored for a player. The second parameter is the instance of `Player` to act upon, and the third parameter is the amount of money in copper coins to set the player's currently stored taxes to. If the third parameter is not specified, it defaults to zero.

All methods which do not return any other values always return a boolean which corresponds to whether or not the method succeeded. All calls of `AddStatement` are ignored and return false if the config file's `IsFlexible` field has been set to false.