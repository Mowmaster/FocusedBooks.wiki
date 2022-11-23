### This Effects the Color of the 'Books' Cover

![image](https://user-images.githubusercontent.com/10681506/203600634-792d7bad-32bf-4a54-b7cf-c25ef1ec3ff9.png)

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
      "focusedbooks_covercolor": 16777215
    }
  }
}
```