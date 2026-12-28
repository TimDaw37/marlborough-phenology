# Marlborough Phenology Explorer (1865–2027)

Interactive page comparing first-flowering dates at Marlborough, Wiltshire, from 1865–1908 with modern Wiltshire iNaturalist records (2015–2026) and Open-Meteo temperatures, plus a Spring 2027 forecast.

Companion archives: [Marlborough Weather Archive (1865–2025)](https://timdaw37.github.io/marlborough-weather/) and the [Modern Data & Splice Audit](https://timdaw37.github.io/marlborough-weather/modern-data-audit.html).

## Results

- **545 scan-verified observations of 20 species** over 37 years: 1865–1883 and 1891–1908 (1884–1890 not yet found).
- **All 20 species flower earlier in warmer springs.** Sensitivities range from −2.4 to −10.1 days per +1 °C in the 60 days before flowering.
  - Hawthorn −10.07 d/°C (95% CI −12.7 to −7.5), Dog Rose −8.73, Horse-chestnut −7.97, Wood Anemone −6.86.
- **Significance:** 17 of 20 species at p < 0.05; **10 of 20 at p < 0.001**. Marsh Marigold, Bluebell and Greater Bindweed are not significant.
- **Projected change, 1865–1908 to 1991–2020:** spring 60-day temperatures rose by 1.0–1.5 °C, giving projected advances of 2.6 to 14.6 days (Hawthorn −14.6, Horse-chestnut −12.1, Dog Rose −11.8).
- **Modern check:** in 7 of 8 years from 2019–2026, the Hawthorn earliest iNaturalist date falls inside the 1865–1908 model's 95% prediction interval (mean offset −2.8 days).
- **Spring 2027 forecast:** the explorer refreshes live Open-Meteo Marlborough temperatures on load (16-day forecast plus recent observations) and falls back to a baked snapshot only if that fetch fails. The 8 Dec 2026 snapshot averaged 9.3 days earlier than the 1865–1908 mean for the 16 spring species; Hawthorn 29 Apr ±13 days.

## Files

| File | Contents |
| :--- | :--- |
| `index.html` | The explorer. Self-contained: data and charts are built in, no external libraries. Works served or opened directly. |
| `data/marlborough_phenology_core20_1865_1908.csv` | The 545 historical observations, with printed text, source page and Internet Archive scan link for each. |

## Sources and licences

- **Historical flowering dates:** *Report of the Marlborough College Natural History Society* No. 18 (1873), Rev. T. A. Preston's 9-year tables for 1865–1873; annual MCNHS Reports for 1874–1883; Edward Mawley's phenological reports in the *Quarterly Journal of the Royal Meteorological Society* (Marlborough station, E. Meyrick) for 1891–1908. From Internet Archive scans, which are public domain.
- **Temperatures:** [Marlborough Weather Archive (1865–2025)](https://timdaw37.github.io/marlborough-weather/). College thermometers to 1993; from 1994–2025, Met Office HadUK-Grid v1.3.2 (1 km cell at Marlborough College, quality-controlled and gridded, not homogenised), calibrated with a fixed `+0.013 °C` overlap offset (`~+0.01 °C`). See the [Modern Data & Splice Audit](https://timdaw37.github.io/marlborough-weather/modern-data-audit.html) (28 Dec 2026): against HadCET the 1993/94 splice is clean (`−0.04 °C` over 10 complete years either side, `p = 0.45`); the real internal steps sit inside the College record (`+0.15 to +0.20 °C` from 1984; `+0.3 °C` Tmax jump in 1990–93).
- **Modern observations:** iNaturalist contributors, aggregated by species and year (Research-Grade, marked as flowering). Each record keeps the licence its observer chose; many are CC BY-NC, so reuse is limited to non-commercial unless the observer chose otherwise.
- **Weather:** [Weather data by Open-Meteo.com](https://open-meteo.com/), CC BY 4.0.
- **Code:** MIT licence (see `LICENSE`).
