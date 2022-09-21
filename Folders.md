```ts
enum Folder {
    characters     = "characters",
    talents        = "talents",
    constellations = "constellations",

    weapons        = "weapons",

    materials      = "materials",
    foods          = "foods",
    crafts         = "crafts",

    artifacts      = "artifacts",
    domains        = "domains",
    enemies        = "enemies",
    animals        = "animals",

    outfits        = "outfits",
    windgliders    = "windgliders",
    namecards      = "namecards",
    geographies    = "geographies",

    achievements   = "achievements",
    achievementgroups = "achievementgroups",

    adventureranks = "adventureranks",

    rarity         = "rarity", // depreciated
    elements       = "elements"
}
```
Access this enum using `genshindb.Folder`\
For example `genshindb.Folder.characters`

Or using destructuring `const { Folder } = require('genshin-db');`\
For example `Folder.characters`

[Source code](https://github.com/theBowja/genshin-db/blob/main/src/folder.js#L3)\
[Typescript type](https://github.com/theBowja/genshin-db/blob/main/types/enums.d.ts#L18)