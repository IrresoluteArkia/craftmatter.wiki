So you saw that many items have matter values, and you wanted to add values to your own, right?
Well, thanks to FMLInterModComms, you can!

All you have to do is include this code in the pre-initialization phase for each item/block:
```java
FMLInterModComms.sendMessage("craftmatter", "MATTER_VALUE_REGISTRATION", new ItemStack(Blocks.OBSIDIAN));
FMLInterModComms.sendMessage("craftmatter", "MATTER_VALUE_REGISTRATION", 64 + "");
```

Not enough functionality?
Take a look at [the API](https://github.com/IrresoluteArkia/craftmatter/wiki/API-Details).