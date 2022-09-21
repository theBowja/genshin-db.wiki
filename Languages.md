```ts
enum Language {
    ChineseSimplified  = "ChineseSimplified",
    ChineseTraditional = "ChineseTraditional",
    English            = "English",
    French             = "French",
    German             = "German",
    Indonesian         = "Indonesian",
    Japanese           = "Japanese",
    Korean             = "Korean",
    Portuguese         = "Portuguese",
    Russian            = "Russian",
    Spanish            = "Spanish",
    Thai               = "Thai",
    Vietnamese         = "Vietnamese"
}
```
Access this enum using `genshindb.Language` for example `genshindb.Language.English`.

Or using destructuring `const { Language } = require('genshin-db');` for example `Language.English`.

[Source code](https://github.com/theBowja/genshin-db/blob/main/src/language.js#L3)\
[Typescript typing](https://github.com/theBowja/genshin-db/blob/main/types/enums.d.ts#L2)