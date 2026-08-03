Describes a possible child from a breeding pair. Used to describe non-standard breeding scenarios, such as how Phione comes from Manaphy.

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| weight | Integer | `1` | The weight of this offspring. If a Breeding Rule has multiple possible offspring, higher weighted offspring are more likely to be chosen. |
| pokemon | [PokemonSupplier](https://github.com/Provismet/LilyCobble/wiki/Pokemon-Supplier) | | The data of the offspring to create. |

## Examples
This is the [Indeedee](https://github.com/Provismet/DaycarePlus/blob/master/src/main/generated/data/cobblemon/daycareplus/breeding_rules/indeedee.json) offspring list using Potential Offspring to account for it using different forms for its genders.

```json
{
  "offspring": [
    {
      "pokemon": {
        "gender": "MALE",
        "species": "indeedee"
      }
    },
    {
      "pokemon": {
        "gender": "FEMALE",
        "species": "indeedee"
      }
    }
  ]
}
```