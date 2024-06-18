# Configuration used when loading any IBuilder from a KamiConfig
See [IBuilder](https://github.com/Jake-Moore/KamiCommon/blob/master/spigot-utils/src/main/java/com/kamikazejam/kamicommon/item/IBuilder.java) for details on this implementation.

## Configuration Keys
**Required Keys:**
- `material`

**Additional Keys:**
- `name`, `lore`, `amount`, `damage`, `enchantments`

## Key Breakdown
### Material
- Type: String
- Info: A item `Material`, recommend using [XMaterial](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XMaterial.java) values

### Name
- Type: String
- Default: null (MC uses default item name)
- Info: Determines the name of the item, ampersand (&) color codes supported

### Lore
- Type: String List
- Default: null (MC adds no lore)
- Info: Determines the lore of the item, ampersand (&) color codes supported

### Amount
- Type: Integer
- Default: 1
- Info: How many of the item should be in the ItemStack (max = stack size of that material).

### Damage
- Type: Integer
- Default: 0
- Info: >0 Applies that amount of damage to the ItemStack

### Enchantments
- Type: Section
- Default: None
- Info: Each sub-key (user defined) should match an EnchantmendID, recommend using [XEnchantment](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XEnchantment.java) values
