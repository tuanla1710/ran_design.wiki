# LATUAN-1024QAM design D1

**Tag:** `LATUAN_1024QAM`  
**Author stamp:** `LATUAN`  
**Date:** 2026.10.19  
**Status:** design only. Do not implement from this revision.  
**Scope:** PDSCH and PUSCH. Both directions use `Qm = 10` and MCS table 4. A build that does only one direction does not meet this design.  
**Tree:** `sources/openairinterface5g-v26.w14` (ASN.1 `nr-rrc-17.3.0`, FHI 7.2, n79 FR1)

Future edits that implement this design use one stamp so they can be grepped and reverted on their own:

```text
LATUAN_1024QAM /* LATUAN YYYY.MM.DD */
```

Find them with:

```bash
grep -RIn LATUAN_1024QAM sources/openairinterface5g-v26.w14 configs/gnb docs/
```

Do not reuse `PORTING_AVX512_DL_OPTIMIZE`, `PORTING_AVX512_CPU`, `__PORTING_TM_MODE__`, or `__PORTING_E2E__` for this work.

---

## 1. What 1024QAM is

1024QAM puts 10 bits on one resource element (`Qm = 10`): 5 bits on I, 5 bits on Q, a 32×32 Gray constellation. 256QAM is `Qm = 8`.

Both directions in this design use one constellation and one MCS table.

| Direction | Who modulates | Who demodulates | How this tree selects the table |
|---|---|---|---|
| Downlink PDSCH | gNB | UE | Rel-17 `PDSCH-Config.mcs-Table-r17 = qam1024` (already in `nr-rrc-17.3.0`). DCI format 1_1, C-RNTI. |
| Uplink PUSCH | UE | gNB | Same table, index **5**, on CP-OFDM (transform precoder disabled). `PUSCH-Config.mcs-Table` in this ASN.1 has only `qam256` and `qam64LowSE`, so gNB and OAI UE select table 5 from the shared `latuan_1024qam` flag. DCI format 0_1, C-RNTI. |

TS 38.214 v17 and v18.3.0 define table 4 for PDSCH. They do not add a PUSCH `qam1024` enum. This design still requires PUSCH `Qm = 10`: the OAI gNB and the OAI UE both run table 5. A phone that does not implement that flag stays on its advertised UL table (256QAM or 64QAM) and is not given a `Qm = 10` grant.

Normative references:

- TS 38.211 modulation mapper for 1024QAM. Normalization is `1/sqrt(682)`. Levels on each axis are `±1, ±3, …, ±31`.
- TS 38.214 Table 5.1.3.1-4 (PDSCH MCS index table 4). Selected only when `PDSCH-Config.mcs-Table-r17 = qam1024` and the grant is DCI format 1_1 (or 1_3) with C-RNTI. DCI 1_0 stays on the 64QAM table.
- TS 38.214 Table 5.2.2.1-5 (CQI table 4). RRC name in this tree: `cqi-Table = table4-r17` (`nr-rrc-17.3.0.asn1`).
- TS 38.214 clause 5.1.3.2: on table 4, a new transmission uses `0 ≤ I_MCS ≤ 26`. Indices 27–31 are reserved retransmissions (same rule as 256QAM indices 28–31).
- TS 38.306 / 38.331 capability: `pdsch-1024QAM-FR1-r17` (full MIMO) or `pdsch-1024QAM-2MIMO-FR1-r17` (at most 2 layers while `Qm = 10`). A UE that sets one must not set the other, and must also support `pdsch-256QAM-FR1`. `scalingFactor-1024QAM-FR1-r17` is `f0p4`, `f0p75`, or `f0p8`; if absent, the data-rate scale is 1.
- TS 38.214 PTRS: when table 4 is in use, time density uses an extra MCS threshold (`ptrs-MCS4` is assumed, not configured).

Peak spectral efficiency on table 4 is **9.2578** bit/RE (MCS 26, `Qm = 10`, `R = 948/1024`). Peak on the 256QAM table is **7.4063** (MCS 27, `Qm = 8`, same code rate). The ratio is exactly **1.25**.

Rough AWGN SNR for a 10% BLER at the top of the table is about **36–40 dB**. The first 1024QAM row (MCS 23, `R = 805.5/1024`) is closer to **30–33 dB**. That is about 6 dB above the matching 256QAM point, because each axis has twice as many levels. A CQI 15 report on today’s CQI table 2 is still 256QAM. It does not mean the UE can take MCS 26 on table 4.

---

## 2. MCS table 4 (the numbers the code will store)

OAI stores `{Qm, R×10}` so a fractional rate such as 682.5 becomes `6825`. Table id in this design is **5** (0 = 64QAM, 1 = 256QAM, 2 = 64QAM low SE, 3/4 = PUSCH transform-precoding tables already used by `nr_get_Qm_ul`).

`Table_51314[32][2]` in `openair2/LAYER2/NR_MAC_COMMON/nr_mac_common.c`, from TS 38.214 Table 5.1.3.1-4:

| I_MCS | Qm | R×10 | bits/RE | Note |
|---:|---:|---:|---:|---|
| 0 | 2 | 1200 | 0.2344 | |
| 1 | 2 | 1930 | 0.3770 | |
| 2 | 2 | 4490 | 0.8770 | |
| 3 | 4 | 3780 | 1.4766 | |
| 4 | 4 | 4900 | 1.9141 | |
| 5 | 4 | 6160 | 2.4063 | |
| 6 | 6 | 4660 | 2.7305 | |
| 7 | 6 | 5170 | 3.0293 | |
| 8 | 6 | 5670 | 3.3223 | |
| 9 | 6 | 6160 | 3.6094 | |
| 10 | 6 | 6660 | 3.9023 | |
| 11 | 6 | 7190 | 4.2129 | |
| 12 | 6 | 7720 | 4.5234 | |
| 13 | 6 | 8220 | 4.8164 | |
| 14 | 6 | 8730 | 5.1152 | |
| 15 | 8 | 6825 | 5.3320 | |
| 16 | 8 | 7110 | 5.5547 | |
| 17 | 8 | 7540 | 5.8906 | |
| 18 | 8 | 7970 | 6.2266 | |
| 19 | 8 | 8410 | 6.5703 | |
| 20 | 8 | 8850 | 6.9141 | |
| 21 | 8 | 9165 | 7.1602 | |
| 22 | 8 | 9480 | 7.4063 | last 256QAM row |
| 23 | 10 | 8055 | 7.8662 | first 1024QAM row |
| 24 | 10 | 8530 | 8.3301 | |
| 25 | 10 | 9005 | 8.7939 | |
| 26 | 10 | 9480 | 9.2578 | highest new-tx MCS |
| 27 | 2 | 0 | reserved | |
| 28 | 4 | 0 | reserved | |
| 29 | 6 | 0 | reserved | |
| 30 | 8 | 0 | reserved | |
| 31 | 10 | 0 | reserved | |

Scheduler cap for this table is **26**, not 27. Today `gNB_scheduler_dlsch.c` uses `mcsTableIdx == 1 ? 27 : 28`. Table 5 must take the 26 branch.

CQI table 4, same `{Qm, R×10}` layout as `cqi_table2` in `gNB_scheduler_primitives.c` (TS 38.214 Table 5.2.2.1-5):

| CQI | Qm | R×10 |
|---:|---:|---:|
| 0 | 0 | 0 |
| 1 | 2 | 780 |
| 2 | 2 | 1930 |
| 3 | 2 | 4490 |
| 4 | 4 | 3780 |
| 5 | 4 | 6160 |
| 6 | 6 | 5670 |
| 7 | 6 | 6660 |
| 8 | 6 | 7720 |
| 9 | 6 | 8730 |
| 10 | 8 | 7110 |
| 11 | 8 | 7970 |
| 12 | 8 | 8850 |
| 13 | 8 | 9480 |
| 14 | 10 | 8530 |
| 15 | 10 | 9480 |

Only CQI 14 and 15 select `Qm = 10`. `get_mcs_from_cqi()` currently requires the MCS table index to equal the CQI table enum. Those numbers will not match (MCS idx 5 vs ASN.1 `table4-r17`, which is enum value 3). Map them explicitly. Do not compare the raw integers.

---

## 3. What this tree already has

Rel-17 ASN.1 is already compiled (`openair2/RRC/NR/MESSAGES/CMakeLists.txt` includes `nr-rrc-17.3.0`). These IEs exist and do not need an ASN.1 bump for downlink:

- `PDSCH-Config.mcs-Table-r17` = `qam1024`
- `PDSCH-Config.mcs-TableDCI-1-2-r17` = `qam1024` (out of scope; this DU schedules with DCI 1_1)
- `CSI-ReportConfig.cqi-Table` includes `table4-r17`
- `BandNR.pdsch-1024QAM-FR1-r17` and `pdsch-1024QAM-2MIMO-FR1-r17`
- `scalingFactor-1024QAM-FR1-r17`

`PUSCH-Config` in the same file has no `qam1024` choice. Uplink 1024QAM cannot be signaled to a phone with this ASN.1.

The running PHY stops at 256QAM:

| Piece | Where | Current limit |
|---|---|---|
| MCS lookup | `nr_get_Qm_dl` / `nr_get_code_rate_dl` | tables 0–2. No `Qm = 10`. |
| DL table select | `get_pdsch_mcs_table()` | reads `mcs_Table` only (`qam256` / `qam64LowSE`). Ignores `mcs_Table_r17`. |
| UL table select | `get_pusch_mcs_table()` | 256QAM or low SE. Transform precoding uses tables 3 and 4. |
| Dedicated RRC | `set_dl_mcs_table()` / `set_ul_mcs_table()` in `nr_radio_config.c` | writes `mcs_Table = qam256` from `pdsch_256QAM_FR1` / `pusch_256QAM`. |
| phy-test force | `gNB_scheduler_primitives.c` | if `force_256qam_off = 0`, forces 256QAM. |
| Modulator | `nr_modulation()` case 8, LUT from `nr_generate_modulation_table()` | byte LUT, 256 entries. `AssertFatal` on any other `Qm`. |
| Bit interleaver | `nr_rate_matching.c` case 8 (and the matching deinterleave) | AVX-512 path for `Qm = 8` only. |
| gNB UL LLR | `nr_ulsch_compute_llr`, `nr_ulsch_demodulation.c` | `QAM256_n1/n2/n3`. No 4th amplitude. |
| UE DL LLR | `nr_dlsch_llr()` case 8 | same three magnitudes (`dl_ch_mag`, `dl_ch_magb`, `dl_ch_magr`). |
| Coded-bit buffer | `dlsch.f` in `nr_dlsch_coding.c` | sized `N_RB * symbols * 12 * 8 * layers`. The `8` is `Qm`. |
| LDPC segments | `MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER 40` | sized for 256QAM MCS 27, `C ≈ 38` on 273 PRB, 1 layer. |
| Fronthaul | live conf `iq_width = 9` | 9-bit BFP. Enough for the current 256QAM runs. Too coarse to bring up 1024QAM on either direction. |
| UL MCS cap | `gNB_scheduler_ulsch.c` | `(mcs_table == 0 \|\| mcs_table == 2) ? 28 : 27`. Table 5 would be allowed up to 27, which is reserved (`R = 0`). Cap is **26**. |
| UL stats assert | same file, `DevAssert` on `mcs_table` | Accepts only 0, 1, or 3. Table 5 trips the assert. |
| UL stats array | `pusch_mcs_dist[8][2][32]` in `nr_mac_gNB.h` | Second index has room for two tables. Index 5 overruns it. Widen to `[8][6][32]`. |
| UL SNR map | `get_mcs_from_SINRx10()` | Implements table 0 only. A table-5 call logs an error and returns 28. |
| UL LLR staging | `GL_UL_STAT_MAX_LLR` in `gl_ul_statistics.c` | `273 * 12 * 14 * 8 * layers`. The `8` is `Qm`. |
| UL segments | `MAX_NUM_NR_ULSCH_SEGMENTS_PER_LAYER 34` | Short of the ~48 code blocks of a 273 PRB MCS 26 TB. |
| 2-layer UL | `nr_ulsch_demodulation.c` | `Qm > 6` uses `nr_ulsch_mmse_2layers()` then `nr_ulsch_compute_llr()`. Both stop at `Qm = 8`. |

nFAPI `qamModOrder` is a `uint8`. Value 10 fits. No FAPI struct change.

---

## 4. Design choices

1. **Both directions, one table.** PDSCH and PUSCH (CP-OFDM, transform precoder disabled) use `Table_51314`, index **5**, max new-tx MCS **26**, `Qm = 10` from MCS 23 upward. DCI 1_0 and DCI 0_0 stay on table 0.
2. **One compile gate.** `--latuan-1024qam` sets `LATUAN_1024QAM=1` on the gNB and on the OAI UE. Default remains 0 so a normal build is bit-identical to today. Keep the old `Qm = 8` code under `#else`.
3. **One runtime gate for both.** `latuan_1024qam = 1` turns on DL and UL together. `0` leaves both on the current 256QAM path (`force_256qam_off = 0`). There is no DL-only setting in this design.
4. **Bring-up MCS cap is 22 on both.** That is the last `Qm = 8` row of table 4. Raise `dl_max_mcs` and `ul_max_mcs` together, one step at a time: 23, 24, 25, 26. Do not advance one direction while the other is still failing.
5. **Fronthaul for bring-up is 16-bit IQ** (`iq_width = 16`) on DL and UL data eAxC. After MCS 26 is clean in both directions, try 14, then 12. Do not start from 9.
6. **Layer policy, both directions.** Rank 1 first. Rank 4 only after rank 1 MCS 26 is clean on that direction. If the UE only sets `pdsch-1024QAM-2MIMO-FR1-r17`, DL rank stays ≤ 2 while `Qm = 10`. UL rank follows the same cap for this design so the two directions stay matched.
7. **PTRS.** Add the table-4 time-density branch in `set_dl_ptrs_values()` and the matching UL PTRS path. First phy-test keeps PTRS off and DMRS `pos1` on both. Do not add a denser DMRS pattern until BLER says the equalizer needs it.

Out of scope: DCI 1_2 / 0_2, MBS, FR2, DFT-s-OFDM 1024QAM. Transform precoding stays disabled for every 1024QAM grant.

---

## 5. Downlink design

### 5.1 RRC and MAC

`set_dl_mcs_table()` grows a second check, in this order:

1. FR1 and `pdsch-1024QAM-FR1-r17` or `pdsch-1024QAM-2MIMO-FR1-r17`, and `latuan_1024qam ≥ 1`, and not `force_256qam_off`: set `mcs-Table-r17 = qam1024`. Leave legacy `mcs-Table` unset (the Rel-17 selector replaces it for DCI 1_1).
2. Else keep today’s `pdsch-256QAM-FR1` → `mcs-Table = qam256` path.

`get_pdsch_mcs_table()` must see both pointers. For DCI 1_1 and C-RNTI, `mcs-Table-r17 = qam1024` returns table index **5** before the `qam256` test. DCI 1_0 still returns 0.

`CSI-ReportConfig.cqi-Table = table4-r17` whenever table 5 is selected. Add `cqi_table4[16][2]` from §2. `get_mcs_from_cqi()` maps `(mcsTableIdx == 5, cqi enum table4-r17)` onto that array.

`gNB_scheduler_dlsch.c` max index:

| `mcsTableIdx` | max I_MCS |
|---:|---:|
| 1 (256QAM) | 27 |
| 5 (1024QAM) | 26 |
| other | 28 |

phy-test (`gNB_scheduler_primitives.c`): when `latuan_1024qam = 1` and `force_256qam_off = 0`, force `mcs-Table-r17` instead of `mcs-Table = qam256`.

OAI UE (`get_dlsch_mcs_table()` in `nr_ue_procedures.c`) must read `mcs-Table-r17` and return 5 for DCI 1_1 / C-RNTI. Today it only looks at `mcs_Table`.

Log line on every DL grant: `LATUAN_1024QAM DL mcsTable=5 Imcs=%d Qm=%d`. A 1024QAM PDSCH shows `Qm 10`.

### 5.2 Modulator

In `nr_gen_mod_table.c`, follow the 256QAM pattern (`val = 32768`, times `sqrt2` so I and Q share the unit power):

```text
amp = (1-2*b0) * (16 - (1-2*b2) * (8 - (1-2*b4) * (4 - (1-2*b6) * (2 - (1-2*b8)))))
I   = amp * 32768 * (1/sqrt(682)) * (1/sqrt(2))
```

Q uses bits `b1, b3, b5, b7, b9`. LUT is `int32_t nr_1024qam_mod_table[1024]` (one symbol per 10-bit index). Peak magnitude is about 27500, inside int16. Do not build a 256-entry byte LUT; 10 does not divide 8.

`nr_modulation()` case 10 unpacks 10-bit groups the way case 6 unpacks 6-bit groups, then looks up the LUT. `length` is still in bits.

LLR slicer amplitudes, same convention as `QAM256_n1` (`2^15 * k / sqrt(682)`, no extra `sqrt2`):

| Symbol | Meaning | Approx. Q15 |
|---|---|---:|
| `QAM1024_n1` | `16/sqrt(682)` | 20076 |
| `QAM1024_n2` | `8/sqrt(682)` | 10038 |
| `QAM1024_n3` | `4/sqrt(682)` | 5019 |
| `QAM1024_n4` | `2/sqrt(682)` | 2510 |

Confirm the four constants against the generated LUT before using them in the LLR (the modulator’s extra `1/sqrt(2)` must not be applied twice).

### 5.3 Coding, buffers, LLR

- `nr_rate_matching.c`: case `Qm = 10` interleave and deinterleave. A scalar loop is acceptable for D1; AVX-512 can follow once BLER matches the scalar path. LDPC itself does not change.
- `dlsch.f` allocation and the matching `free16`: replace the hardcoded `8` with `10` when `LATUAN_1024QAM` is on. 256QAM grants still fit in the larger buffer.
- `MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER`: 40 covers `C ≈ 38` at 256QAM MCS 27. MCS 26 of table 4 is 1.25× the information bits, so `C ≈ 48` on 273 PRB, 1 layer, 14 symbols. Raise this cap and `MAX_NUM_NR_ULSCH_SEGMENTS_PER_LAYER` (today 34) to **50** in the same change. Re-check the `C > MAX * layers` assert in `nr_dlsch_encoding()` and `nr_ulsch_decoding()` on a full-band MCS 26 TB before any RU test.
- UE PDSCH LLR (`nr_dlsch_llr`, and the magnitude setup near `mod_order == 8` in `nr_dlsch_demodulation.c`): case 10, fourth magnitude buffer.
- gNB PDSCH TX path (`nr_dlsch.c`, scrambling, layer map) is already `Qm`-generic once modulation and interleaving accept 10.

### 5.4 PTRS and stats

`set_dl_ptrs_values()`: when `mcsTable == 5`, apply the table-4 thresholds from TS 38.214 5.1.6.3 (`ptrs-MCS4` assumed). Until that branch exists, phy-test should run with PTRS off so a missing threshold cannot drop PT-RS or assert.

MAC/PHY stats already print `Qm`. No new counter is required. `dlsch_errors` and BLER stay the pass criteria.

---

## 6. Uplink design

Same constellation, same table, same MCS cap as downlink. The gNB receives it. The OAI UE transmits it. Both binaries carry `LATUAN_1024QAM`.

### 6.1 MAC and the UE grant

`get_pusch_mcs_table()` returns **5** when all of these hold:

- `latuan_1024qam = 1`
- transform precoder disabled (CP-OFDM)
- DCI format 0_1
- C-RNTI or phy-test

Transform precoding keeps tables 3 and 4. If a conf asks for 1024QAM and transform precoding together, refuse the grant and log `LATUAN_1024QAM UL refused: transform precoder enabled`.

`PUSCH-Config.mcs-Table` cannot carry `qam1024` in `nr-rrc-17.3.0`. Do not invent an enum value on the wire. The gNB and the OAI UE both read `latuan_1024qam` and call `get_pusch_mcs_table()` so the DCI MCS index and the PUSCH `Qm` match. phy-test has no UE capability; extend the existing synthetic UL cap in `nr_phytest_ul_mcs_uecap()` so table 5 is selected there too.

`gNB_scheduler_ulsch.c`:

| `mcs_table` | max I_MCS |
|---:|---:|
| 0 or 2 | 28 |
| 1 or 3 | 27 |
| 5 | **26** |

`ul_max_mcs` starts at 22 and is raised with `dl_max_mcs`.

`DevAssert(current_BWP->mcs_table == 0 \|\| ... == 1 \|\| ... == 3)` must also accept 5, or the first UL grant aborts the DU.

`pusch_mcs_dist[8][2][32]` becomes `pusch_mcs_dist[8][6][32]` so table index 5 is a real slot. Update every reader of that array.

`get_mcs_from_SINRx10()` today returns 28 for any table other than 0. Add a table-5 row map whose top entry is MCS 26, with the same ~6 dB shift versus the 256QAM curve (MCS 23 near 30 dB, MCS 26 near 36–40 dB, before the MIMO offset already in that function). Until that map exists, phy-test UL uses the fixed `ul_max_mcs` path (`harq_round_max == 1` must not call the table-0 function for table 5).

OAI UE `nr_ue_scheduler.c` already takes `mcs_table` from `get_pusch_mcs_table()` and sets `qam_mod_order` from `nr_get_Qm_ul()`. Once those two return 10, UE TX follows the shared modulator.

Log line on every UL grant: `LATUAN_1024QAM UL mcsTable=5 Imcs=%d Qm=%d`.

### 6.2 PHY

Shared with downlink, so one LUT and one `nr_modulation()` case 10 serve PDSCH TX and PUSCH TX.

gNB receive path, all required for UL `Qm = 10`:

- `nr_ulsch_channel_compensation()`: fourth magnitude `ul_ch_magd` from `QAM1024_n4`, next to `QAM256_n1/n2/n3`.
- `nr_ulsch_compute_llr()`: case 10, five bits per axis, using `ul_ch_maga` through `ul_ch_magd`.
- 1 layer: that LLR function is the decoder input. This is the first UL test.
- 2 layers and `Qm > 6`: code already calls `nr_ulsch_mmse_2layers()` and then `nr_ulsch_compute_llr()`. Both must accept `Qm = 10` and the fourth magnitude. Do not leave `mmse_2layers` assuming three thresholds.
- `nr_ulsch_compute_ML_llr()` stays on `Qm ≤ 6`. 1024QAM does not use it.
- `nr_ulsch_decoding.c`: segment cap 50, same TB size rule as downlink. `qam_mod_order` is already copied into the TB parameters.
- `GL_UL_STAT_MAX_LLR`: change the hardcoded `8` to `10` under the flag (`273 * 12 * 14 * 10 * layers`). A MCS 26 UL TB will otherwise drop LLRs in the statistics path and can fault the staging buffer.

UE receive path for PDSCH is §5.3. UE transmit path is `nr_ulsch_ue.c` calling `nr_modulation(..., mod_order, ...)`. No second LUT.

### 6.3 What “both” means on a phone

DL can be standard Rel-17 when the phone sets `pdsch-1024QAM-FR1-r17`. UL `Qm = 10` is sent only to an OAI UE with `latuan_1024qam = 1`. Any other UE keeps PUSCH on table 0 or 1. A log line `LATUAN_1024QAM UL` with `Qm 10` toward a phone is a failed test.

---

## 7. Files to touch when implementation starts

Only these. Each edit carries the `LATUAN_1024QAM` stamp.

| File | Change |
|---|---|
| `openair2/LAYER2/NR_MAC_COMMON/nr_mac_common.c` | `Table_51314`; `nr_get_Qm_*` / `nr_get_code_rate_*` case 5; `get_pdsch_mcs_table` / `get_pusch_mcs_table` |
| `openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c` | DL `mcs-Table-r17` from the UE cap; UL table 5 from `latuan_1024qam` |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c` | DL max MCS 26; rank cap when `Qm = 10` |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_ulsch.c` | UL max MCS 26; `DevAssert` allows table 5; refuse 1024QAM if transform precoding is on |
| `openair2/LAYER2/NR_MAC_gNB/nr_mac_gNB.h` | `pusch_mcs_dist[8][6][32]` |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_primitives.c` | CQI table 4; `get_mcs_from_cqi`; `get_mcs_from_SINRx10` table 5; phy-test force for DL and UL |
| `openair2/LAYER2/NR_MAC_UE/nr_ue_procedures.c` | `get_dlsch_mcs_table()` returns 5 from `mcs-Table-r17` |
| `openair2/LAYER2/NR_MAC_UE/nr_ue_scheduler.c` | PUSCH table 5 from the same `get_pusch_mcs_table()` |
| `openair2/GNB_APP/gnb_paramdef.h`, `gnb_config.c`, UE config | `latuan_1024qam` on both binaries |
| `openair1/PHY/NR_REFSIG/nr_gen_mod_table.c`, `nr_mod_table.h` | 1024-entry LUT |
| `openair1/PHY/MODULATION/nr_modulation.c` | case 10 |
| `openair1/PHY/impl_defs_top.h` | `QAM1024_n1` … `QAM1024_n4` |
| `openair1/PHY/CODING/.../nr_rate_matching.c` | interleave and deinterleave case 10 |
| `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` | `dlsch.f` sized for `Qm = 10` |
| `openair1/PHY/NR_TRANSPORT/nr_ulsch_decoding.c` | UL segment cap 50 |
| `openair1/PHY/NR_UE_TRANSPORT/nr_ulsch_ue.c` | PUSCH TX uses case 10 of the shared modulator |
| `common/utils/nr/nr_common.h` | DL and UL segment caps 50 |
| `common/utils/gl_ul_statistics.c` | `GL_UL_STAT_MAX_LLR` uses `Qm = 10` |
| `openair1/PHY/NR_UE_TRANSPORT/nr_dlsch_demodulation.c` | PDSCH LLR case 10 |
| `openair1/PHY/NR_TRANSPORT/nr_ulsch_llr_computation.c`, `nr_ulsch_demodulation.c` | PUSCH LLR case 10, fourth magnitude, `mmse_2layers` accepts `Qm = 10` |
| `configs/gnb/` | three new confs in §8 (TM DL, TM UL, E2E). Do not edit the live 256QAM files |

Build option lives next to the existing DU CMake flags (`LATUAN_1024QAM`).

---

## 8. Configuration guide

Two run modes, selected the same way as today in `configs/gnb/env/oai_gnb_fhi72_env.conf`. Copy templates. Do not edit the live 256QAM files (`002.gnb.sa.tm...dl.256qam.conf`, `...ul.256qam.conf`, `002.gnb.sa.e2e.band79.100mhz.273.fhi72.4x4.conf`).

| | Test mode (phy-test) | E2E mode |
|---|---|---|
| What it is | Fixed MCS, no phone, no AMF. One direction per conf, because the slot map is DL-only or UL-only | Live SA attach. DL and UL scheduled together |
| `DEPLOY_PROFILE` | `monolithic-tm` | `monolithic-e2e` |
| `MODE_IDX` | `2` (`--phy-test`) | `3` (no `--phy-test`) |
| Conf name | `002.gnb.sa.tm.band79.100mhz.273.fhi72.4x4.dl.1024qam.conf` and `...ul.1024qam.conf` | `002.gnb.sa.e2e.band79.100mhz.273.fhi72.4x4.1024qam.conf` |
| Copy from | the matching 100 MHz 4×4 256QAM TM conf | `002.gnb.sa.e2e.band79.100mhz.273.fhi72.4x4.conf` |
| MCS source | `tm_mode.dl_mcs` / `tm_mode.ul_mcs`. CLI `-m` / `-t` overrides `tm_mode` if both are set, so they must match | `MACRLCs.dl_max_mcs` / `ul_max_mcs` (AMC). No `tm_mode` block |
| UE | Keysight (DL) or VSG (UL). No OAI UE required for the first air check | OAI UE with the same `latuan_1024qam` for UL `Qm = 10`. A phone is DL-only unless it advertises `pdsch-1024QAM-FR1-r17` |

`latuan_1024qam = 1` is set in every 1024QAM conf, test and E2E, so the binary arms both PDSCH and PUSCH. Test mode still runs one direction at a time. E2E runs both.

Shared gNB fields, all three confs:

```text
latuan_1024qam        = 1;     # PDSCH table 5 and PUSCH table 5
force_256qam_off      = 0;
force_UL256qam_off    = 0;
```

Fronthaul, all three confs, data eAxC. PRACH stays 16 as in the current templates:

```text
ru_config = {
  iq_width       = 16;    # bring-up. 14 then 12 only after MCS 26 is clean
  iq_width_prach = 16;
};
```

PTRS off. DMRS additional position stays `pos1`. Transform precoder disabled. On table 5 the highest new-transmission MCS is **26**. Do not copy `dl_mcs = 27` or `dl_max_mcs = 27` from the 256QAM templates: index 27 on table 5 is reserved.

MCS profiles. Pick one row and put that number in the fields for the mode you start. Move down a row only after that row passes on the direction you are running.

| Profile | MCS | Qm on table 5 | Use |
|---|---:|---:|---|
| `mcs22` | 22 | 8 | Prove table 5 before any 1024QAM symbol |
| `mcs23` | 23 | 10 | First 1024QAM row |
| `mcs26` | 26 | 10 | Peak row |

### 8.1 Test mode — downlink

Env (`oai_gnb_fhi72_env.conf`):

```text
DEPLOY_PROFILE=monolithic-tm
MODE_IDX=2
GNB_CONF=/etc/oai-gnb/conf/002.gnb.sa.tm.band79.100mhz.273.fhi72.4x4.dl.1024qam.conf
DU_EXTRA_ARGS=
```

Leave `DU_EXTRA_ARGS` empty. This tree loads MCS and the slot bitmap from `tm_mode`, and a CLI `-m` would override it.

gNB fields that differ from the E2E conf (same as the current DL 256QAM TM template):

```text
do_CSIRS     = 0;
do_SRS       = 0;
disable_harq = 1;
```

`tm_mode` for profile `mcs22`, rank 1. `dl_mcs` becomes 23 then 26 on later runs. Rank 4 is `dl_tx_eaxc_mask = 15` only after rank 1 MCS 26 is clean.

```text
tm_mode = {
  link_direction          = "dl";
  uecap_file              = "/etc/oai-gnb/conf/uecap_ports4.xml";
  pdcch_enabled           = 0;
  ssb_rate_match          = 1;
  independent_stream_mode = 1;
  dl_tx_eaxc_mask         = 1;     # rank 1: eAxC 0. Rank 4: 15
  dl_mcs                  = 22;    # profile mcs22 | mcs23 | mcs26. Never 27
  dl_bw                   = 273;
  dl_bitmap               = 7;     # DDSUU slots 0,1,2
};
```

DU log must show `link_direction=dl`, phy-test `-m 22 -M 273 --D 7`, and `LATUAN_1024QAM DL mcsTable=5`. `Qm` is 8 at MCS 22 and 10 at MCS 23 and 26.

### 8.2 Test mode — uplink

Same env, with the UL conf:

```text
GNB_CONF=/etc/oai-gnb/conf/002.gnb.sa.tm.band79.100mhz.273.fhi72.4x4.ul.1024qam.conf
```

`tm_mode` for profile `mcs22`, 1 layer. `ul_mcs` steps 22 → 23 → 26 with the DL profile, not ahead of it.

```text
tm_mode = {
  link_direction = "ul";
  uecap_file     = "/etc/oai-gnb/conf/uecap_ports4.xml";
  pdcch_enabled  = 0;
  ssb_rate_match = 1;
  dl_mcs         = 0;
  dl_bw          = 0;
  dl_bitmap      = 0;
  ul_mcs         = 22;     # profile mcs22 | mcs23 | mcs26. Never 27
  ul_bw          = 273;
  ul_bitmap      = 24;     # DDSUU slots 3,4
};
```

DU log must show `link_direction=ul`, phy-test `-t 22 -T 273 -U 24`, and `LATUAN_1024QAM UL mcsTable=5`. The gNB is the receiver. The stimulus is the VSG, or an OAI UE built with `LATUAN_1024QAM` and `latuan_1024qam = 1`. A phone is not the UL transmitter in this mode.

### 8.3 E2E mode — DL and UL together

Env:

```text
DEPLOY_PROFILE=monolithic-e2e
MODE_IDX=3
GNB_CONF=/etc/oai-gnb/conf/002.gnb.sa.e2e.band79.100mhz.273.fhi72.4x4.1024qam.conf
```

No `--phy-test`. No `tm_mode` block. AMF and the UE attach as on the current 100 MHz E2E conf. Keep that conf’s SSB, CORESET0, `min_rxtxtime`, and `min_grant_prb`. Change only the 1024QAM knobs:

```text
do_CSIRS           = 1;
do_SRS             = 1;
disable_harq       = 0;
latuan_1024qam     = 1;
force_256qam_off   = 0;
force_UL256qam_off = 0;
```

MAC, profile `mcs22`. Raise `dl_max_mcs` and `ul_max_mcs` together (23, then 26). Keep the current BLER window so AMC cannot sit on MCS 26 through errors:

```text
MACRLCs = ({
  dl_bler_target_upper = .05;
  dl_bler_target_lower = .03;
  ul_bler_target_upper = .15;
  ul_bler_target_lower = .05;
  dl_max_mcs           = 22;
  ul_max_mcs           = 22;
  dl_min_mcs           = 0;
  ul_min_mcs           = 0;
  ulsch_max_frame_inactivity = 0;
});
```

CSI uses CQI table 4 (`table4-r17`) when `latuan_1024qam = 1`. DL `Qm = 10` is scheduled only when reported CQI is 14 or 15 and `dl_max_mcs` allows it. UL `Qm = 10` is scheduled only for an OAI UE that was started with `latuan_1024qam = 1`. A phone that lacks `pdsch-1024QAM-FR1-r17` stays on the 256QAM DL table even if this conf sets the flag.

OAI UE, same profile as the gNB:

```text
latuan_1024qam = 1;
```

### 8.4 What not to mix

| Mistake | What happens |
|---|---|
| `MODE_IDX=2` with the E2E conf | phy-test runs without `tm_mode` MCS, or with the E2E AMC caps, and the Keysight bitmap is wrong |
| `MODE_IDX=3` with a TM conf | SA attach with `do_CSIRS = 0` and `disable_harq = 1` |
| `dl_mcs = 27` or `dl_max_mcs = 27` while `latuan_1024qam = 1` | Table 5 index 27 is reserved. New-tx peak is 26 |
| CLI `-m 27` left over from the 256QAM service drop-in | CLI wins over `tm_mode`, so the conf profile is ignored |
| `iq_width = 9` copied from the 256QAM template | 1024QAM bring-up is 16-bit IQ |
| UL `Qm 10` toward a phone | The phone has no PUSCH 1024QAM IE in this ASN.1 |

---

## 9. Deploy steps

Do these in order. Stop if a step fails. The 256QAM conf that produced the E2E ~908 Mbit/s point stays untouched as the rollback.

1. **Branch both binaries, not the live conf.** `LATUAN_1024QAM` on `oai-du` and on `nr-uesoftmodem`. A build without the flag must still pass the current TM3.1a check: MCS 27, `Qm 8`, RI 1, 273 PRB, L1 about 1259 Mbit/s, `dlsch_errors = 0`, and the current UL phy-test still decodes `Qm ≤ 8`.
2. **Add the three confs in §8.** Install the one you are about to run as `GNB_CONF`, and set `DEPLOY_PROFILE` / `MODE_IDX` for that mode. Start with test-mode DL profile `mcs22`, then test-mode UL profile `mcs22`, then E2E profile `mcs22`.
3. **RU.** Confirm the O-RU accepts `iq-bitwidth` 16 on downlink and uplink data. PRACH is already 16. If M-plane overwrites `iq_width`, set 16 there too. Restart the RU so the section-type header carries 16.
4. **Restart the stack for the selected mode.** Test mode: `oai-gnb-env` and `oai-du` only. E2E: same, plus the AMF path already used by `monolithic-e2e`. Restart the CU when the DL `mcs-Table-r17` IE is produced in the CU. For E2E UL, the UE binary must be the `LATUAN_1024QAM` build before any `Qm = 10` grant.
5. **Rollback** is the previous `GNB_CONF`, `MODE_IDX`, and `DEPLOY_PROFILE`, plus binaries built without the flag. `latuan_1024qam = 0` clears DL and UL together.

---

## 10. Test steps

### 10.1 Host tests, before the RU

| ID | What | Pass |
|---|---|---|
| T0 | LUT unit check: all 1024 points, average power matches the 256QAM table within 0.2 dB, peak sample absolute value `< 32767`, adjacent I levels differ by `2/sqrt(682)` after removing the shared `1/sqrt(2)` | no assert, energy match |
| T1 | `dlschsim` / `dlsim` AWGN, table 5, MCS 22, 26, 27 | MCS 22 BLER matches a 256QAM MCS 27 run at the same SNR. MCS 26 reaches BLER `< 10%` near 36–40 dB and BLER `0` about 3 dB higher. MCS 27 does not allocate a new TBS |
| T2 | `ulsim`, 1 layer, transform precoder off, table 5, MCS 22 then 26 | Same BLER shape as T1. Log `Qm` is 8 then 10. CRC passes at the high-SNR point |
| T3 | Full-band TBS, both codecs: 273 PRB, 14 symbols, 1 layer, MCS 26, then 4 layers | `nr_dlsch_encoding` and `nr_ulsch_decoding` stay within `C ≤ 50 * layers` |
| T4 | Build **without** `LATUAN_1024QAM` | DL TM3.1a still MCS 27 / `Qm 8` / ~1259 Mbit/s. UL phy-test still `Qm ≤ 8` and CRC OK |

### 10.2 Test mode, DL conf then UL conf

Use §8.1 and §8.2. One profile per run (`mcs22`, then `mcs23`, then `mcs26`), same profile on the DL conf and the UL conf before moving to the next profile. Record, for each direction: MCS, Qm, rank, PRB, L1 Mbit/s, CRC/BLER. DL reference is the 2026-10-19 TM3.1a-dlopt row (MCS 27, Qm 8, RI 1, 273 PRB, L1 ~1259 Mbit/s, errors 0). UL reference is the Qm 8 rate from the `mcs22` UL run.

| ID | Setup | DL pass | UL pass |
|---|---|---|---|
| R0 | profile `mcs22`, `iq_width=16`, rank 1, `MODE_IDX=2` | `mcsTable=5`, Qm **8**, errors 0, L1 within a few percent of 1259 | `mcsTable=5`, Qm **8**, CRC OK, no `DevAssert` |
| R1 | profile `mcs23` | Qm **10**, errors 0 for ≥ 60 s, L1 about `1259 * 7.8662/7.4063 ≈ 1340` Mbit/s | Qm **10**, CRC OK, no LLR assert |
| R2 | profile `mcs26` | Qm 10, errors 0, L1 about `1259 * 9.2578/7.4063 ≈ 1574` Mbit/s | Qm 10, CRC OK. Rate about 1.25× the R0 UL Qm 8 rate |
| R3 | R2 at rank 4 (`dl_tx_eaxc_mask=15`), only if R2 is clean on that direction | errors 0. Record the rate; the FH or the radio may saturate before 4 × 1574 | CRC OK at the rank the DL run used |
| R4 | R2 with `iq_width` 14, then 12, both TM confs | BLER stays 0 | CRC stays OK |

Fail rule: a CRC error climb, a `Qm` other than the table row, a segment assert, or the UL `DevAssert` stops the next MCS step for **both** directions.

OAI UE is the UL transmitter for R0–R4. A phone is not given `Qm 10` on PUSCH. If `du.log` shows `LATUAN_1024QAM UL` with `Qm 10` and the UE is a phone, the grant gate is wrong.

### 10.3 E2E mode, both directions

After R2. Switch the env to §8.3 (`MODE_IDX=3`, the E2E conf). OAI UE uses `latuan_1024qam = 1`. A phone is in this section only for downlink, and only if it advertises `pdsch-1024QAM-FR1-r17`.

| ID | Setup | Pass |
|---|---|---|
| E0 | `cqi-Table = table4-r17`, both max MCS 22 | UE stays attached. DL CQI uses table 4. DL and UL Qm stay 8 while DL CQI ≤ 13 and UL SNR is below the MCS 23 threshold |
| E1 | raise both caps only when DL CQI is 14 or 15 and UL SNR is in the MCS 23+ region, BLER `< 1%` each way | DL and UL grants that meet the threshold use Qm 10. A direction that misses the threshold stays at MCS ≤ 22 |
| E2 | 2-MIMO capability | rank ≤ 2 on DL and UL whenever Qm is 10 |

The current E2E point (CQI 15 on table 2, MCS 26, Qm 8, ~908 Mbit/s MAC) is a 256QAM downlink result. Table 4 plus CQI table 4 is what moves DL to 1024QAM. UL moves only when the UE is the OAI `LATUAN_1024QAM` build.

---

## 11. Expected air rates (100 MHz, 30 kHz, 273 PRB)

The SE ratio is the same on PDSCH and PUSCH. DL numbers scale the measured 256QAM MCS 27 / Qm 8 / RI 1 L1 rate (1259 Mbit/s). UL numbers scale the Qm 8 rate measured in run R0 on the same 273 PRB grid.

| Grant | SE | × vs 7.4063 | DL L1, RI 1 | UL L1, RI 1 |
|---|---:|---:|---:|---|
| Table 4 MCS 22, Qm 8 | 7.4063 | 1.00 | ~1259 | R0 baseline |
| Table 4 MCS 23, Qm 10 | 7.8662 | 1.06 | ~1340 | 1.06 × R0 UL |
| Table 4 MCS 26, Qm 10 | 9.2578 | 1.25 | ~1574 | 1.25 × R0 UL |

Rank 4 multiplies those only while the equalizer, the RU EVM, and `iq_width` hold BLER at 0 on that direction. The 4-layer E2E 256QAM downlink (~908 Mbit/s MAC at MCS 26) was limited by the radio, so 1.25× of that number is not a pass criterion for either direction.

---

## 12. Risks

- **9-bit IQ.** Current confs use `iq_width = 9`. 1024QAM decision boundaries are half the 256QAM spacing. Bring-up at 16 bits.
- **Buffer overrun, both directions.** `dlsch.f`, `MAX_NUM_NR_ULSCH_SEGMENTS_PER_LAYER` (34), and `GL_UL_STAT_MAX_LLR` are sized for `Qm = 8`. A MCS 26 TB on the old sizes overruns the heap the same way the 51-RB 256QAM case did.
- **UL stats crash.** `pusch_mcs_dist[8][2][32]` and the `mcs_table` `DevAssert` reject table 5. The first UL grant will abort or corrupt stats if those two are left as they are.
- **CQI index mix-up.** Comparing `mcsTableIdx` to the ASN.1 CQI enum will reject table 4 or index the 64QAM low-SE CQI table. UL has the matching bug in `get_mcs_from_SINRx10()`, which only knows table 0.
- **DCI 1_0 and DCI 0_0.** Broadcast, RAR, and fallback stay on table 0. Dedicated DCI 1_1 and DCI 0_1 use table 5.
- **Phone versus OAI UE.** A phone with `pdsch-1024QAM-FR1-r17` can take DL table 5. UL `Qm = 10` goes only to the OAI UE that has the same flag. The two ends must agree or the UE modulates a different table than the gNB demodulates.
- **SNR.** CQI 15 on the current DL table, or a high UL SNR on table 1, is not evidence the link can hold MCS 26 of table 4.
