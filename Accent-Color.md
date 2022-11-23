### This Effects the Color of the 'Books' Corner Accents

![image](https://user-images.githubusercontent.com/10681506/203602764-cc4f8a20-9f70-4b96-8a96-97ea606cfaa6.png)

* Requires an Integer Value for the color.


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
      "focusedbooks_accentcolor": 16643423
    }
  }
}
```