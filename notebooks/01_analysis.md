# BTS June 2026 data-discovery notes

This is the longer write-up for `01_bts_data_discovery.ipynb`. I kept the notebook fairly light so the code and outputs are easy to follow; this file records the conclusions, open questions, and decisions that may matter when the production pipeline is designed.

## What I loaded

The source is the June 2026 BTS Marketing Carrier On-Time Performance download. The raw ZIP contains one CSV and the BTS record-layout readme. I left the ZIP unchanged throughout the investigation.

The CSV has 671,781 rows and 120 columns. One column, `Unnamed: 119`, is completely empty and is just a trailing CSV artifact. Removing it in memory leaves the 119 fields described by BTS. I also removed the trailing space from `Operating_Airline ` in memory so it can be referenced consistently as `Operating_Airline`.

The extract covers every date from June 1 through June 30, 2026. It contains 8 marketing carriers, 18 operating carriers, and 366 distinct origin and destination airport codes.

Pandas raises a mixed-type warning while reading a few sparse text columns. Once loaded, every populated value checked in those columns is a Python string. This is probably an inference issue caused by the sparse columns, but I would still use explicit dtypes and schema validation in a production loader rather than suppressing the warning.

## Row grain and possible keys

`Flights` equals 1 on every record. Based on that field and the schedule, carrier, flight-number, route, and outcome columns, the most defensible row grain for this file is:

> One reported scheduled marketing-carrier flight segment on one flight date.

The obvious short key does not work. `FlightDate + Marketing_Airline_Network + Flight_Number_Marketing_Airline` places 248,505 rows in collision groups, with as many as six rows in one group. Looking at those collisions shows that the same flight number can be used for different segments on the same date.

Adding `Origin` produces a complete and unique combination for June. The fuller marketing and operating combinations that include the route and scheduled departure time are also complete and unique. I am treating these as candidate keys, not primary keys. They still need to be tested across multiple months, especially around schedule changes, code-share changes, and flights near midnight.

For future joins, DOT airport IDs are safer than assuming airport codes never change. Weather and airport-operation joins will also need a clearly defined time grain; otherwise a valid flight table could easily become many-to-many after a join.

## Departure-delay missingness

`DepDel15` has 488,433 zeros, 172,433 ones, and 10,915 nulls. Every null is on a cancelled, non-diverted record. No non-cancelled flight is missing `DepDel15`, so the missingness is tied to the cancellation process rather than spread across the dataset.

The cancelled rows are not all operationally identical:

- 10,875 have no recorded gate departure or departure-delay measurement.
- 40 have `DepTime`, `FirstDepTime`, and gate-return fields, but no `DepDelay` or `DepDel15`.
- 542 have both `DepDelay` and `DepDel15` populated.

The 40 unusual rows look consistent with ground returns before takeoff. `DepTime` equals `FirstDepTime` on all 40, none has `TaxiOut` or `WheelsOff`, and 36 have total added ground time equal to the longest added-ground interval. Their cancellation codes are B for 29 rows, C for 8, and A for 3.

The 542 cancellations with measured departure delay split into 498 ground returns and 44 fly returns. The ground returns have the gate-return fields but no takeoff. The fly returns have `WheelsOff` and report the first diversion airport as the origin.

One question remains open: why do 40 ground returns omit `DepDelay` while 498 apparently similar ground returns report it? Nothing in this month supports filling the missing indicator or forcing every cancellation into a delay class.

## Arrival-delay missingness

`ArrDel15` has 491,189 zeros, 166,577 ones, and 14,015 nulls. The nulls are exactly the 11,457 cancellations and 2,558 diversions. Every ordinarily completed flight has an arrival-delay indicator.

The diversion records also have a clear internal split. Of the 2,558 diverted flights, 2,227 have `DivReachedDest = 1` together with `ArrTime`, `DivArrDelay`, and `DivActualElapsedTime`. The other 331 have `DivReachedDest = 0` and none of those three measurements.

`ArrDelay`, `ActualElapsedTime`, and `AirTime` remain null for all diversions, which is consistent with the BTS layout. In this source, a missing `ArrDel15` is an operational state, not a value that should be filled with zero.

## Delay values and extreme records

Both delay fields are strongly right-skewed. Most flights are close to schedule, but the upper tail is long.

| Field | Count | Mean | Median | p90 | p95 | p99 | p99.9 | Min | Max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `DepDelay` | 660,866 | 17.33 | -1 | 58 | 103 | 244 | 878 | -40 | 2,759 |
| `ArrDelay` | 657,766 | 11.41 | -5 | 57 | 102 | 242 | 869 | -73 | 2,752 |

I inspected the three smallest and three largest observations for each field. All sampled records are completed, non-diverted flights. Their clock times, delay-minute versions, 15-minute indicators, and scheduled-versus-actual elapsed-time balances agree. These records are certainly extreme, but they are internally plausible. I found no basis for dropping or winsorizing them.

A wider clock check did find ten separate exceptions. One cancelled DL gate return at LGA reports `DepDelay = 25`, although the scheduled and actual departure clocks differ by 12 minutes. The same record reports 205 minutes of added ground time and no takeoff. The other nine exceptions are AA arrivals into CLT on June 18. Their clock residuals range from 1 to 13 minutes, but their departure-delay and elapsed-time relationship still balances. I would keep these records and monitor them as source exceptions rather than silently rewriting their delay values.

## Cancellation codes

`CancellationCode` is populated on all 11,457 cancelled flights and absent on all 660,324 non-cancelled flights. Its behavior is therefore fully conditional on cancellation in this extract.

| Code | Cancelled flights | Share of cancellations |
|---|---:|---:|
| B | 7,164 | 62.53% |
| A | 2,244 | 19.59% |
| C | 2,043 | 17.83% |
| D | 6 | 0.05% |

The [BTS Technical Directive](https://www.bts.gov/topics/airlines-and-airports/%E2%80%A2-number-27-technical-directive-time-reporting-effective-jan-1-2018) defines A as air carrier, B as weather, C as National Aviation System, and D as security. These meanings come from BTS documentation rather than being inferred from this month. The code is a post-outcome explanation, so it would be leakage in a pre-departure model.

## Delay-cause reporting

The five delay-cause fields behave as one conditional block. `CarrierDelay`, `WeatherDelay`, `NASDelay`, `SecurityDelay`, and `LateAircraftDelay` are all populated on exactly the 166,577 rows where `ArrDel15 = 1`. All five are missing on the remaining 505,204 rows. That is expected conditional reporting, not five independent missing-data problems.

For 166,558 of the eligible rows, the five cause values sum exactly to both `ArrDelay` and `ArrDelayMinutes`. The remaining 19 rows are more interesting: all are completed, non-diverted WN flights, all five cause values are zero, and their arrival delays range from 92 to 505 minutes.

The 19 flights still have consistent arrival clocks and elapsed-time balances. They are also the only eligible all-zero cause records in the file. This points to a narrow cause-attribution problem rather than a broader failure of the flight records. The actual causes cannot be reconstructed from the available fields, so these rows should be flagged for monitoring and left unchanged.

## Other conditional fields

Several high-null columns make sense once their reporting conditions are considered:

- The four originally scheduled carrier and flight fields appear together on 45 rows.
- Diversion blocks appear only for diversions or fly returns.
- Gate-return fields appear only when a relevant return event is recorded.
- All 1,212 missing tail numbers belong to cancelled flights.

The 45 originally scheduled carrier records all switch to a different reported operating carrier and operating flight number, and all 45 complete without diversion. The largest substitution is YV to YX with 31 rows. These are rare operator-change fields, not generally missing airline identifiers.

Gate-return fields occur on 5,181 flights that eventually complete normally, 538 cancellations, and 51 diversions. The three fields are complete together on 5,769 rows. One completed DL flight has `FirstDepTime` and `LongestAddGTime = 0`, but `TotalAddGTime` is missing. I would keep that as a monitored exception rather than fill it.

## Diversions and fly returns

The diversion blocks are consistent when they are populated. There are 2,621 complete first-airport blocks and 18 complete second-airport blocks. No third, fourth, or fifth diversion-airport block is populated.

`DivAirportLandings` contains 669,160 zeros, 2,540 ones, 18 twos, and 63 nines. The 63 rows coded `9` all have `Diverted = 0`, and `Div1Airport` equals the origin in every case. They split into 44 cancellations that did not depart again and 19 completed Southwest flights that did.

BTS guidance allows the diverted-airport block to represent fly returns, which explains why `Div1Airport` can be populated when `Diverted = 0`. I still have not found an authoritative definition for the numeric value `9`, so it should not be treated as a literal number of landings.

## Basic integrity checks

The main domain checks are clean for this extract:

- `Cancelled`, `Diverted`, `DepDel15`, and `ArrDel15` contain only 0, 1, or the structural nulls investigated above.
- `FlightDate` is complete and parseable.
- `Year`, `Month`, `DayofMonth`, and `DayOfWeek` agree with `FlightDate`.
- `Origin` and `Dest` are complete, and no route has `Origin == Dest`.
- `Distance` is complete and positive, ranging from 31 to 4,983 miles.
- Scheduled departure, arrival, and block-time fields are complete.
- Core marketing and operating carrier and flight identifiers are complete.
- There are no exact pandas duplicate rows.
- Every BTS `Duplicate` flag is `N`.

Three records are missing `CRSElapsedTime`. Each has other June records for the same marketed flight and route with populated values. Two peer groups have one repeated scheduled duration, while MKE–LGA varies among 135, 138, and 140 minutes. The nulls look isolated, but that variation is enough reason not to impute them from peer records yet.

## The `2400` time value

Some actual-time fields use `2400`: 83 rows in `DepTime`, 392 in `ArrTime`, 119 in `WheelsOff`, and 389 in `WheelsOn`. Although `2400` fails a strict 0000–2359 validation, all 83 departure values and all 392 arrival values reconcile to minute zero through the relevant delay field. One of those arrivals is diverted and reconciles through `DivArrDelay`.

For this month, `2400` clearly behaves as midnight rather than malformed input. A later timestamp transformation will need to roll the date forward correctly and should be tested across both month-end and year-end boundaries. `WheelsOff` and `WheelsOn` do not have an independent scheduled-delay measure in this file, so their interpretation is based on the consistent pattern rather than a direct reconciliation.

