### This Effects the Focused Enchant of the book (Required)

![image](https://user-images.githubusercontent.com/10681506/203607106-3ab307c4-54fe-4e7a-9d35-8a5f60a8fd4c.png)

* Requires a Resource Location String. Same string name as if you were to do the command ``` /enchant Dev minecraft:infinity 1 ```

```Json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "item": "minecraft:book"
    },
    {
      "tag": "forge:dyes/white"
    }
  ],
  "result": {
    "item": "focusedbooks:focusbook",
    "type": "forge:nbt",
    "nbt": {
      "focusedbooks_enchantment": "minecraft:infinity"
    }
  }
}
```