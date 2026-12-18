# Daily revenue report

Exact daily revenue for the 12 date codes (D01 to D12) of the GA6 chart, which offers no CSV.

| File | What it is |
|---|---|
| `report.json` | The assignment ID shown on the chart and the revenue for each date code, in whole dollars |
| `extract.txt` | The Python script that produced `report.json` from a saved copy of the chart page |

## How the values were read

Each point on the chart has a rounded height (one step = $5,000) and a small image that spells its exact
value in pixel digits. The script cuts each image into digits and reads them. If the digit shapes are new,
it groups identical shapes and finds the only digit assignment that keeps every value within $2,500 of
its point's height. It stops rather than guess.

## Reproduce

    pip install pillow
    python extract.txt saved-chart.html > report.json

The chart page address is private, so neither the address nor the saved page is included here.
