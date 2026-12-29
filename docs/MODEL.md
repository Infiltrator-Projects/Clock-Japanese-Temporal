# Reading the Late Edo Japanese Temporal Clock

Day: U (6), Tatsu (5), Mi (4), Uma (9), Hitsuji (8), Saru (7). Night: Tori (6), Inu (5), I (4), Ne (9), Ushi (8), Tora (7). Each period is one sixth of the current day or night span. Its duration changes with season and location.

If computed dawn and dusk are 05:00 and 19:00 in apparent solar time, each daylight toki lasts 140 ordinary minutes. The first is U, six bells. At 07:20 it advances to Tatsu, five bells. The night toki in this illustrative example last 100 minutes.

## Calculation

Use a solar depression of 7 degrees 21 minutes 40 seconds. Divide the apparent day or night into six equal intervals and select the corresponding branch and bell count. Search for the next change in the interval or availability.

## Limits

The seconds option does not create subdivisions. Requires valid coordinates. Undefined crossings produce N/A. The model uses compact modern astronomy and the specified historical depression angle with an idealised horizon. Local terrain, weather and direct Edo observations are not modelled.

## Background

Japanese seasonal clocks used unequal day and night hours and descending bell counts. The late Edo profile distinguishes dawn and dusk by a solar depression of 7 degrees 21 minutes 40 seconds, unlike the earlier fixed 36-minute extension.

The model is implemented in [clock.hpp](../src/clock.hpp) and checked separately in [reference.hpp](../tests/reference.hpp).
