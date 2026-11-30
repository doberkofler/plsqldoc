# Third-Party Notices

## ANTLR PL/SQL Lexer

`PlSqlLexer.g4` and `src/plSqlLexerBase.ts` are derived from the ANTLR grammars-v4 PL/SQL grammar at commit [`f17fd2e22d6dc7abba8f25cb12df7e08a0dd0d15`](https://github.com/antlr/grammars-v4/tree/f17fd2e22d6dc7abba8f25cb12df7e08a0dd0d15/sql/plsql).

The upstream files are licensed under the Apache License 2.0. The grammar retains its original copyright and license header.

`src/plSqlLexerBase.ts` is retained verbatim from upstream and excluded from project linting and formatting.

Local grammar adaptations:

- Added the Antlr4ng import header required by generated TypeScript output.
- Alternative-quoted string delimiters follow Oracle's documented syntax. The upstream defect was reported as [antlr/grammars-v4#5029](https://github.com/antlr/grammars-v4/issues/5029) and fixed upstream in [antlr/grammars-v4#5030](https://github.com/antlr/grammars-v4/pull/5030); the local predicate is retained because it also rejects non-ASCII whitespace as the opening delimiter.
