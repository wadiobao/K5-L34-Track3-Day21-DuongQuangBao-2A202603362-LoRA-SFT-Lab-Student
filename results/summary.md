# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.18 | 0.13 | 1.00 | 948 | 9955 | live |
| base-tool-few | tool | few | 0.39 | 0.33 | 1.00 | 1917 | 10280 | live |
| base-sql-few | sql | few | 0.23 | 0.13 | 0.64 | 471 | 2164 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.97 | 1.00 | 1031 | 3046 | live |
| adapted-sql-few | sql | few | 0.23 | 0.13 | 0.94 | 471 | 2183 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.3333,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 10280,
  "adapted": 3046
 },
 "regression": {
  "contract": "sql",
  "base": 0.1333,
  "adapted": 0.1333,
  "delta": 0.0
 }
}
```
