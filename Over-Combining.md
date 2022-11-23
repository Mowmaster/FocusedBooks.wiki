### This is a boolean value, it allows combining of enchants to exceed their normal max value while using this book in an anvil.

![image](https://user-images.githubusercontent.com/10681506/203609158-da4c1416-3db4-47cf-b452-3c94415e62d1.png)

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
      "focusedbooks_allowovercombining": true
    }
  }
}
```