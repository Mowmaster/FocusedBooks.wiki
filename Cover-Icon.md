### This Effects the Color of the 'Books' Cover Icon

![image](https://user-images.githubusercontent.com/10681506/203604736-8f19a2f3-6821-4967-b6f1-8cf7b0fec9cd.png)

* Requires an Integer Value for the variant.

Since variants are defined in the model json, these can be modified by the dev. At which point the dev can define any number of custom varients and then use those by supplying the correct associating value.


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
      "focusedbooks_bookcovervariant": 0
    }
  }
}
```

These are the supplied default variants

* 0 - default 
![cover_default](https://user-images.githubusercontent.com/10681506/203605872-0de11581-4b53-4c7c-a2e0-12fcfc2296ea.png)
* 1 - anchor 
![cover_anchor](https://user-images.githubusercontent.com/10681506/203605508-2bbedde2-cc6a-435d-8004-9931ae935e10.png)
* 2 - animal
![cover_animal](https://user-images.githubusercontent.com/10681506/203605627-68768972-a435-4b6f-b076-5c0afb7640ed.png)
* 3 - armor
![cover_armor](https://user-images.githubusercontent.com/10681506/203605691-b79d69de-8ae6-4e0a-874e-773560a5da25.png)
* 4 - bow
![cover_bow](https://user-images.githubusercontent.com/10681506/203605746-070d4f2d-2cee-47b6-be63-ca29e28aa0d9.png)
* 5 - breakable
![cover_breakable](https://user-images.githubusercontent.com/10681506/203605779-bababb98-5d91-4400-a8ef-9cc8c45d0905.png)
* 6 - chest
![cover_chest](https://user-images.githubusercontent.com/10681506/203605812-39539398-a756-45bd-a9fc-192873ec473f.png)
* 7 - crossbow
![cover_crossbow](https://user-images.githubusercontent.com/10681506/203605835-41623b7a-0206-413d-8d08-6a69438e1580.png)
* 8 - digger
![cover_digger](https://user-images.githubusercontent.com/10681506/203605899-0496c4bc-b88e-4ba2-8279-a569a1838ff5.png)
* 9 - feet
![cover_feet](https://user-images.githubusercontent.com/10681506/203605919-6305aa9e-bb5a-41f3-9f15-d6550f3f6c23.png)
* 10 - fish
![cover_fish](https://user-images.githubusercontent.com/10681506/203605935-13e12478-223d-4629-b61c-fe2857bbe983.png)
* 11 - gun
![cover_gun](https://user-images.githubusercontent.com/10681506/203605945-4214bff6-c2a3-42bc-b543-e11d95d01b19.png)
* 12 - hammer
![cover_hammer](https://user-images.githubusercontent.com/10681506/203605964-2cfb7269-225d-4795-bb47-e1e17718221d.png)
* 13 - helm
![cover_helm](https://user-images.githubusercontent.com/10681506/203605981-73644ec3-b4af-472a-956d-cf0f5090925b.png)
* 14 - hoe
![cover_hoe](https://user-images.githubusercontent.com/10681506/203605990-49ffc303-a396-4349-be52-674bf3bfee61.png)
* 15 - knife
![cover_knife](https://user-images.githubusercontent.com/10681506/203606003-dde09628-e205-4575-80be-60558ab9323f.png)
* 16 - legs
![cover_legs](https://user-images.githubusercontent.com/10681506/203606024-6316ac1e-a687-476d-83cd-d57dc31afa11.png)
* 17 - pedestal
![cover_pedestal](https://user-images.githubusercontent.com/10681506/203606051-a46e5ee2-a8ff-45e3-8cbf-a534b20acb6a.png)
* 18 - trident
![cover_trident](https://user-images.githubusercontent.com/10681506/203606066-96548168-a327-4860-971d-44eb3665238b.png)
* 19 - weapon
![cover_weapon](https://user-images.githubusercontent.com/10681506/203606089-db3a3d20-48e4-463b-bce5-f70cfa96e5b8.png)
* 20 - wearable
![cover_wearable](https://user-images.githubusercontent.com/10681506/203606112-5f6b202a-5018-44cd-8c12-a11c5bbe4ef0.png)
