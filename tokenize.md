# tokenize

```ts
const tokenizeDefaults: {
    normalSymbols: Set<string>;
    twoCharacterSymbols: Set<string>;
    threeCharacterSymbols: Set<string>;
    fourCharacterSymbols: Set<string>;
    globSymbols: Set<string>;
    numberCharacters: Set<string>;
    extendedNumberCharacters: Set<string>;
    numberSuffixes: Set<string>;
    spaceCharacters: Set<string>;
    escapeCharacters: Map<string, string>;
};

type TokenizeOptions = typeof tokenizeDefaults;

/**
 * Split source code into tokens
 */
const tokenize: (source: string, options?: Partial<{
    normalSymbols: Set<string>;
    twoCharacterSymbols: Set<string>;
    threeCharacterSymbols: Set<string>;
    fourCharacterSymbols: Set<string>;
    globSymbols: Set<string>;
    numberCharacters: Set<string>;
    extendedNumberCharacters: Set<string>;
    numberSuffixes: Set<string>;
    spaceCharacters: Set<string>;
    escapeCharacters: Map<string, string>;
}> | undefined) => string[];
```
