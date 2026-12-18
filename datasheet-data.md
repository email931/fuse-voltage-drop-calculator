# Fuse datasheet data

Two numbers per fuse:
- **Cold resistance (mΩ)**: measured at low current (≤10% of rating).
- **Voltage drop at rated current (mV)**: the fuse at full load, hot. Hot resistance = drop ÷ rating.
- **Hot/cold** = how much the resistance has risen by full load.

All values are "typical" from the maker. Littelfuse measures voltage drop with the listed test-cable size at 25 °C, DC. Eaton (AGC) measures at 25 °C ambient at rated current.

## Standard blade: ATO/ATC (Littelfuse 257 / ATOF 287)
| A | Cold mΩ | Drop mV | Hot mΩ | Hot/cold |
|---|---|---|---|---|
| 1 | 123 | 176 | 176 | 1.43 |
| 2 | 53.5 | 141 | 70.5 | 1.32 |
| 3 | 31.1 | 137 | 45.7 | 1.47 |
| 4 | 22.8 | 136 | 34.0 | 1.49 |
| 5 | 17.85 | 128 | 25.6 | 1.43 |
| 7.5 | 10.91 | 116 | 15.5 | 1.42 |
| 10 | 7.70 | 109 | 10.9 | 1.42 |
| 15 | 4.80 | 102 | 6.80 | 1.42 |
| 20 | 3.38 | 98 | 4.90 | 1.45 |
| 25 | 2.52 | 92 | 3.68 | 1.46 |
| 30 | 1.97 | 84 | 2.80 | 1.42 |
| 35 | 1.61 | 87 | 2.49 | 1.54 |
| 40 | 1.44 | 96 | 2.40 | 1.67 |

## Mini blade (Littelfuse 297)
| A | Cold mΩ | Drop mV | Hot mΩ | Hot/cold |
|---|---|---|---|---|
| 2 | 55.60 | 171 | 85.5 | 1.54 |
| 3 | 33.75 | 153 | 51.0 | 1.51 |
| 4 | 23.48 | 121 | 30.3 | 1.29 |
| 5 | 17.75 | 129 | 25.8 | 1.45 |
| 7.5 | 10.85 | 135 | 18.0 | 1.66 |
| 10 | 7.42 | 108 | 10.8 | 1.46 |
| 15 | 4.58 | 98 | 6.53 | 1.43 |
| 20 | 3.21 | 96 | 4.80 | 1.50 |
| 25 | 2.36 | 86 | 3.44 | 1.46 |
| 30 | 1.85 | 87 | 2.90 | 1.57 |

## Maxi blade (Littelfuse 299, 32 V)
| A | Cold mΩ | Drop mV | Hot mΩ | Hot/cold |
|---|---|---|---|---|
| 20 | 3.10 | 76 | 3.80 | 1.23 |
| 25 | 2.39 | 75 | 3.00 | 1.26 |
| 30 | 1.95 | 77 | 2.57 | 1.32 |
| 35 | 1.71 | 75 | 2.14 | 1.25 |
| 40 | 1.42 | 75 | 1.88 | 1.32 |
| 50 | 1.10 | 73 | 1.46 | 1.33 |
| 60 | 0.89 | 77 | 1.28 | 1.44 |
| 70 | 0.64 | 61 | 0.87 | 1.36 |
| 80 | 0.54 | 62 | 0.78 | 1.44 |

## Micro2 blade (Littelfuse 327)
| A | Cold mΩ | Drop mV | Hot mΩ | Hot/cold |
|---|---|---|---|---|
| 3 | 31.7 | 113 | 37.7 | 1.19 |
| 5 | 17.4 | 116 | 23.2 | 1.33 |
| 7.5 | 10.8 | 106 | 14.1 | 1.31 |
| 10 | 7.7 | 102 | 10.2 | 1.32 |
| 15 | 4.9 | 94 | 6.27 | 1.28 |
| 20 | 3.5 | 91 | 4.55 | 1.30 |
| 25 | 2.6 | 90 | 3.60 | 1.38 |
| 30 | 2.1 | 88 | 2.93 | 1.40 |

## JCase cartridge (Littelfuse 495, rev 07/27/2021)
| A | Cold mΩ | Drop mV | Hot mΩ | Hot/cold |
|---|---|---|---|---|
| 20 | 4.29 | 106 | 5.30 | 1.24 |
| 25 | 3.28 | 101 | 4.04 | 1.23 |
| 30 | 2.12 | 91 | 3.03 | 1.43 |
| 40 | 1.30 | 87 | 2.18 | 1.67 |
| 50 | 0.99 | 88 | 1.76 | 1.78 |
| 60 | 0.76 | 87 | 1.45 | 1.91 |

Littelfuse JCASE stops at 60 A.

## Glass AGC (Eaton Bussmann AGC)
Drop is given in volts in the datasheet; converted to mV here.
| A | Cold mΩ | Drop mV | Hot mΩ | Hot/cold |
|---|---|---|---|---|
| 1 | 190 | 310 | 310 | 1.63 |
| 1.25 | 145 | 350 | 280 | 1.93 |
| 1.5 | 115 | 270 | 180 | 1.57 |
| 2 | 78 | 280 | 140 | 1.79 |
| 2.5 | 57 | 310 | 124 | 2.18 |
| 3 | 45 | 250 | 83.3 | 1.85 |
| 4 | 30 | 220 | 55.0 | 1.83 |
| 5 | 24 | 230 | 46.0 | 1.92 |
| 6 | 20 | 230 | 38.3 | 1.92 |
| 7 | 17 | 230 | 32.9 | 1.93 |
| 7.5 | 14.6 | — | — | — |
| 8 | 14 | 190 | 23.8 | 1.70 |
| 9 | 12 | 180 | 20.0 | 1.67 |
| 10 | 8 | 200 | 20.0 | 2.50 |
| 12 | 7.0 | — | — | — |
| 14 | 6.2 | — | — | — |
| 15 | 6 | 140 | 9.33 | 1.56 |
| 20 | 4 | 120 | 6.00 | 1.50 |
| 25 | 3 | 110 | 4.40 | 1.47 |
| 30 | 2 | 120 | 4.00 | 2.00 |
| 35 | 1.4 | — | — | — |
| 40 | 1.9 | — | — | — |

Note: the datasheet really does list 40 A (1.9 mΩ) higher than 35 A (1.4 mΩ).
Littelfuse 312 (3AG) cold resistance is close but not identical (e.g. 10 A 9.25 mΩ, 35 A 1.3 mΩ, no 40 A, no voltage-drop column).

## Sources
- Littelfuse ATO 257 datasheet (Mouser copy), MAXI 299 datasheet (Mouser copy), JCASE 495 rev 07272021, MICRO2 327 (Farnell/datasheets.com copies), MINI 297 (RS copy, 2012 catalog)
- Eaton Bussmann AGC data sheet (datasheets.com copy of BK-AGC)
- Littelfuse 312/318 datasheet (RS copy)

## Second manufacturer (averaged in the calculator)

### Bussmann ATM (Mini), Technical Data 2048, Jan 2019
| A | Cold mΩ | Drop mV |
|---|---|---|
| 1 | 121 | 175 |
| 2 | 49.7 | 140 |
| 3 | 29.6 | 140 |
| 4 | 23.8 | 136 |
| 5 | 16.7 | 112 |
| 7.5 | 11.1 | 112 |
| 10 | 7.82 | 106 |
| 15 | 4.93 | 99 |
| 20 | 3.48 | 95 |
| 25 | 2.58 | 92 |
| 30 | 2.12 | 86 |

### Littelfuse 312 (3AG glass), cold resistance only
1 A 189 · 1.25 A 138 · 1.5 A 103 · 2 A 70 · 2.5 A 51 · 3 A 42.4 · 4 A 29.1 · 5 A 22.3 · 6 A 17.7 · 7 A 14.5 · 8 A 12.1 · 10 A 9.25 · 12 A 7.1 · 15 A 5.2 · 20 A 3.4 · 25 A 2.4 · 30 A 1.9 · 35 A 1.3 (mΩ)

### Looked for, not usable
- OptiFuse APR / APM / APX (32 V): datasheets publish no resistance or voltage drop.
- OptiFuse APR58: has a table, but it is a 58 V fuse, so it is left out of a 12 V calculator.
- Bussmann ATC and MAX: the datasheets found have no resistance or voltage-drop table.
