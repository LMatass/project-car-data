# Project car data

Free, open reference data for people who fix and modify old cars: tyre sizes and
their real diameters, how far a tyre change moves the speedometer, when a car
becomes a classic in the US, Spain and the UK, and printable workshop checklists
in English and Spanish.

Every number here is computed with the same code that runs the free calculators
on **[Shitbox Garage](https://shitboxgarage.com/?utm_source=github&utm_medium=open-data)**, a shared garage app for friends who fix
project cars together. Use the calculators for any size or year not listed:

- [Tyre size calculator](https://shitboxgarage.com/tyre-size-calculator/?utm_source=github&utm_medium=open-data)
- [Wheel offset calculator](https://shitboxgarage.com/wheel-offset-calculator/?utm_source=github&utm_medium=open-data)
- [Gear ratio and speed calculator](https://shitboxgarage.com/gear-ratio-calculator/?utm_source=github&utm_medium=open-data)
- [Engine displacement and compression calculator](https://shitboxgarage.com/engine-calculator/?utm_source=github&utm_medium=open-data)
- [Power-to-weight calculator](https://shitboxgarage.com/power-to-weight-calculator/?utm_source=github&utm_medium=open-data)
- [Classic car age calculator](https://shitboxgarage.com/classic-car-age-calculator/?utm_source=github&utm_medium=open-data)
- [VIN decoder and recall check](https://shitboxgarage.com/vin/?utm_source=github&utm_medium=open-data)

## Files

| File | What it is |
| --- | --- |
| [data/tyre-sizes.csv](data/tyre-sizes.csv) | 59 common passenger and 4x4 sizes: sidewall, diameter, circumference, revs per km and mile |
| [data/tyre-comparisons.csv](data/tyre-comparisons.csv) | 24 popular size swaps: diameter change and real speed at an indicated 100 |
| [data/classic-car-age.csv](data/classic-car-age.csv) | Build years 1980–2006: US 25-year import, Spain 30-year historic and UK 40-year historic tax class dates |
| [data/checklists.json](data/checklists.json) | 5 workshop checklists, English and Spanish |
| [checklists/](checklists/) | The same checklists as Markdown with tick boxes |

## Popular tyre swaps

| From | To | Diameter change | Real speed at indicated 100 km/h | Details |
| --- | --- | --- | --- | --- |
| 195/65R15 | 205/55R16 | -0.41% | 99.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-65r15-vs-205-55r16/?utm_source=github&utm_medium=open-data) |
| 205/55R16 | 225/45R17 | +0.38% | 100.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-55r16-vs-225-45r17/?utm_source=github&utm_medium=open-data) |
| 205/55R16 | 215/55R16 | +1.74% | 101.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-55r16-vs-215-55r16/?utm_source=github&utm_medium=open-data) |
| 205/55R16 | 205/60R16 | +3.24% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-55r16-vs-205-60r16/?utm_source=github&utm_medium=open-data) |
| 215/45R17 | 225/40R18 | +1.9% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r17-vs-225-40r18/?utm_source=github&utm_medium=open-data) |
| 225/45R17 | 225/40R18 | +0.46% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r17-vs-225-40r18/?utm_source=github&utm_medium=open-data) |
| 225/45R17 | 245/40R18 | +2.98% | 103 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r17-vs-245-40r18/?utm_source=github&utm_medium=open-data) |
| 225/45R17 | 235/45R17 | +1.42% | 101.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r17-vs-235-45r17/?utm_source=github&utm_medium=open-data) |
| 185/60R14 | 195/50R15 | -0.28% | 99.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r14-vs-195-50r15/?utm_source=github&utm_medium=open-data) |
| 185/60R14 | 195/55R15 | +3.1% | 103.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r14-vs-195-55r15/?utm_source=github&utm_medium=open-data) |
| 175/70R13 | 185/60R14 | +0.42% | 100.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-70r13-vs-185-60r14/?utm_source=github&utm_medium=open-data) |
| 165/70R14 | 185/60R15 | +2.8% | 102.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/165-70r14-vs-185-60r15/?utm_source=github&utm_medium=open-data) |
| 185/65R15 | 195/55R16 | -0.1% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r15-vs-195-55r16/?utm_source=github&utm_medium=open-data) |
| 195/50R15 | 205/45R16 | +2.59% | 102.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r15-vs-205-45r16/?utm_source=github&utm_medium=open-data) |
| 205/45R16 | 215/40R17 | +2.18% | 102.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r16-vs-215-40r17/?utm_source=github&utm_medium=open-data) |
| 225/40R18 | 235/35R19 | +1.55% | 101.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r18-vs-235-35r19/?utm_source=github&utm_medium=open-data) |
| 235/40R18 | 245/35R19 | +1.38% | 101.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-40r18-vs-245-35r19/?utm_source=github&utm_medium=open-data) |
| 245/40R18 | 255/35R19 | +1.21% | 101.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-40r18-vs-255-35r19/?utm_source=github&utm_medium=open-data) |
| 215/60R16 | 225/55R17 | +2.24% | 102.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-60r16-vs-225-55r17/?utm_source=github&utm_medium=open-data) |
| 225/55R17 | 235/50R18 | +1.9% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-55r17-vs-235-50r18/?utm_source=github&utm_medium=open-data) |
| 215/65R16 | 235/65R16 | +3.79% | 103.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-65r16-vs-235-65r16/?utm_source=github&utm_medium=open-data) |
| 235/75R15 | 255/70R15 | +0.61% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-75r15-vs-255-70r15/?utm_source=github&utm_medium=open-data) |
| 265/70R16 | 285/70R16 | +3.6% | 103.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-70r16-vs-285-70r16/?utm_source=github&utm_medium=open-data) |
| 225/50R17 | 235/45R18 | +1.81% | 101.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-50r17-vs-235-45r18/?utm_source=github&utm_medium=open-data) |

## When does a car become a classic?

Dates take the safe side when only the build year is known (the rule is met from
the day after the year ends; UK from 1 April of the following tax year).

| Built in | US 25-year import | Spain 30-year historic | UK historic tax class | Details |
| --- | --- | --- | --- | --- |
| 1980 | 2006-01-01 | 2011-01-01 | 2021-04-01 | [1980](https://shitboxgarage.com/classic-car-age-calculator/1980/?utm_source=github&utm_medium=open-data) |
| 1981 | 2007-01-01 | 2012-01-01 | 2022-04-01 | [1981](https://shitboxgarage.com/classic-car-age-calculator/1981/?utm_source=github&utm_medium=open-data) |
| 1982 | 2008-01-01 | 2013-01-01 | 2023-04-01 | [1982](https://shitboxgarage.com/classic-car-age-calculator/1982/?utm_source=github&utm_medium=open-data) |
| 1983 | 2009-01-01 | 2014-01-01 | 2024-04-01 | [1983](https://shitboxgarage.com/classic-car-age-calculator/1983/?utm_source=github&utm_medium=open-data) |
| 1984 | 2010-01-01 | 2015-01-01 | 2025-04-01 | [1984](https://shitboxgarage.com/classic-car-age-calculator/1984/?utm_source=github&utm_medium=open-data) |
| 1985 | 2011-01-01 | 2016-01-01 | 2026-04-01 | [1985](https://shitboxgarage.com/classic-car-age-calculator/1985/?utm_source=github&utm_medium=open-data) |
| 1986 | 2012-01-01 | 2017-01-01 | 2027-04-01 | [1986](https://shitboxgarage.com/classic-car-age-calculator/1986/?utm_source=github&utm_medium=open-data) |
| 1987 | 2013-01-01 | 2018-01-01 | 2028-04-01 | [1987](https://shitboxgarage.com/classic-car-age-calculator/1987/?utm_source=github&utm_medium=open-data) |
| 1988 | 2014-01-01 | 2019-01-01 | 2029-04-01 | [1988](https://shitboxgarage.com/classic-car-age-calculator/1988/?utm_source=github&utm_medium=open-data) |
| 1989 | 2015-01-01 | 2020-01-01 | 2030-04-01 | [1989](https://shitboxgarage.com/classic-car-age-calculator/1989/?utm_source=github&utm_medium=open-data) |
| 1990 | 2016-01-01 | 2021-01-01 | 2031-04-01 | [1990](https://shitboxgarage.com/classic-car-age-calculator/1990/?utm_source=github&utm_medium=open-data) |
| 1991 | 2017-01-01 | 2022-01-01 | 2032-04-01 | [1991](https://shitboxgarage.com/classic-car-age-calculator/1991/?utm_source=github&utm_medium=open-data) |
| 1992 | 2018-01-01 | 2023-01-01 | 2033-04-01 | [1992](https://shitboxgarage.com/classic-car-age-calculator/1992/?utm_source=github&utm_medium=open-data) |
| 1993 | 2019-01-01 | 2024-01-01 | 2034-04-01 | [1993](https://shitboxgarage.com/classic-car-age-calculator/1993/?utm_source=github&utm_medium=open-data) |
| 1994 | 2020-01-01 | 2025-01-01 | 2035-04-01 | [1994](https://shitboxgarage.com/classic-car-age-calculator/1994/?utm_source=github&utm_medium=open-data) |
| 1995 | 2021-01-01 | 2026-01-01 | 2036-04-01 | [1995](https://shitboxgarage.com/classic-car-age-calculator/1995/?utm_source=github&utm_medium=open-data) |
| 1996 | 2022-01-01 | 2027-01-01 | 2037-04-01 | [1996](https://shitboxgarage.com/classic-car-age-calculator/1996/?utm_source=github&utm_medium=open-data) |
| 1997 | 2023-01-01 | 2028-01-01 | 2038-04-01 | [1997](https://shitboxgarage.com/classic-car-age-calculator/1997/?utm_source=github&utm_medium=open-data) |
| 1998 | 2024-01-01 | 2029-01-01 | 2039-04-01 | [1998](https://shitboxgarage.com/classic-car-age-calculator/1998/?utm_source=github&utm_medium=open-data) |
| 1999 | 2025-01-01 | 2030-01-01 | 2040-04-01 | [1999](https://shitboxgarage.com/classic-car-age-calculator/1999/?utm_source=github&utm_medium=open-data) |
| 2000 | 2026-01-01 | 2031-01-01 | 2041-04-01 | [2000](https://shitboxgarage.com/classic-car-age-calculator/2000/?utm_source=github&utm_medium=open-data) |
| 2001 | 2027-01-01 | 2032-01-01 | 2042-04-01 | [2001](https://shitboxgarage.com/classic-car-age-calculator/2001/?utm_source=github&utm_medium=open-data) |
| 2002 | 2028-01-01 | 2033-01-01 | 2043-04-01 | [2002](https://shitboxgarage.com/classic-car-age-calculator/2002/?utm_source=github&utm_medium=open-data) |
| 2003 | 2029-01-01 | 2034-01-01 | 2044-04-01 | [2003](https://shitboxgarage.com/classic-car-age-calculator/2003/?utm_source=github&utm_medium=open-data) |
| 2004 | 2030-01-01 | 2035-01-01 | 2045-04-01 | [2004](https://shitboxgarage.com/classic-car-age-calculator/2004/?utm_source=github&utm_medium=open-data) |
| 2005 | 2031-01-01 | 2036-01-01 | 2046-04-01 | [2005](https://shitboxgarage.com/classic-car-age-calculator/2005/?utm_source=github&utm_medium=open-data) |
| 2006 | 2032-01-01 | 2037-01-01 | 2047-04-01 | [2006](https://shitboxgarage.com/classic-car-age-calculator/2006/?utm_source=github&utm_medium=open-data) |

## Checklists

| Language | Checklist | Printable / PDF |
| --- | --- | --- |
| en | [Project car pre-purchase inspection](checklists/en/project-car-inspection.md) | [printable](https://shitboxgarage.com/checklists/project-car-inspection/?utm_source=github&utm_medium=open-data) |
| es-ES | [Revisión antes de comprar un coche proyecto](checklists/es-ES/revision-coche-proyecto.md) | [printable](https://shitboxgarage.com/es/listas/revision-coche-proyecto/?utm_source=github&utm_medium=open-data) |
| en | [First start after long storage](checklists/en/first-start-after-storage.md) | [printable](https://shitboxgarage.com/checklists/first-start-after-storage/?utm_source=github&utm_medium=open-data) |
| es-ES | [Arrancar un coche que lleva años parado](checklists/es-ES/arrancar-coche-parado.md) | [printable](https://shitboxgarage.com/es/listas/arrancar-coche-parado/?utm_source=github&utm_medium=open-data) |
| en | [Laying up a project car for winter](checklists/en/winter-storage.md) | [printable](https://shitboxgarage.com/checklists/winter-storage/?utm_source=github&utm_medium=open-data) |
| es-ES | [Guardar un coche proyecto en invierno](checklists/es-ES/guardar-coche-invierno.md) | [printable](https://shitboxgarage.com/es/listas/guardar-coche-invierno/?utm_source=github&utm_medium=open-data) |
| en | [Track day preparation for a project car](checklists/en/track-day-preparation.md) | [printable](https://shitboxgarage.com/checklists/track-day-preparation/?utm_source=github&utm_medium=open-data) |
| es-ES | [Preparar el coche para un día de circuito](checklists/es-ES/preparar-tanda-circuito.md) | [printable](https://shitboxgarage.com/es/listas/preparar-tanda-circuito/?utm_source=github&utm_medium=open-data) |
| en | [Long road trip in an old car](checklists/en/old-car-road-trip.md) | [printable](https://shitboxgarage.com/checklists/old-car-road-trip/?utm_source=github&utm_medium=open-data) |
| es-ES | [Viaje largo con un coche viejo](checklists/es-ES/viaje-largo-coche-clasico.md) | [printable](https://shitboxgarage.com/es/listas/viaje-largo-coche-clasico/?utm_source=github&utm_medium=open-data) |

## How the numbers are calculated

- Tyre diameter = rim × 25.4 + 2 × (width × aspect / 100) mm; circumference = π × diameter (unloaded, so real rolling
  circumference is roughly 2–3% less). Speedometer: real speed = indicated × new diameter / old diameter.
- US: NHTSA's 25-year exemption counts from the date of manufacture. Spain: 30 years is one of the conditions for
  "vehículo histórico" (it also needs an inspection and cataloguing). UK: the historic vehicle tax class rolls each
  1 April for vehicles built before 1 January 40 years earlier. Always confirm with the official source.

## Licence

Data and checklists: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them anywhere, including
commercially; please credit **Shitbox Garage** with a link to https://shitboxgarage.com/.

Suggested credit: `Data: <a href="https://shitboxgarage.com/">Shitbox Garage</a> (CC BY 4.0)`

Generated 2026-11-30. Corrections and new sizes are welcome as issues or pull requests.
