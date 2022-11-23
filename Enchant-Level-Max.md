### This is an integer value, it requires Over Combining to be toggle to true, but this will set a new Max value for this enchant while using the book in an anvil. It also slightly changes the max value number in the tooltip to a gold color.

![image](https://user-images.githubusercontent.com/10681506/203610003-f6905ea9-0281-4687-9fcc-71f88057ae07.png)

```Json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "item": "minecraft:book"
    },
    {
      "tag": "forge:dyes/red"
    }
  ],
  "result": {
    "item": "focusedbooks:focusbook",
    "type": "forge:nbt",
    "nbt": {
      "focusedbooks_maxlevel": 10
    }
  }
}
```