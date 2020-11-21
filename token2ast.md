# token2ast

```ts
type ASTNodeBase<T, U> = {
    type: T;
    offset: number;
    line: number;
} & U;

type GlobNode = ASTNodeBase<'glob', {
    value: string;
}>;

type NumberNode = ASTNodeBase<'number', {
    value: string;
    suffix: string;
}>;

type WordNode = ASTNodeBase<'word', {
    value: string;
}>;

type SymbolNode = ASTNodeBase<'symbol', {
    value: string;
}>;

type SpanNode = ASTNodeBase<'span', {
    start: string;
    stop: string;
    body: readonly ASTNode[];
}>;

type ASTNode = GlobNode | NumberNode | WordNode | SymbolNode | SpanNode;

interface ASTOptions extends TokenizeOptions {
    spanSymbols: Map<string, string>;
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
}

/**
 * Convert tokens to AST nodes
 */
const token2ast: (tokens: string[], options?: Partial<ASTOptions> | undefined, initOffset?: number, initLine?: number, cursorStart?: number, cursorStop?: number) => ASTResult;
```
