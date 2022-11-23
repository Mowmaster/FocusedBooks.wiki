### This is a boolean value, it allows normally non compatible enchants to be combined using this book in an anvil.

![image](https://user-images.githubusercontent.com/10681506/203608519-521fc36d-8f00-4114-bb84-6ac328d9693d.png)

```Json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "item": "minecraft:book"
    },
    {
      "tag": "forge:dyes/black"
    }
  ],
  "result": {
    "item": "focusedbooks:focusbook",
    "type": "forge:nbt",
    "nbt": {
      "focusedbooks_allowincompatiblecombining": true
    }
  }
}
```