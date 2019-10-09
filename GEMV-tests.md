| Compiler | Clang 9 | AOMP 0.6-5 | AOMP 0.6-5 | XL 16.1.1-3 | Cray 9.0 | GCC 9.1 | GCC |
|---|---|---|---|---|---|---|---|
| device | NV | AMD | NV | NV | NV | NV | AMD |
| case 1 | x | x | x | x | x | x | - |
| case 2 | x | x | x | x | x | x | - |
| case 3 | x | x | x | x | x | x | - |
| case 4 | x | x(0.7-3) | x | x | x | x | - |
| case 5 | x | x | x | x | x | x | - |
| case 6 | x | F | x | x | x | x | - |
| case 7 | x | F | x | x | x | x | - |

```
x pass
F fail
- not tested yet
```
AOMP fails case 4 and 7, [bug report](https://github.com/ROCm-Developer-Tools/aomp/issues/16)