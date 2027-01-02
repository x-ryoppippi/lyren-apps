## Linux x86_64 · INTEL(R) XEON(R) PLATINUM 8573C · ubuntu-24.04 · 4 visible CPUs

Fastest overall: **Lyren 8/27** · Blood 18/27 · Reference 1/27 (Lyren beats Blood 8/27, beats Reference 23/27).

6 timed runs after 1 warm-up(s). Times are median ± MAD in ms. Lower is better. Bold marks the fastest time.

Lyren `5ed0d832bb16` · Blood 0.0.26 · Apps `82b0bb255aa8`

Case | Fastest | Lyren | Blood | Reference | Blood / Lyren
--- | --- | ---: | ---: | ---: | ---:
`awk/tsv_sum` | **Blood** | 11.636 ± 0.394 | **6.650 ± 0.055** | gawk 82.750 ± 0.186 | 0.57×
`awk/csv_errors` | **Lyren** | **11.499 ± 0.201** | 36.877 ± 0.063 | gawk 110.076 ± 0.326 | 3.21×
`diff/unified50k` | **Blood** | 3.090 ± 0.679 | **2.482 ± 0.111** | diff 7.892 ± 0.504 | 0.80×
`du/tree_sb_1t` | **Blood** | 10.513 ± 1.512 | **7.558 ± 0.183** | du 9.213 ± 0.102 | 0.72×
`du/tree_b_1t` | **Blood** | 9.785 ± 1.120 | **7.816 ± 0.338** | du 9.276 ± 0.197 | 0.80×
`fd/tree_ext` | **Blood** | 3.583 ± 0.456 | **2.712 ± 0.020** | fd 10.016 ± 0.548 | 0.76×
`fd/tree_match` | **Blood** | 3.166 ± 0.283 | **2.583 ± 0.044** | fd 9.614 ± 0.731 | 0.82×
`grep/log_count_1t` | **Blood** | 9.072 ± 0.317 | **4.689 ± 0.217** | rg 6.439 ± 0.172 | 0.52×
`grep/log_regex_1t` | **Blood** | 19.540 ± 3.190 | **15.975 ± 0.113** | rg 47.249 ± 0.074 | 0.82×
`grep/tree_count_1t` | **Blood** | 19.446 ± 0.091 | **16.651 ± 0.125** | rg 26.773 ± 0.094 | 0.86×
`hash/sha256_log50m` | **Blood** | 36.139 ± 0.124 | **31.041 ± 0.040** | sha256sum 145.171 ± 0.064 | 0.86×
`hash/sha256_batch` | **Blood** | 81.495 ± 1.866 | **69.949 ± 0.166** | sha256sum 326.855 ± 0.171 | 0.86×
`hash/blake3_log50m` | **b3sum** | 33.718 ± 1.934 | 17.412 ± 0.084 | **b3sum 9.774 ± 0.119** | 0.52×
`jq/ndjson_levels` | **Lyren** | **17.063 ± 0.431** | 20.595 ± 0.451 | jq 250.019 ± 0.739 | 1.21×
`jq/ndjson_select` | **Lyren** | **19.391 ± 1.346** | 23.744 ± 0.244 | jq 306.031 ± 0.525 | 1.22×
`jq/json_array_select` | **Lyren** | **19.523 ± 0.487** | 20.974 ± 0.284 | jq 360.231 ± 3.454 | 1.07×
`sed/log_sub` | **Blood** | 23.054 ± 0.165 | **15.962 ± 0.169** | sed 83.535 ± 0.181 | 0.69×
`sed/log_delete` | **Blood** | 22.591 ± 1.121 | **15.305 ± 0.631** | sed 78.739 ± 0.999 | 0.68×
`sed/log_filter` | **Blood** | 12.039 ± 0.188 | **6.468 ± 0.139** | sed 46.191 ± 0.219 | 0.54×
`sed/log_ere_multi` | **Lyren** | **63.132 ± 3.835** | 75.114 ± 0.158 | sed 427.282 ± 0.220 | 1.19×
`sort/lex_1t` | **Blood** | 72.629 ± 1.584 | **64.030 ± 0.987** | sort 139.860 ± 1.249 | 0.88×
`sort/numeric_1t` | **Lyren** | **14.949 ± 2.770** | 25.168 ± 1.621 | sort 229.440 ± 0.632 | 1.68×
`sort/unique_1t` | **Lyren** | **10.220 ± 0.436** | 18.696 ± 0.586 | sort 127.944 ± 1.506 | 1.83×
`sort/reverse_1t` | **Lyren** | **15.425 ± 3.245** | 16.457 ± 0.476 | sort 129.381 ± 0.821 | 1.07×
`wc/log_lines` | **Blood** | 4.608 ± 0.311 | **4.148 ± 0.093** | wc 4.727 ± 0.124 | 0.90×
`wc/log_chars` | **Blood** | 1.321 ± 0.273 | **0.605 ± 0.015** | wc 1.899 ± 0.052 | 0.46×
`wc/tsv_words` | **Blood** | 3.005 ± 0.289 | **2.085 ± 0.097** | wc 22.669 ± 0.245 | 0.69×

Ratios above 1 favour the denominator.
