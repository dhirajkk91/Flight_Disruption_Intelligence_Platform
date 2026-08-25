# Multi-month validation notes

This notebook checks the June 2026 discovery findings against January 2018, January 2024, December 2025, January 2026, and June 2026. Together, the files contain 3,123,544 flight records.

## What stayed stable

- Each ZIP contains one BTS CSV, and all five raw schemas have the same 120 columns in the same order.
- Trimming the `Operating_Airline ` header and removing the fully empty `Unnamed: 119` field leaves the same 119 documented fields in every period.
- Each file covers the full month named in its filename. `Year`, `Month`, `DayofMonth`, and `DayOfWeek` agree with `FlightDate`.
- The main identity, route, schedule, status, and distance fields are complete. The only core-field exception is three missing `CRSElapsedTime` values in June 2026.
- `Cancelled`, `Diverted`, `DepDel15`, and `ArrDel15` stay within their binary domains. `Duplicate` is always `N`.
- Missing `DepDel15` is limited to cancelled flights. Cancelled flights can still have a populated departure-delay indicator, so cancellation does not imply that departure information is absent.
- `ArrDel15` is missing for every cancellation and diversion, and present for every ordinary completed flight.
- `CancellationCode` is present on every cancelled row, absent elsewhere, and limited to A/B/C/D.
- The five delay-cause fields behave as one conditional block and appear only when `ArrDel15 = 1`.
- Distance is always present and positive. Scheduled times never use `2400`, while actual-time fields contain it in every tested period. All `DepTime` and `ArrTime` cases checked reconcile to midnight.
- No period contains an exact pandas duplicate or a BTS-flagged duplicate.

## Findings that need monitoring

- The June candidate key without destination fails in January 2024, December 2025, and January 2026. Adding `Dest` makes the combination unique across all tested rows, but this is still only a candidate key.
- Delay-cause totals reconcile to arrival delay except for one January 2024 row and 19 June 2026 rows. All 20 exceptions have zero in every cause field.
- Gate-return fields usually appear together, but four partial blocks remain: one June record and three diverted fly returns with `FirstDepTime = 2400`.
- Diversion fields are mostly consistent. January 2018 has four incomplete first-diversion blocks. Among diverted flights that reached their destination, two rows are missing `DivArrDelay`, and one of those also lacks `DivActualElapsedTime`. One of these measurement exceptions is separate from the four incomplete first-diversion blocks.
- `DivAirportLandings = 9` occurs in every period, always with `Diverted = 0`. It covers cancellations, returns to origin, 27 earlier cancellations that landed elsewhere, and 20 completed flights. It should remain visible in validation reports rather than being interpreted as nine literal landings.
- `CRSElapsedTime` has 33 non-positive values across three periods, three missing June values, and 49 values above the notebook's 12-hour review threshold. Most of the large values are in a DL regional batch dated 2018-01-31. These values have not been repaired or imputed.
- Pandas infers different dtypes for `Div3Airport` and `Div3TailNum` when a month has no level-three diversion values. Sparse text columns will need explicit dtypes.

## Assumptions that did not hold

- Date, marketing carrier, marketing flight number, and origin are not enough to identify a flight across periods. The three collision groups use the same flight number and origin for different destinations.
- Gate-return and diversion fields are not perfectly complete as groups.
- Delay-cause totals do not reconcile without exception.
- Positive, complete scheduled elapsed time cannot be treated as an unconditional source guarantee.

## Still unresolved

- Whether the full-route combination is reliable enough to become a long-term record key.
- The authoritative meaning of `DivAirportLandings = 9`.
- The exact meaning of `FirstDepTime = 2400` on the three partial fly-return rows.
- Whether the scheduled-duration anomalies are source corrections, reporting errors, or another BTS convention.
- Appropriate production thresholds for unusually large scheduled durations.

## What this means for the next step

The multi-month checks give enough evidence to start moving some of the repeated
logic into reusable code.

The next step should be to build a small BTS data pipeline that can load the
monthly ZIP files, normalize the schema, and run the checks that were consistent
across the periods tested here.

The loader should not rely entirely on pandas dtype inference, especially for
the sparse diversion fields. Column-name normalization and the empty trailing
column should also be handled consistently without changing the raw files.

Validation should cover things such as the reporting period, required fields,
binary status values, and the conditional behavior found for cancellations,
diversions, and delay fields. Some checks, such as delay-cause reconciliation,
scheduled elapsed-time anomalies, and candidate-key uniqueness, are better
treated as warnings for now because exceptions were found in the source data.

Time parsing will also need special handling for `2400`, which consistently
behaved as midnight in the tested files.

The next phase is therefore to turn these stable checks into reusable loading,
validation, and transformation code under `src/flight_disruption/`, with tests
for the behavior established in these notebooks.