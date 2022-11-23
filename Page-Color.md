### This Effects the Color of the 'Books' Pages

![image](https://user-images.githubusercontent.com/10681506/203602252-5c45ed6d-514d-44aa-acea-80f0bb91417f.png)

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
      "focusedbooks_pagecolor": 16777215
    }
  }
}
```