The following are the **default options** that the library starts off with:
```js
{
    dumpResult: false, // The query result will return an object with the properties: query, folder, match, matchtype, options, filename, result.
    matchNames: true, // Allows the matching of names.
    matchAltNames: true, // Allows the matching of alternate or custom names.
    matchAliases: false, // Allows the matching of aliases. These are searchable fields that returns the data object the query matched in.
    matchCategories: false, // Allows the matching of categories. If true, then returns an array if it matches.
    verboseCategories: false, // Used if a category is matched. If true, then replaces each string name in the array with the data object instead.
    queryLanguages: ["English"], // Array of languages that your query will be searched in.
    resultLanguage: "English" // Output language that you want your results to be in.
}
````

- [dumpResult](#dumpResult)
- [matchNames](#matchNames)
- [matchAltNames](#matchAltNames)
- [matchAliases](#matchAliases)
- [matchCategories](#matchCategories)
- [verboseCategories](#verboseCategories)
- [queryLanguages](#queryLanguages)
- [resultLanguage](#resultLanguage)

## dumpResult

## matchNames

## matchAltNames

## matchAliases

## matchCategories

## verboseCategories

## queryLanguages

## resultLanguage