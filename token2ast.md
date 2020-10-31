# token2ast

```ts
type ASTNode = {
    type: 'glob';
    value: string;
    offset: number;
} | {
    type: 'number';
    value: string;
    suffix: string;
    offset: number;
} | {
    type: 'word';
    value: string;
    offset: number;
} | {
    type: 'symbol';
    value: string;
    offset: number;
} | {
    type: 'span';
    start: string;
    stop: string;
    body: ASTNode[];
    offset: number;
};
interface ASTOptions extends TokenizeOptions {
    spanSymbols: Map<string, string>;
}

/**
 * Default span symbols:
 * '(' -> ')'
 * '[' -> ']'
 * '{' -> '}'
 */const astDefaults: ASTOptions;

/**
 * Convert tokens to AST nodes
 */const token2ast: (tokens: string[], options?: Partial<ASTOptions> | undefined, initOffset?: number, cursorStart?: number, cursorStop?: number) => ASTNode[];
```
