# token2ast

```ts
type ASTNodeTemplate<T, U> = {
    type: T;
    offset: number;
    line: number;
    column: number;
} & U;

type GlobNode = ASTNodeTemplate<'glob', {
    value: string;
}>;

type NumberNode = ASTNodeTemplate<'number', {
    value: string;
    suffix: string;
}>;

type WordNode = ASTNodeTemplate<'word', {
    value: string;
}>;

type SymbolNode = ASTNodeTemplate<'symbol', {
    value: string;
}>;

type SpanNode = ASTNodeTemplate<'span', {
    start: string;
    stop: string;
    body: readonly ASTNode[];
}>;

type ASTNode = GlobNode | NumberNode | WordNode | SymbolNode | SpanNode;

interface ASTOptions extends TokenizeOptions {
    spanSymbols: Map<string, string>;
    escapeCharacters: Map<string, string>;
}

/**
 * Default span symbols:
 * '(' -> ')'
 * '[' -> ']'
 * '{' -> '}'
 */
const astDefaults: ASTOptions;

interface ASTResult {
    /**
     * The result of the AST parsing
     */
    ast: readonly ASTNode[];
    /**
     * The character offset of the upcoming character
     */
    stopOffset: number;
    /**
     * The line number of the last line
     */
    stopLine: number;
    /**
     * The number of the last column
     */
    stopColumn: number;
}

/**
 * Convert tokens to AST nodes
 */
const token2ast: (tokens: string[], options?: Partial<ASTOptions> | undefined, initOffset?: number, initLine?: number, initColumn?: number, cursorStart?: number, cursorStop?: number) => ASTResult;
```
