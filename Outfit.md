These are either a `Character Card` or a `Coordinate Card`.

`Outfits` are a combination of clothes and accessories that your characters can wear.

### Character Cards
These are the pictures you get when you save a character in the character editor, found in `Koikatu\UserData\chara\female` or `Koikatu\UserData\chara\male`.

### Coordinate Cards
A.K.A. `Outfit Cards`, they only contain the `clothes` and `accessories`, unlike the `Character Cards`. With other mods, they may contain more than these (e.g. _ABMX_ will include the skirt scaling).

## Configuration
### [Rule]
#### Weight = 10
>How likely will this specific outfit be chosen out of the other outfits in the same folder. The higher the number, the higher the chance to be chosen. Having a number below or equal to 0 will disable this outfit.

***
#### BlackList = null

>Character's name listed down in this list will not be able to wear this outfit.
>
>Names are **case-sensitive** and require **full name**.
>
>e.g.
>
>`BlackList = [Chumi Haruno, Minase Ai]`
>
>`BlackList = ["Chumi Haruno", "Minase Ai"]`

***
#### WhiteList = null

>If provided, only the listed characters can wear this outfit.
>
>Names are **case-sensitive** and require **full name**.
>
>e.g.
>
>`WhiteList = [Chumi Haruno, Minase Ai]`
>
>`WhiteList = ["Chumi Haruno", "Minase Ai"]`

***
#### Coordinate = true
#### Coordinate_`Coordinate Name` = true

>If this outfit applies to the specified [coordinate](./Coordinates).

***
#### Clothes = true
#### Clothes_`Clothes Name` = true

>If this outfit should have the specified [clothes](./Clothes) included.

***
#### SubClothes = true
#### SubClothes_`Sub Clothes Name` = true

>If this outfit should have the specified [sub clothes](./Sub-Clothes) included.

***
#### Accessories = true
#### Accessories_`Coordinate Name` = true

>If this outfit should have the [accessories](./Accessories) included on the specified [coordinate](./Coordinate).

***
#### ReplaceAccessories = true
#### ReplaceAccessories_`Coordinate Name` = true

>If this outfit should completely overwrite all of the [accessories](./Accessories) on the character in the specified [coordinate](./Coordinate).

***
#### ReplaceClothes = true
#### ReplaceClothes_`Coordinate Name` = true

>If this outfit should also include parts that don't have [clothing](./Clothes) (ID of 0) in the specified [coordinate](./Coordinate).
>
>e.g. If the character already has a shirt but this outfit doesn't, the character's shirt will be removed.
>
>`Clothes_[Clothes Name]` must be `true` for this to take effect.

***