Medians of 5 runs per cell. Ratio = main / build (above 1: faster than main).

- `bench/search/rfd2-large5.json`: 2026-11-30T04:43:17.105Z, harness ef838d1; builds base=28fd7c5, main=68d7036, rfd1=5fc002c, rfd2=ef838d1

### 1 worker

| model | distinct | main wall s | main CPU s | main RSS MB | base wall s | wall ratio | base CPU s | CPU ratio | base RSS MB | rfd1 wall s | wall ratio | rfd1 CPU s | CPU ratio | rfd1 RSS MB | rfd2 wall s | wall ratio | rfd2 CPU s | CPU ratio | rfd2 RSS MB |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| OrSet-fixed-f1 | 129,242 | 0.417 | 0.415 | 82 | 0.415 | 1.00x | 0.413 | 1.00x | 82 | 0.168 | 2.48x | 0.167 | 2.49x | 24 | 0.116 | 3.58x | 0.115 | 3.60x | 26 |
| OrSet-fixed-f4 | 524,832 | 1.76 | 1.76 | 314 | 1.77 | 1.00x | 1.76 | 1.00x | 314 | 0.627 | 2.81x | 0.625 | 2.81x | 84 | 0.423 | 4.17x | 0.422 | 4.17x | 78 |
| ReadRepair-fixed-f6 | 383,579 | 1.50 | 1.50 | 204 | 1.49 | 1.01x | 1.48 | 1.01x | 204 | 0.744 | 2.01x | 0.743 | 2.01x | 61 | 0.360 | 4.16x | 0.359 | 4.17x | 60 |
| LostUpdate-fixed-f6 | 420,646 | 1.24 | 1.24 | 201 | 1.23 | 1.01x | 1.23 | 1.01x | 201 | 0.568 | 2.18x | 0.567 | 2.18x | 55 | 0.344 | 3.60x | 0.343 | 3.61x | 57 |
| LeaseLock-fixed-f5 | 122,728 | 0.363 | 0.362 | 68 | 0.362 | 1.00x | 0.360 | 1.00x | 68 | 0.176 | 2.06x | 0.175 | 2.07x | 25 | 0.110 | 3.30x | 0.109 | 3.32x | 27 |
| **total** |  | 5.28 | 5.27 |  | 5.26 | 1.00x | 5.25 | 1.00x |  | 2.28 | 2.31x | 2.28 | 2.31x |  | 1.35 | 3.90x | 1.35 | 3.91x |  |

### 8 workers

| model | distinct | main wall s | main CPU s | main RSS MB | base wall s | wall ratio | base CPU s | CPU ratio | base RSS MB | rfd1 wall s | wall ratio | rfd1 CPU s | CPU ratio | rfd1 RSS MB | rfd2 wall s | wall ratio | rfd2 CPU s | CPU ratio | rfd2 RSS MB |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| OrSet-fixed-f1 | 129,242 | 0.165 | 0.681 | 119 | 0.163 | 1.01x | 0.669 | 1.02x | 119 | 0.076 | 2.16x | 0.449 | 1.52x | 155 | 0.052 | 3.15x | 0.321 | 2.12x | 134 |
| OrSet-fixed-f4 | 524,832 | 0.483 | 2.95 | 314 | 0.534 | 0.90x | 2.87 | 1.03x | 324 | 0.233 | 2.07x | 1.50 | 1.96x | 337 | 0.140 | 3.45x | 0.916 | 3.22x | 211 |
| ReadRepair-fixed-f6 | 383,579 | 0.351 | 2.08 | 210 | 0.412 | 0.85x | 2.05 | 1.02x | 219 | 0.197 | 1.78x | 1.40 | 1.49x | 228 | 0.114 | 3.09x | 0.732 | 2.85x | 151 |
| LostUpdate-fixed-f6 | 420,646 | 0.295 | 1.62 | 161 | 0.292 | 1.01x | 1.61 | 1.01x | 160 | 0.175 | 1.69x | 1.18 | 1.37x | 190 | 0.102 | 2.90x | 0.640 | 2.54x | 147 |
| LeaseLock-fixed-f5 | 122,728 | 0.128 | 0.481 | 74 | 0.126 | 1.01x | 0.480 | 1.00x | 74 | 0.063 | 2.03x | 0.366 | 1.32x | 106 | 0.041 | 3.10x | 0.224 | 2.15x | 101 |
| **total** |  | 1.42 | 7.82 |  | 1.53 | 0.93x | 7.68 | 1.02x |  | 0.744 | 1.91x | 4.90 | 1.60x |  | 0.449 | 3.17x | 2.83 | 2.76x |  |
