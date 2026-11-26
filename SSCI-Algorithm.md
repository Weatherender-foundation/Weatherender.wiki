# Snow Surface Condition Index (SSCI)

Weatherender's Snow Surface Condition Index (SSCI) maps weather data to a short snow-condition label. It is a rule-based classifier, not a snowpack model or a safety assessment.

Implementation: [`get_snow_state()`](https://github.com/Weatherender-foundation/Weatherender/blob/main/src/weatherender/snow.py).

## Inputs

`get_snow_state()` accepts the following keyword arguments. All have defaults in the Python function.

| Input | Unit / type | Used for |
| --- | --- | --- |
| `temp_c` | °C / float | Current or forecast temperature |
| `min_temp_c`, `max_temp_c` | °C / float | Detecting a freeze-thaw cycle |
| `humidity` | percent / int | Wet-snow classification near freezing |
| `snow_depth_cm` | cm / float | Checking whether snow is present |
| `snow_24h_cm` | cm / float | Recent snowfall thresholds and density |
| `wind_kph` | km/h / float | Wind-drifted powder and wind slab |
| `cloud_cover` | percent / int | Distinguishing spring slush from wet snow |
| `condition_text` | string | Detecting condition text containing `ice` or `freezing` |
| `prev_day_max_temp` | °C / float | Detecting a warm previous day |
| `totalprecip_mm` | mm / float | Estimating new-snow density |
| `will_it_snow` | integer flag | Determining whether snow is expected |
| `totalsnow_cm` | cm / float | Determining expected snowfall |

The density estimate is calculated as:

```python
snow_density = totalprecip_mm / (snow_24h_cm * 10) if snow_24h_cm > 0 else 0.1
```

In the current API integration, WeatherAPI's daily `totalsnow_cm` value is passed for both `snow_depth_cm` and `snow_24h_cm`. These values are therefore API-provided estimates, not independent measurements of snowpack depth and a rolling 24-hour total.

## Classification order

The checks run in this order; the first matching rule determines the status.

1. **No snow** — return `No snow` if `temp_c > 15`, or if snow is not forecast and both `totalsnow_cm` and `snow_depth_cm` are zero or less.
2. **Ice crust** — only evaluated when `snow_depth_cm > 0` or `snow_24h_cm > 0`. Return `Ice crust` if there is a freeze-thaw cycle (`max_temp_c > 0` and `min_temp_c < 0`), the previous day's maximum exceeded `2 °C`, or `condition_text` contains `ice` or `freezing`; this rule also requires `snow_24h_cm < 5`.
3. **Wet snow / spring slush** — evaluated if `temp_c > 0.5`, or if `temp_c >= -0.5` and humidity exceeds 80%. Within this branch, cloud cover below 30% and a temperature above 0 °C produce `Spring slush`; otherwise the result is `Wet snow`.
4. **Powder conditions** — require `temp_c <= -5 °C` and at least 15 cm of recent snowfall. Density below `0.08` produces `Dry champagne powder!`; otherwise wind above 30 km/h produces `Wind-drifted powder`; otherwise the result is `Powder`.
5. **Wind slab** — if wind exceeds 35 km/h and no earlier rule matched, return `Wind slab`.
6. **Firm or hard-packed snow** — at temperatures of 0 °C or below, at least 8 cm of recent snowfall produces `Fresh, firm snow`; otherwise the result is `Hard-packed snow`.
7. **Fallback** — conditions not covered above return `Unstable conditions`.

The order matters: for example, the powder rule is checked before the wind-slab rule, so a powder day with high wind can be classified as `Wind-drifted powder`.

## Possible statuses

| Status | Rule of thumb |
| --- | --- |
| `No snow` | Too warm, or no snow present or expected |
| `Ice crust` | Snow is present and recent snowfall is low, with a freeze-thaw, warm-day, or condition-text signal |
| `Spring slush` | Warm, low-cloud-cover conditions that meet the wet-snow threshold |
| `Wet snow` | The wet-snow temperature or humidity threshold is met, without the spring-slush condition |
| `Dry champagne powder!` | Cold, substantial snowfall, and estimated density below `0.08` |
| `Wind-drifted powder` | Powder criteria are met and wind exceeds 30 km/h |
| `Powder` | Cold with at least 15 cm recent snowfall, without the lighter-density or wind-drifted label |
| `Wind slab` | Wind exceeds 35 km/h after earlier rules have been checked |
| `Fresh, firm snow` | Temperature at or below 0 °C and at least 8 cm recent snowfall |
| `Hard-packed snow` | Temperature at or below 0 °C and less than 8 cm recent snowfall |
| `Unstable conditions` | No earlier rule matches |
| `No snow data` | API-level fallback used when no forecast days are available; not returned by `get_snow_state()` |

## Where SSCI appears

Both `/api/weather` (v1) and `/api/v2/weather` include `snow_state` and a per-day `snow_forecast` when forecast data is available. If there are no forecast days, the API sets `snow_state` to `{"status": "No snow data"}`. The classifier itself returns a dictionary with a `status` field and has no external service dependency.

See the [[API Reference|API-Reference]] for response examples and the [[Architecture & Tech Stack|Architecture-and-Tech-Stack]] page for where classification occurs in each request path.
