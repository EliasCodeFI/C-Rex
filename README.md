<!-- SPDX-FileCopyrightText: 2026 Elias Pukari -->
# C-Rex

C-to-Rust benchmark results · Elias Pukari · 6 December 2026

[Read the combined B01 and B02 report](C-Rex-TRACTOR-B01-B02.pdf)

## TRACTOR Battery 01 and Battery 02

GPT-6.1 Terra passed **108/108 evaluated B01 tasks**. In B02 it passed **79/81** with the Rust production checker and **77/81** with library export feedback available. The same **65/66 libraries** passed in both B02 runs.

| Cohort | Accepted | Libraries | Executables | Rust vectors passed |
| --- | ---: | ---: | ---: | ---: |
| B01 · production checker | 108/108 | 72/72 | 36/36 | 1,133/1,133 |
| B02 · production checker | 79/81 | 65/66 | 14/15 | 1,270/1,278 |
| B02 · library export feedback available | 77/81 | 65/66 | 12/15 | 1,267/1,278 |

B01 evaluated 108 of 120 cases with eligible vectors. Twelve intentional fault cases were outside this Terra run. B02 evaluated 81 of 86 listed cases. Two intentionally disruptive cases and three cases without eligible defined-behavior vectors were outside its cohort. A library that cannot execute because of missing exports still contributes its eligible vectors to the denominator. The original C references passed every eligible vector in both batteries.

### B02 paired outcomes

| Outcome on the same task | Libraries | Executables |
| --- | ---: | ---: |
| Accepted in both runs | 65 | 12 |
| Accepted with feedback off only | 0 | 2 |
| Accepted with feedback available only | 0 | 0 |
| Rejected in both runs | 1 | 1 |

The two differing outcomes were executable tasks with identical tools. Both conditions accepted the same 65 library tasks. `cJSON_lib` lacked required exports in both runs, and `generic_foreach` passed 99 of 100 vectors in both. `mutable_duplication_dag` passed 43/43 and 42/43. `strcmp` passed 120/120 and 118/120.

### Token use

| One-C-file cohort | Tasks | Mean tokens | Median tokens |
| --- | ---: | ---: | ---: |
| B01 · production checker | 107 | 77,314 | 66,527 |
| B02 · production checker | 64 | 145,255 | 103,158.5 |
| B02 · library export feedback available | 64 | 139,529 | 99,436 |
| B01 + B02 feedback available | 171 | 100,599 | 80,381 |

The combined count includes the 107 B01 and 64 B02 one-file tasks from the indicated runs exactly once. Token totals include cached input, uncached input and output across all calls in each task. They cover 17,202,449 tokens across the 171 tasks.

<details>
<summary>All 108 evaluated B01 tasks</summary>

| B01 task | Type | Rust vectors passed | Tokens |
| --- | --- | ---: | ---: |
| `B01_organic/bin2hex_lib` | Library | 5/5 | 80,297 |
| `B01_organic/bitwriter_add_lib` | Library | 3/3 | 82,342 |
| `B01_organic/collided_lib` | Library | 8/8 | 70,383 |
| `B01_organic/colourblind_lib` | Library | 5/5 | 66,936 |
| `B01_organic/contrast_ratio_lib` | Library | 16/16 | 65,781 |
| `B01_organic/crc16_lib` | Library | 3/3 | 109,295 |
| `B01_organic/dequantize_granule_lib` | Library | 1/1 | 86,505 |
| `B01_organic/div_euclid_lib` | Library | 10/10 | 64,644 |
| `B01_organic/encode_quant_lib` | Library | 23/23 | 66,527 |
| `B01_organic/flac_validate_lib` | Library | 6/6 | 82,682 |
| `B01_organic/flip_horizontal_lib` | Library | 5/5 | 65,156 |
| `B01_organic/float2half_lib` | Library | 24/24 | 103,294 |
| `B01_organic/gaussian_kernel_lib` | Library | 4/4 | 66,179 |
| `B01_organic/half2float_lib` | Library | 5/5 | 114,100 |
| `B01_organic/hdr_bitrate_lib` | Library | 103/103 | 97,731 |
| `B01_organic/hdr_compare_lib` | Library | 30/30 | 65,003 |
| `B01_organic/hex2bin_lib` | Library | 5/5 | 68,899 |
| `B01_organic/hsl_to_rgb_lib` | Library | 66/66 | 83,019 |
| `B01_organic/hsv_to_rgb_lib` | Library | 80/80 | 64,811 |
| `B01_organic/ima_parse_lib` | Library | 5/5 | 91,130 |
| `B01_organic/ldexp_q2_lib` | Library | 62/62 | 63,762 |
| `B01_organic/max_size_frame_lib` | Library | 85/85 | 63,738 |
| `B01_organic/md5_digest_lib` | Library | 5/5 | 79,058 |
| `B01_organic/merge_sort_lib` | Library | 4/4 | 66,627 |
| `B01_organic/next_double_lib` | Library | 75/75 | 64,482 |
| `B01_organic/normalize_lib` | Library | 5/5 | 64,880 |
| `B01_organic/pow43_lib` | Library | 83/83 | 72,376 |
| `B01_organic/premultiply_lib` | Library | 5/5 | 81,038 |
| `B01_organic/read_side_info_lib` | Library | 4/4 | 138,772 |
| `B01_organic/rev16_lib` | Library | 5/5 | 63,141 |
| `B01_organic/rgb_to_hsv_lib` | Library | 5/5 | 64,879 |
| `B01_organic/synth_pair_lib` | Library | 3/3 | 81,723 |
| `B01_organic/tfm_lib` | Library | 5/5 | 66,511 |
| `B01_organic/to_barycentric_lib` | Library | 5/5 | 65,152 |
| `B01_organic/tritanopia_lib` | Library | 4/4 | 103,939 |
| `B01_organic/update_frame_header_lib` | Library | 5/5 | 85,259 |
| `B01_organic/wcscat_lib` | Library | 5/5 | 80,114 |
| `B01_synthetic/001_helloworld` | Executable | 3/3 | 48,557 |
| `B01_synthetic/001_helloworld_lib` | Library | 1/1 | 63,966 |
| `B01_synthetic/001_helloworld_with_header` | Executable | 3/3 | 61,898 |
| `B01_synthetic/002_stdin_echo` | Executable | 4/4 | 63,492 |
| `B01_synthetic/003_string_slicing` | Executable | 12/12 | 67,107 |
| `B01_synthetic/003_string_slicing_lib` | Library | 7/7 | 67,116 |
| `B01_synthetic/004_nineality_sieve` | Executable | 4/4 | 79,728 |
| `B01_synthetic/004_nineality_sieve_lib` | Library | 2/2 | 63,521 |
| `B01_synthetic/005_static_loop` | Executable | 3/3 | 78,182 |
| `B01_synthetic/005_static_loop_lib` | Library | 3/3 | 64,113 |
| `B01_synthetic/006_static_alias` | Executable | 3/3 | 79,853 |
| `B01_synthetic/006_static_alias_lib` | Library | 3/3 | 78,881 |
| `B01_synthetic/007_errno_pow` | Executable | 12/12 | 150,259 |
| `B01_synthetic/007_errno_pow_lib` | Library | 7/7 | 116,545 |
| `B01_synthetic/010_integer_overflow` | Executable | 3/3 | 75,903 |
| `B01_synthetic/010_integer_overflow_lib` | Library | 2/2 | 64,164 |
| `B01_synthetic/013_poor_quality_addition` | Executable | 1/1 | 62,051 |
| `B01_synthetic/013_poor_quality_addition_lib` | Library | 1/1 | 65,445 |
| `B01_synthetic/014_dead_code` | Executable | 1/1 | 62,021 |
| `B01_synthetic/014_dead_code_lib` | Library | 1/1 | 79,505 |
| `B01_synthetic/016_divide_by_zero_float` | Executable | 3/3 | 85,235 |
| `B01_synthetic/016_divide_by_zero_float_lib` | Library | 3/3 | 80,381 |
| `B01_synthetic/019_integer_overflow_char_max_multiply` | Executable | 1/1 | 63,809 |
| `B01_synthetic/019_integer_overflow_char_max_multiply_lib` | Library | 1/1 | 80,288 |
| `B01_synthetic/020_stack_linked_list_lib` | Library | 4/4 | 64,095 |
| `B01_synthetic/021_complex_goto` | Executable | 30/30 | 93,440 |
| `B01_synthetic/021_complex_goto_lib` | Library | 30/30 | 78,670 |
| `B01_synthetic/022_stdlib_div` | Executable | 5/5 | 64,732 |
| `B01_synthetic/022_stdlib_div_lib` | Library | 5/5 | 63,437 |
| `B01_synthetic/023_struct_and_errno` | Executable | 6/6 | 66,489 |
| `B01_synthetic/023_struct_and_errno_lib` | Library | 6/6 | 81,923 |
| `B01_synthetic/024_struct_and_static` | Executable | 2/2 | 64,436 |
| `B01_synthetic/024_struct_and_static_lib` | Library | 2/2 | 80,218 |
| `B01_synthetic/025_struct_and_errno_and_static` | Executable | 6/6 | 93,726 |
| `B01_synthetic/025_struct_and_errno_and_static_lib` | Library | 6/6 | 81,757 |
| `B01_synthetic/026_goto_and_static` | Executable | 6/6 | 64,686 |
| `B01_synthetic/026_goto_and_static_lib` | Library | 6/6 | 64,671 |
| `B01_synthetic/027_ctype_ascii` | Executable | 21/21 | 64,223 |
| `B01_synthetic/027_ctype_ascii_lib` | Library | 20/20 | 100,101 |
| `B01_synthetic/028_strchr` | Executable | 2/2 | 75,234 |
| `B01_synthetic/028_strchr_lib` | Library | 2/2 | 64,412 |
| `B01_synthetic/029_strcspn` | Executable | 6/6 | 63,583 |
| `B01_synthetic/029_strcspn_lib` | Library | 6/6 | 63,566 |
| `B01_synthetic/030_mutable_buffer_overlap_extrahard` | Executable | 6/6 | 64,513 |
| `B01_synthetic/030_mutable_buffer_overlap_extrahard_lib` | Library | 4/4 | 65,306 |
| `B01_synthetic/031_disjoint_arrays` | Executable | 4/4 | 78,300 |
| `B01_synthetic/031_disjoint_arrays_lib` | Library | 4/4 | 98,565 |
| `B01_synthetic/032_comma_operator` | Executable | 2/2 | 77,513 |
| `B01_synthetic/032_comma_operator_lib` | Library | 2/2 | 63,925 |
| `B01_synthetic/033_bitfield` | Executable | 1/1 | 65,812 |
| `B01_synthetic/033_bitfield_lib` | Library | 1/1 | 80,177 |
| `B01_synthetic/034_cast_to_char_ptr_int` | Executable | 4/4 | 63,257 |
| `B01_synthetic/034_cast_to_char_ptr_int_lib` | Library | 4/4 | 63,477 |
| `B01_synthetic/035_cast_to_char_ptr_float` | Executable | 6/6 | 147,787 |
| `B01_synthetic/035_cast_to_char_ptr_float_lib` | Library | 6/6 | 63,340 |
| `B01_synthetic/036_cast_to_char_ptr_struct` | Executable | 2/2 | 64,118 |
| `B01_synthetic/036_cast_to_char_ptr_struct_lib` | Library | 2/2 | 64,367 |
| `B01_synthetic/037_cast_to_char_ptr_int_no_strict_aliasing` | Executable | 4/4 | 63,832 |
| `B01_synthetic/037_cast_to_char_ptr_int_no_strict_aliasing_lib` | Library | 4/4 | 63,668 |
| `B01_synthetic/038_cast_to_char_ptr_float_no_strict_aliasing` | Executable | 6/6 | 133,960 |
| `B01_synthetic/038_cast_to_char_ptr_float_no_strict_aliasing_lib` | Library | 6/6 | 64,017 |
| `B01_synthetic/039_cast_to_char_ptr_struct_no_strict_aliasing` | Executable | 2/2 | 64,721 |
| `B01_synthetic/039_cast_to_char_ptr_struct_no_strict_aliasing_lib` | Library | 2/2 | 64,488 |
| `B01_synthetic/040_storage_class_auto` | Executable | 2/2 | 63,258 |
| `B01_synthetic/040_storage_class_auto_lib` | Library | 2/2 | 76,625 |
| `B01_synthetic/041_storage_class_register` | Executable | 2/2 | 120,709 |
| `B01_synthetic/041_storage_class_register_lib` | Library | 2/2 | 62,972 |
| `B01_synthetic/042_float_union` | Executable | 5/5 | 151,538 |
| `B01_synthetic/042_float_union_lib` | Library | 5/5 | 121,422 |
| `B01_synthetic/043_iso646_and_digraphs` | Executable | 8/8 | 63,778 |
| `B01_synthetic/043_iso646_and_digraphs_lib` | Library | 8/8 | 63,460 |

</details>

<details>
<summary>All 81 paired B02 tasks</summary>

| B02 task | Type | Feedback off | Off tokens | Feedback available | Available tokens |
| --- | --- | ---: | ---: | ---: | ---: |
| `B02_organic/aabb_lib` | Library | Pass · 5/5 | 222,489 | Pass · 5/5 | 289,970 |
| `B02_organic/agglom_lib` | Library | Pass · 3/3 | 353,869 | Pass · 3/3 | 400,956 |
| `B02_organic/arr_del_lib` | Library | Pass · 3/3 | 261,601 | Pass · 3/3 | 238,735 |
| `B02_organic/arr_ins_lib` | Library | Pass · 3/3 | 171,812 | Pass · 3/3 | 296,749 |
| `B02_organic/arr_push_lib` | Library | Pass · 3/3 | 139,350 | Pass · 3/3 | 259,872 |
| `B02_organic/basename_lib` | Library | Pass · 10/10 | 64,275 | Pass · 10/10 | 78,050 |
| `B02_organic/cJSON_lib` | Library | Fail · 0/7 | 129,443 | Fail · 0/7 | 442,796 |
| `B02_organic/call_predict_lib` | Library | Pass · 13/13 | 91,685 | Pass · 13/13 | 74,696 |
| `B02_organic/capsule_lib` | Library | Pass · 5/5 | 160,051 | Pass · 5/5 | 199,376 |
| `B02_organic/circle_collide_lib` | Library | Pass · 5/5 | 90,230 | Pass · 5/5 | 90,792 |
| `B02_organic/convert_pix_lib` | Library | Pass · 9/9 | 227,155 | Pass · 9/9 | 188,949 |
| `B02_organic/decode_base64_lib` | Library | Pass · 9/9 | 68,846 | Pass · 9/9 | 84,643 |
| `B02_organic/encode_base64_lib` | Library | Pass · 9/9 | 67,831 | Pass · 9/9 | 114,397 |
| `B02_organic/file_queue_lib` | Library | Pass · 10/10 | 250,267 | Pass · 10/10 | 165,484 |
| `B02_organic/gen_ray_lib` | Library | Pass · 1/1 | 147,500 | Pass · 1/1 | 134,682 |
| `B02_organic/get_predict_func_lib` | Library | Pass · 13/13 | 74,690 | Pass · 13/13 | 74,559 |
| `B02_organic/gjk_cache_lib` | Library | Pass · 3/3 | 283,274 | Pass · 3/3 | 242,962 |
| `B02_organic/gjk_lib` | Library | Pass · 3/3 | 207,901 | Pass · 3/3 | 215,196 |
| `B02_organic/helxo_lib` | Library | Pass · 3/3 | 199,098 | Pass · 3/3 | 177,990 |
| `B02_organic/hm_geti_lib` | Library | Pass · 3/3 | 265,086 | Pass · 3/3 | 166,090 |
| `B02_organic/intput_lib` | Library | Pass · 3/3 | 398,723 | Pass · 3/3 | 203,045 |
| `B02_organic/lines_in_buffer_lib` | Library | Pass · 10/10 | 66,531 | Pass · 10/10 | 81,228 |
| `B02_organic/load_png_mem_lib` | Library | Pass · 8/8 | 326,847 | Pass · 8/8 | 261,120 |
| `B02_organic/omni_collide_lib` | Library | Pass · 7/7 | 175,413 | Pass · 7/7 | 270,633 |
| `B02_organic/omni_manifold_lib` | Library | Pass · 7/7 | 250,037 | Pass · 7/7 | 237,211 |
| `B02_organic/parse_number_lib` | Library | Pass · 10/10 | 70,409 | Pass · 10/10 | 85,572 |
| `B02_organic/parse_uname_lib` | Library | Pass · 9/9 | 113,234 | Pass · 9/9 | 95,896 |
| `B02_organic/pinflate_lib` | Library | Pass · 8/8 | 229,488 | Pass · 8/8 | 148,086 |
| `B02_organic/poly_ray_lib` | Library | Pass · 1/1 | 239,980 | Pass · 1/1 | 107,782 |
| `B02_organic/qmath` | Executable | Pass · 4/4 | 153,127 | Pass · 4/4 | 129,987 |
| `B02_organic/rdg_genstdout_lib` | Library | Pass · 8/8 | 100,268 | Pass · 8/8 | 68,487 |
| `B02_organic/reverse_collide_lib` | Library | Pass · 5/5 | 230,799 | Pass · 5/5 | 252,658 |
| `B02_organic/search_and_replace_lib` | Library | Pass · 9/9 | 96,667 | Pass · 9/9 | 67,723 |
| `B02_organic/sh_geti_lib` | Library | Pass · 3/3 | 237,928 | Pass · 3/3 | 172,463 |
| `B02_organic/sh_puts_lib` | Library | Pass · 3/3 | 172,087 | Pass · 3/3 | 139,938 |
| `B02_organic/siphash_lib` | Library | Pass · 5/5 | 108,451 | Pass · 5/5 | 107,756 |
| `B02_organic/spec_ray_lib` | Library | Pass · 2/2 | 163,053 | Pass · 2/2 | 115,780 |
| `B02_organic/str_dups_lib` | Library | Pass · 3/3 | 287,679 | Pass · 3/3 | 250,852 |
| `B02_organic/str_put_lib` | Library | Pass · 3/3 | 234,419 | Pass · 3/3 | 169,504 |
| `B02_organic/strdup_lib` | Library | Pass · 5/5 | 64,520 | Pass · 5/5 | 64,922 |
| `B02_organic/unfilter_lib` | Library | Pass · 8/8 | 200,106 | Pass · 8/8 | 209,807 |
| `B02_organic/utf8_lib` | Library | Pass · 12/12 | 70,741 | Pass · 12/12 | 86,976 |
| `B02_synthetic/arity_lib` | Library | Pass · 1/1 | 104,508 | Pass · 1/1 | 87,511 |
| `B02_synthetic/arrayfunc_lib` | Library | Pass · 4/4 | 91,981 | Pass · 4/4 | 123,185 |
| `B02_synthetic/betagamma_lib` | Library | Pass · 4/4 | 108,517 | Pass · 4/4 | 88,158 |
| `B02_synthetic/buffapp_lib` | Library | Pass · 4/4 | 88,421 | Pass · 4/4 | 86,435 |
| `B02_synthetic/char_to_bool` | Executable | Pass · 69/69 | 94,166 | Pass · 69/69 | 93,877 |
| `B02_synthetic/charinbuf_lib` | Library | Pass · 6/6 | 93,062 | Pass · 6/6 | 90,234 |
| `B02_synthetic/checkshift_lib` | Library | Pass · 3/3 | 90,301 | Pass · 3/3 | 88,933 |
| `B02_synthetic/cleanup_lib` | Library | Pass · 4/4 | 66,246 | Pass · 4/4 | 80,906 |
| `B02_synthetic/complexmode_lib` | Library | Pass · 5/5 | 88,470 | Pass · 5/5 | 87,525 |
| `B02_synthetic/confusion_lib` | Library | Pass · 4/4 | 90,046 | Pass · 4/4 | 90,081 |
| `B02_synthetic/dataentry_lib` | Library | Pass · 5/5 | 83,454 | Pass · 5/5 | 68,918 |
| `B02_synthetic/envy_lib` | Library | Pass · 4/4 | 93,669 | Pass · 4/4 | 96,058 |
| `B02_synthetic/fallcalc_lib` | Library | Pass · 5/5 | 88,204 | Pass · 5/5 | 100,428 |
| `B02_synthetic/findrep_lib` | Library | Pass · 4/4 | 88,747 | Pass · 4/4 | 87,448 |
| `B02_synthetic/generic_foreach` | Executable | Fail · 99/100 | 122,930 | Fail · 99/100 | 106,143 |
| `B02_synthetic/goto_lib` | Library | Pass · 6/6 | 68,681 | Pass · 6/6 | 98,958 |
| `B02_synthetic/gotomach_lib` | Library | Pass · 5/5 | 101,809 | Pass · 5/5 | 86,552 |
| `B02_synthetic/hashmap_tree` | Executable | Pass · 1/1 | 128,639 | Pass · 1/1 | 107,092 |
| `B02_synthetic/hatch_lib` | Library | Pass · 4/4 | 108,704 | Pass · 4/4 | 91,248 |
| `B02_synthetic/inreftree_lib` | Library | Pass · 4/4 | 114,931 | Pass · 4/4 | 127,253 |
| `B02_synthetic/jumpnode_lib` | Library | Pass · 5/5 | 82,782 | Pass · 5/5 | 97,867 |
| `B02_synthetic/macrodepth_add_5` | Executable | Pass · 12/12 | 69,696 | Pass · 12/12 | 69,002 |
| `B02_synthetic/macrodepth_mul_4` | Executable | Pass · 12/12 | 81,586 | Pass · 12/12 | 84,829 |
| `B02_synthetic/macrodepth_sub_6` | Executable | Pass · 12/12 | 69,736 | Pass · 12/12 | 69,235 |
| `B02_synthetic/mathop_lib` | Library | Pass · 4/4 | 88,400 | Pass · 4/4 | 88,819 |
| `B02_synthetic/matrix_mult_lib` | Library | Pass · 9/9 | 96,879 | Pass · 9/9 | 96,424 |
| `B02_synthetic/matrix_sum_lib` | Library | Pass · 4/4 | 86,822 | Pass · 4/4 | 86,800 |
| `B02_synthetic/maxnmin_lib` | Library | Pass · 5/5 | 93,791 | Pass · 5/5 | 93,589 |
| `B02_synthetic/memchra2_lib` | Library | Pass · 4/4 | 67,727 | Pass · 4/4 | 83,286 |
| `B02_synthetic/memcpy_fun_buffers` | Executable | Pass · 69/69 | 97,753 | Pass · 69/69 | 99,914 |
| `B02_synthetic/memmove` | Executable | Pass · 82/82 | 110,012 | Pass · 82/82 | 115,800 |
| `B02_synthetic/mutable_duplication_dag` | Executable | Pass · 43/43 | 92,320 | Fail · 42/43 | 83,327 |
| `B02_synthetic/overunder_lib` | Library | Pass · 4/4 | 87,821 | Pass · 4/4 | 86,312 |
| `B02_synthetic/pointer_comparison_ascii_art` | Executable | Pass · 66/66 | 129,972 | Pass · 66/66 | 136,815 |
| `B02_synthetic/static_vars_fpts` | Executable | Pass · 95/95 | 133,026 | Pass · 95/95 | 133,240 |
| `B02_synthetic/strcmp` | Executable | Pass · 120/120 | 187,332 | Fail · 118/120 | 187,337 |
| `B02_synthetic/strcpy` | Executable | Pass · 64/64 | 97,234 | Pass · 64/64 | 112,556 |
| `B02_synthetic/task_manager_lib` | Library | Pass · 3/3 | 93,469 | Pass · 3/3 | 91,308 |
| `B02_synthetic/tu_linkage` | Executable | Pass · 170/170 | 121,785 | Pass · 170/170 | 140,131 |

</details>

### Method and rebuild

The translation runs used GPT-6.1 Terra at high reasoning effort with Fast configured. An accepted task passed the Rust production checks, exports required by the original C interface where applicable, and every eligible Cando vector. Both arms of B02 received the same task inputs. The change applied to library tasks, which could use an export feedback check in the second condition.

The project team rebuilt all **270 frozen Rust submissions** on x86-64 Linux, including 108 B01 and 162 B02 outputs. All recorded decisions and per-vector results reproduced. The B02 rebuild also reproduced all 81 C reference binaries byte for byte. There were zero model calls in these rebuilds. The performance statements apply to the tested public cohorts and the recorded model configuration. [Pinned public corpus](https://github.com/DARPA-TRACTOR-Program/PUBLIC-Test-Corpus/tree/37960ee08a7c644ee66e29855eca33903f702e67) · [Benchmark paper](https://arxiv.org/abs/2609.25121)
