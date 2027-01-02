## Darwin arm64 · Apple M1 (Virtual) · macos-15 · 3 visible CPUs

Fastest overall: **Lyren 22/27** · Blood 5/27 · Reference 0/27 (Lyren beats Blood 22/27, beats Reference 26/27).

6 timed runs after 1 warm-up(s). Times are median ± MAD in ms. Lower is better. Bold marks the fastest time.

Lyren `5ed0d832bb16` · Blood 0.0.26 · Apps `82b0bb255aa8`

Case | Fastest | Lyren | Blood | Reference | Blood / Lyren
--- | --- | ---: | ---: | ---: | ---:
`awk/tsv_sum` | **Lyren** | **9.556 ± 0.153** | 10.918 ± 0.173 | gawk 84.415 ± 1.108 | 1.14×
`awk/csv_errors` | **Lyren** | **15.535 ± 2.680** | 39.846 ± 0.548 | gawk 134.736 ± 7.330 | 2.56×
`diff/unified50k` | **Lyren** | **4.106 ± 0.045** | 4.474 ± 0.117 | diff 8.829 ± 0.107 | 1.09×
`du/tree_sb_1t` | **Lyren** | **9.541 ± 0.124** | 10.191 ± 0.060 | du 28.660 ± 4.415 | 1.07×
`du/tree_b_1t` | **Lyren** | **10.907 ± 1.360** | 11.596 ± 0.786 | du 25.333 ± 0.649 | 1.06×
`fd/tree_ext` | **Lyren** | **7.767 ± 0.197** | 8.492 ± 0.550 | fd 15.613 ± 0.644 | 1.09×
`fd/tree_match` | **Lyren** | **7.702 ± 0.059** | 8.155 ± 0.045 | fd 15.890 ± 0.086 | 1.06×
`grep/log_count_1t` | **Lyren** | **10.125 ± 0.066** | 10.785 ± 0.103 | rg 12.107 ± 0.082 | 1.07×
`grep/log_regex_1t` | **Lyren** | **20.539 ± 3.171** | 20.575 ± 0.843 | rg 62.929 ± 4.282 | 1.00×
`grep/tree_count_1t` | **Lyren** | **90.242 ± 1.817** | 90.792 ± 2.269 | rg 103.688 ± 1.622 | 1.01×
`hash/sha256_log50m` | **Blood** | 33.333 ± 0.909 | **31.561 ± 1.425** | sha256sum 189.371 ± 3.069 | 0.95×
`hash/sha256_batch` | **Blood** | 74.270 ± 5.231 | **69.190 ± 2.331** | sha256sum 421.688 ± 6.282 | 0.93×
`hash/blake3_log50m` | **Blood** | 44.912 ± 0.581 | **30.328 ± 0.494** | b3sum 41.395 ± 2.446 | 0.68×
`jq/ndjson_levels` | **Lyren** | **19.516 ± 0.225** | 26.552 ± 1.756 | jq 295.011 ± 9.918 | 1.36×
`jq/ndjson_select` | **Lyren** | **20.208 ± 0.476** | 25.903 ± 0.577 | jq 316.727 ± 5.099 | 1.28×
`jq/json_array_select` | **Lyren** | **20.744 ± 0.234** | 24.192 ± 0.725 | jq 286.378 ± 11.269 | 1.17×
`sed/log_sub` | **Lyren** | **19.179 ± 0.744** | 19.412 ± 0.869 | sed 186.929 ± 5.731 | 1.01×
`sed/log_delete` | **Lyren** | **17.346 ± 1.269** | 18.272 ± 1.203 | sed 171.062 ± 3.497 | 1.05×
`sed/log_filter` | **Lyren** | **9.126 ± 0.218** | 11.156 ± 0.228 | sed 92.088 ± 0.222 | 1.22×
`sed/log_ere_multi` | **Lyren** | **52.937 ± 1.728** | 73.893 ± 2.166 | sed 552.765 ± 17.464 | 1.40×
`sort/lex_1t` | **Lyren** | **51.594 ± 0.743** | 53.335 ± 0.503 | sort 180.872 ± 4.510 | 1.03×
`sort/numeric_1t` | **Lyren** | **11.262 ± 0.640** | 18.270 ± 1.957 | sort 253.309 ± 13.838 | 1.62×
`sort/unique_1t` | **Lyren** | **9.774 ± 0.364** | 18.077 ± 1.269 | sort 139.729 ± 2.522 | 1.85×
`sort/reverse_1t` | **Lyren** | **14.125 ± 1.203** | 16.254 ± 0.373 | sort 159.246 ± 11.779 | 1.15×
`wc/log_lines` | **Blood** | 8.378 ± 0.688 | **7.544 ± 0.491** | wc 24.872 ± 2.828 | 0.90×
`wc/log_chars` | **Lyren** | **6.032 ± 0.752** | 6.203 ± 0.968 | wc 6.395 ± 1.613 | 1.03×
`wc/tsv_words` | **Blood** | 13.446 ± 3.970 | **10.525 ± 2.807** | wc 47.754 ± 5.796 | 0.78×

Ratios above 1 favour the denominator.
