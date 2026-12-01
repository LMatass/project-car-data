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
- [Tyre size chart and equivalents](https://shitboxgarage.com/tyre-size-chart/?utm_source=github&utm_medium=open-data) · [Tabla de equivalencias](https://shitboxgarage.com/es/tabla-equivalencias-neumaticos/?utm_source=github&utm_medium=open-data)
- [Load index and speed rating chart](https://shitboxgarage.com/tyre-load-index-chart/?utm_source=github&utm_medium=open-data)
- [VIN decoder and recall check](https://shitboxgarage.com/vin/?utm_source=github&utm_medium=open-data)

## Put the charts on your site

Club, forum and tyre shop sites can show the live charts with a plain iframe
(no ads, no tracking): copy the code under "Add this chart to your site" on the
[tyre size chart](https://shitboxgarage.com/tyre-size-chart/?utm_source=github&utm_medium=open-data) or the
[load index chart](https://shitboxgarage.com/tyre-load-index-chart/?utm_source=github&utm_medium=open-data) (Spanish:
[tabla de equivalencias](https://shitboxgarage.com/es/tabla-equivalencias-neumaticos/?utm_source=github&utm_medium=open-data)).

## Files

| File | What it is |
| --- | --- |
| [data/tyre-sizes.csv](data/tyre-sizes.csv) | 91 common passenger and 4x4 sizes: sidewall, diameter, circumference, revs per km and mile |
| [data/tyre-comparisons.csv](data/tyre-comparisons.csv) | 256 popular size swaps: diameter change and real speed at an indicated 100 |
| [data/classic-car-age.csv](data/classic-car-age.csv) | Build years 1980–2006: US 25-year import, Spain 30-year historic and UK 40-year historic tax class dates |
| [data/tyre-load-index.csv](data/tyre-load-index.csv) | Load index 60–126: maximum load per tyre in kg and lb ([chart](https://shitboxgarage.com/tyre-load-index-chart/?utm_source=github&utm_medium=open-data)) |
| [data/tyre-speed-rating.csv](data/tyre-speed-rating.csv) | Speed ratings J to Y in km/h and mph |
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
| 155/80R13 | 175/70R13 | -0.52% | 99.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/155-80r13-vs-175-70r13/?utm_source=github&utm_medium=open-data) |
| 155/80R13 | 185/60R14 | -0.1% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/155-80r13-vs-185-60r14/?utm_source=github&utm_medium=open-data) |
| 155/80R13 | 175/65R14 | +0.85% | 100.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/155-80r13-vs-175-65r14/?utm_source=github&utm_medium=open-data) |
| 165/70R13 | 175/70R13 | +2.49% | 102.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/165-70r13-vs-175-70r13/?utm_source=github&utm_medium=open-data) |
| 175/70R13 | 185/70R13 | +2.43% | 102.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-70r13-vs-185-70r13/?utm_source=github&utm_medium=open-data) |
| 175/70R13 | 175/65R14 | +1.37% | 101.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-70r13-vs-175-65r14/?utm_source=github&utm_medium=open-data) |
| 185/70R13 | 195/60R14 | +0.07% | 100.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-70r13-vs-195-60r14/?utm_source=github&utm_medium=open-data) |
| 185/70R13 | 185/65R14 | +1.17% | 101.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-70r13-vs-185-65r14/?utm_source=github&utm_medium=open-data) |
| 165/70R14 | 175/65R14 | -0.6% | 99.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/165-70r14-vs-175-65r14/?utm_source=github&utm_medium=open-data) |
| 165/70R14 | 185/60R14 | -1.53% | 98.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/165-70r14-vs-185-60r14/?utm_source=github&utm_medium=open-data) |
| 165/70R14 | 205/50R15 | -0.1% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/165-70r14-vs-205-50r15/?utm_source=github&utm_medium=open-data) |
| 165/70R14 | 185/55R15 | -0.36% | 99.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/165-70r14-vs-185-55r15/?utm_source=github&utm_medium=open-data) |
| 175/65R14 | 185/65R14 | +2.23% | 102.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r14-vs-185-65r14/?utm_source=github&utm_medium=open-data) |
| 175/65R14 | 185/60R14 | -0.94% | 99.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r14-vs-185-60r14/?utm_source=github&utm_medium=open-data) |
| 175/65R14 | 195/60R14 | +1.11% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r14-vs-195-60r14/?utm_source=github&utm_medium=open-data) |
| 175/65R14 | 185/55R15 | +0.24% | 100.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r14-vs-185-55r15/?utm_source=github&utm_medium=open-data) |
| 175/65R14 | 205/50R15 | +0.5% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r14-vs-205-50r15/?utm_source=github&utm_medium=open-data) |
| 185/60R14 | 195/60R14 | +2.08% | 102.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r14-vs-195-60r14/?utm_source=github&utm_medium=open-data) |
| 185/60R14 | 185/65R14 | +3.2% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r14-vs-185-65r14/?utm_source=github&utm_medium=open-data) |
| 185/60R14 | 185/55R15 | +1.19% | 101.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r14-vs-185-55r15/?utm_source=github&utm_medium=open-data) |
| 185/65R14 | 195/60R14 | -1.09% | 98.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r14-vs-195-60r14/?utm_source=github&utm_medium=open-data) |
| 185/65R14 | 195/55R15 | -0.1% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r14-vs-195-55r15/?utm_source=github&utm_medium=open-data) |
| 185/65R14 | 185/60R15 | +1.16% | 101.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r14-vs-185-60r15/?utm_source=github&utm_medium=open-data) |
| 195/60R14 | 205/50R15 | -0.61% | 99.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-60r14-vs-205-50r15/?utm_source=github&utm_medium=open-data) |
| 195/60R14 | 195/55R15 | +1% | 101 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-60r14-vs-195-55r15/?utm_source=github&utm_medium=open-data) |
| 185/55R15 | 195/55R15 | +1.88% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r15-vs-195-55r15/?utm_source=github&utm_medium=open-data) |
| 185/55R15 | 185/60R15 | +3.17% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r15-vs-185-60r15/?utm_source=github&utm_medium=open-data) |
| 185/55R15 | 205/50R15 | +0.26% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r15-vs-205-50r15/?utm_source=github&utm_medium=open-data) |
| 185/55R15 | 195/50R15 | -1.45% | 98.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r15-vs-195-50r15/?utm_source=github&utm_medium=open-data) |
| 185/55R15 | 195/45R16 | -0.44% | 99.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r15-vs-195-45r16/?utm_source=github&utm_medium=open-data) |
| 185/55R15 | 205/45R16 | +1.09% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r15-vs-205-45r16/?utm_source=github&utm_medium=open-data) |
| 185/60R15 | 195/60R15 | +1.99% | 102 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r15-vs-195-60r15/?utm_source=github&utm_medium=open-data) |
| 185/60R15 | 185/65R15 | +3.07% | 103.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r15-vs-185-65r15/?utm_source=github&utm_medium=open-data) |
| 185/60R15 | 195/55R15 | -1.24% | 98.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r15-vs-195-55r15/?utm_source=github&utm_medium=open-data) |
| 185/60R15 | 195/50R16 | -0.27% | 99.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r15-vs-195-50r16/?utm_source=github&utm_medium=open-data) |
| 185/60R15 | 215/45R16 | -0.51% | 99.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-60r15-vs-215-45r16/?utm_source=github&utm_medium=open-data) |
| 185/65R15 | 195/65R15 | +2.09% | 102.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r15-vs-195-65r15/?utm_source=github&utm_medium=open-data) |
| 185/65R15 | 205/60R15 | +0.88% | 100.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r15-vs-205-60r15/?utm_source=github&utm_medium=open-data) |
| 185/65R15 | 195/60R15 | -1.05% | 99 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r15-vs-195-60r15/?utm_source=github&utm_medium=open-data) |
| 185/65R15 | 225/50R16 | +1.59% | 101.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-65r15-vs-225-50r16/?utm_source=github&utm_medium=open-data) |
| 195/50R15 | 205/50R15 | +1.74% | 101.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r15-vs-205-50r15/?utm_source=github&utm_medium=open-data) |
| 195/50R15 | 195/55R15 | +3.39% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r15-vs-195-55r15/?utm_source=github&utm_medium=open-data) |
| 195/50R15 | 195/45R16 | +1.02% | 101 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r15-vs-195-45r16/?utm_source=github&utm_medium=open-data) |
| 195/55R15 | 195/60R15 | +3.27% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r15-vs-195-60r15/?utm_source=github&utm_medium=open-data) |
| 195/55R15 | 205/50R15 | -1.6% | 98.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r15-vs-205-50r15/?utm_source=github&utm_medium=open-data) |
| 195/55R15 | 215/45R16 | +0.74% | 100.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r15-vs-215-45r16/?utm_source=github&utm_medium=open-data) |
| 195/55R15 | 205/45R16 | -0.77% | 99.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r15-vs-205-45r16/?utm_source=github&utm_medium=open-data) |
| 195/60R15 | 205/60R15 | +1.95% | 102 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-60r15-vs-205-60r15/?utm_source=github&utm_medium=open-data) |
| 195/60R15 | 195/65R15 | +3.17% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-60r15-vs-195-65r15/?utm_source=github&utm_medium=open-data) |
| 195/60R15 | 205/50R16 | -0.59% | 99.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-60r15-vs-205-50r16/?utm_source=github&utm_medium=open-data) |
| 195/60R15 | 195/55R16 | +0.96% | 101 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-60r15-vs-195-55r16/?utm_source=github&utm_medium=open-data) |
| 195/65R15 | 205/65R15 | +2.05% | 102 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-65r15-vs-205-65r15/?utm_source=github&utm_medium=open-data) |
| 195/65R15 | 205/60R15 | -1.18% | 98.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-65r15-vs-205-60r15/?utm_source=github&utm_medium=open-data) |
| 195/65R15 | 225/50R16 | -0.49% | 99.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-65r15-vs-225-50r16/?utm_source=github&utm_medium=open-data) |
| 205/50R15 | 205/45R16 | +0.84% | 100.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-50r15-vs-205-45r16/?utm_source=github&utm_medium=open-data) |
| 205/60R15 | 205/65R15 | +3.27% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r15-vs-205-65r15/?utm_source=github&utm_medium=open-data) |
| 205/60R15 | 225/50R16 | +0.7% | 100.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r15-vs-225-50r16/?utm_source=github&utm_medium=open-data) |
| 205/60R15 | 205/55R16 | +0.78% | 100.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r15-vs-205-55r16/?utm_source=github&utm_medium=open-data) |
| 195/50R16 | 205/50R16 | +1.66% | 101.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r16-vs-205-50r16/?utm_source=github&utm_medium=open-data) |
| 195/50R16 | 195/55R16 | +3.24% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r16-vs-195-55r16/?utm_source=github&utm_medium=open-data) |
| 195/50R16 | 215/45R16 | -0.25% | 99.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r16-vs-215-45r16/?utm_source=github&utm_medium=open-data) |
| 195/50R16 | 205/45R16 | -1.75% | 98.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r16-vs-205-45r16/?utm_source=github&utm_medium=open-data) |
| 195/50R16 | 215/40R17 | +0.4% | 100.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r16-vs-215-40r17/?utm_source=github&utm_medium=open-data) |
| 195/50R16 | 205/40R17 | -0.93% | 99.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-50r16-vs-205-40r17/?utm_source=github&utm_medium=open-data) |
| 195/55R16 | 205/55R16 | +1.77% | 101.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r16-vs-205-55r16/?utm_source=github&utm_medium=open-data) |
| 195/55R16 | 205/50R16 | -1.53% | 98.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r16-vs-205-50r16/?utm_source=github&utm_medium=open-data) |
| 195/55R16 | 215/45R17 | +0.71% | 100.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r16-vs-215-45r17/?utm_source=github&utm_medium=open-data) |
| 195/55R16 | 205/45R17 | -0.74% | 99.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-55r16-vs-205-45r17/?utm_source=github&utm_medium=open-data) |
| 205/45R16 | 215/45R16 | +1.52% | 101.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r16-vs-215-45r16/?utm_source=github&utm_medium=open-data) |
| 205/45R16 | 205/50R16 | +3.47% | 103.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r16-vs-205-50r16/?utm_source=github&utm_medium=open-data) |
| 205/45R16 | 205/40R17 | +0.83% | 100.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r16-vs-205-40r17/?utm_source=github&utm_medium=open-data) |
| 205/50R16 | 205/55R16 | +3.35% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-50r16-vs-205-55r16/?utm_source=github&utm_medium=open-data) |
| 205/50R16 | 215/45R16 | -1.88% | 98.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-50r16-vs-215-45r16/?utm_source=github&utm_medium=open-data) |
| 205/50R16 | 225/40R17 | +0.07% | 100.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-50r16-vs-225-40r17/?utm_source=github&utm_medium=open-data) |
| 205/50R16 | 205/45R17 | +0.8% | 100.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-50r16-vs-205-45r17/?utm_source=github&utm_medium=open-data) |
| 205/55R16 | 225/50R16 | -0.08% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-55r16-vs-225-50r16/?utm_source=github&utm_medium=open-data) |
| 205/55R16 | 245/40R17 | -0.65% | 99.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-55r16-vs-245-40r17/?utm_source=github&utm_medium=open-data) |
| 205/60R16 | 215/60R16 | +1.84% | 101.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r16-vs-215-60r16/?utm_source=github&utm_medium=open-data) |
| 205/60R16 | 205/65R16 | +3.14% | 103.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r16-vs-205-65r16/?utm_source=github&utm_medium=open-data) |
| 205/60R16 | 215/55R16 | -1.46% | 98.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r16-vs-215-55r16/?utm_source=github&utm_medium=open-data) |
| 205/60R16 | 225/50R17 | +0.67% | 100.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r16-vs-225-50r17/?utm_source=github&utm_medium=open-data) |
| 205/60R16 | 215/50R17 | -0.86% | 99.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-60r16-vs-215-50r17/?utm_source=github&utm_medium=open-data) |
| 215/45R16 | 215/40R17 | +0.65% | 100.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r16-vs-215-40r17/?utm_source=github&utm_medium=open-data) |
| 215/45R16 | 225/40R17 | +1.98% | 102 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r16-vs-225-40r17/?utm_source=github&utm_medium=open-data) |
| 215/55R16 | 215/60R16 | +3.34% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r16-vs-215-60r16/?utm_source=github&utm_medium=open-data) |
| 215/55R16 | 225/50R16 | -1.79% | 98.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r16-vs-225-50r16/?utm_source=github&utm_medium=open-data) |
| 215/55R16 | 235/45R17 | +0.06% | 100.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r16-vs-235-45r17/?utm_source=github&utm_medium=open-data) |
| 215/55R16 | 215/50R17 | +0.61% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r16-vs-215-50r17/?utm_source=github&utm_medium=open-data) |
| 215/60R16 | 225/60R16 | +1.81% | 101.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-60r16-vs-225-60r16/?utm_source=github&utm_medium=open-data) |
| 215/60R16 | 215/65R16 | +3.24% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-60r16-vs-215-65r16/?utm_source=github&utm_medium=open-data) |
| 215/60R16 | 215/55R17 | +0.59% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-60r16-vs-215-55r17/?utm_source=github&utm_medium=open-data) |
| 215/60R16 | 225/50R17 | -1.14% | 98.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-60r16-vs-225-50r17/?utm_source=github&utm_medium=open-data) |
| 215/65R16 | 215/70R16 | +3.13% | 103.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-65r16-vs-215-70r16/?utm_source=github&utm_medium=open-data) |
| 215/65R16 | 225/60R16 | -1.39% | 98.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-65r16-vs-225-60r16/?utm_source=github&utm_medium=open-data) |
| 215/65R16 | 235/55R17 | +0.64% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-65r16-vs-235-55r17/?utm_source=github&utm_medium=open-data) |
| 215/65R16 | 225/55R17 | -0.96% | 99 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-65r16-vs-225-55r17/?utm_source=github&utm_medium=open-data) |
| 225/50R16 | 225/45R17 | +0.46% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-50r16-vs-225-45r17/?utm_source=github&utm_medium=open-data) |
| 225/50R16 | 245/40R17 | -0.57% | 99.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-50r16-vs-245-40r17/?utm_source=github&utm_medium=open-data) |
| 235/65R16 | 235/70R16 | +3.3% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-65r16-vs-235-70r16/?utm_source=github&utm_medium=open-data) |
| 235/65R16 | 235/60R17 | +0.27% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-65r16-vs-235-60r17/?utm_source=github&utm_medium=open-data) |
| 265/70R16 | 265/75R16 | +3.41% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-70r16-vs-265-75r16/?utm_source=github&utm_medium=open-data) |
| 265/70R16 | 265/65R17 | -0.14% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-70r16-vs-265-65r17/?utm_source=github&utm_medium=open-data) |
| 285/70R16 | 285/75R16 | +3.54% | 103.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/285-70r16-vs-285-75r16/?utm_source=github&utm_medium=open-data) |
| 205/40R17 | 215/40R17 | +1.34% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-40r17-vs-215-40r17/?utm_source=github&utm_medium=open-data) |
| 205/40R17 | 205/45R17 | +3.44% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-40r17-vs-205-45r17/?utm_source=github&utm_medium=open-data) |
| 205/45R17 | 215/45R17 | +1.46% | 101.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r17-vs-215-45r17/?utm_source=github&utm_medium=open-data) |
| 205/45R17 | 225/40R17 | -0.73% | 99.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r17-vs-225-40r17/?utm_source=github&utm_medium=open-data) |
| 205/45R17 | 225/35R18 | -0.26% | 99.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-45r17-vs-225-35r18/?utm_source=github&utm_medium=open-data) |
| 215/40R17 | 225/40R17 | +1.32% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-40r17-vs-225-40r17/?utm_source=github&utm_medium=open-data) |
| 215/40R17 | 215/45R17 | +3.56% | 103.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-40r17-vs-215-45r17/?utm_source=github&utm_medium=open-data) |
| 215/40R17 | 225/35R18 | +1.81% | 101.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-40r17-vs-225-35r18/?utm_source=github&utm_medium=open-data) |
| 215/45R17 | 225/45R17 | +1.44% | 101.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r17-vs-225-45r17/?utm_source=github&utm_medium=open-data) |
| 215/45R17 | 215/50R17 | +3.44% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r17-vs-215-50r17/?utm_source=github&utm_medium=open-data) |
| 215/45R17 | 245/35R18 | +0.54% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r17-vs-245-35r18/?utm_source=github&utm_medium=open-data) |
| 215/45R17 | 215/40R18 | +0.62% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-45r17-vs-215-40r18/?utm_source=github&utm_medium=open-data) |
| 215/50R17 | 225/50R17 | +1.55% | 101.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-50r17-vs-225-50r17/?utm_source=github&utm_medium=open-data) |
| 215/50R17 | 215/55R17 | +3.32% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-50r17-vs-215-55r17/?utm_source=github&utm_medium=open-data) |
| 215/50R17 | 235/45R17 | -0.54% | 99.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-50r17-vs-235-45r17/?utm_source=github&utm_medium=open-data) |
| 215/50R17 | 225/45R17 | -1.93% | 98.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-50r17-vs-225-45r17/?utm_source=github&utm_medium=open-data) |
| 215/50R17 | 235/40R18 | -0.25% | 99.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-50r17-vs-235-40r18/?utm_source=github&utm_medium=open-data) |
| 215/50R17 | 245/40R18 | +0.99% | 101 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-50r17-vs-245-40r18/?utm_source=github&utm_medium=open-data) |
| 225/40R17 | 225/45R17 | +3.68% | 103.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r17-vs-225-45r17/?utm_source=github&utm_medium=open-data) |
| 225/40R17 | 225/35R18 | +0.47% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r17-vs-225-35r18/?utm_source=github&utm_medium=open-data) |
| 225/45R17 | 225/50R17 | +3.55% | 103.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r17-vs-225-50r17/?utm_source=github&utm_medium=open-data) |
| 225/45R17 | 245/40R17 | -1.02% | 99 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r17-vs-245-40r17/?utm_source=github&utm_medium=open-data) |
| 225/45R17 | 255/35R18 | +0.22% | 100.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r17-vs-255-35r18/?utm_source=github&utm_medium=open-data) |
| 225/50R17 | 225/55R17 | +3.43% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-50r17-vs-225-55r17/?utm_source=github&utm_medium=open-data) |
| 225/50R17 | 225/45R18 | +0.44% | 100.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-50r17-vs-225-45r18/?utm_source=github&utm_medium=open-data) |
| 225/50R17 | 245/40R18 | -0.55% | 99.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-50r17-vs-245-40r18/?utm_source=github&utm_medium=open-data) |
| 225/55R17 | 235/55R17 | +1.62% | 101.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-55r17-vs-235-55r17/?utm_source=github&utm_medium=open-data) |
| 225/55R17 | 225/60R17 | +3.31% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-55r17-vs-225-60r17/?utm_source=github&utm_medium=open-data) |
| 225/55R17 | 245/45R18 | -0.24% | 99.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-55r17-vs-245-45r18/?utm_source=github&utm_medium=open-data) |
| 225/55R17 | 235/45R18 | -1.56% | 98.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-55r17-vs-235-45r18/?utm_source=github&utm_medium=open-data) |
| 235/45R17 | 235/40R18 | +0.3% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-45r17-vs-235-40r18/?utm_source=github&utm_medium=open-data) |
| 235/45R17 | 255/35R18 | -1.18% | 98.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-45r17-vs-255-35r18/?utm_source=github&utm_medium=open-data) |
| 245/40R17 | 245/35R18 | +0.14% | 100.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-40r17-vs-245-35r18/?utm_source=github&utm_medium=open-data) |
| 245/40R17 | 255/35R18 | +1.26% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-40r17-vs-255-35r18/?utm_source=github&utm_medium=open-data) |
| 215/40R18 | 225/40R18 | +1.27% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-40r18-vs-225-40r18/?utm_source=github&utm_medium=open-data) |
| 215/40R18 | 225/35R19 | +1.73% | 101.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-40r18-vs-225-35r19/?utm_source=github&utm_medium=open-data) |
| 225/35R18 | 225/40R18 | +3.66% | 103.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-35r18-vs-225-40r18/?utm_source=github&utm_medium=open-data) |
| 225/40R18 | 235/40R18 | +1.26% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r18-vs-235-40r18/?utm_source=github&utm_medium=open-data) |
| 225/40R18 | 225/45R18 | +3.53% | 103.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r18-vs-225-45r18/?utm_source=github&utm_medium=open-data) |
| 225/40R18 | 245/35R18 | -1.33% | 98.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r18-vs-245-35r18/?utm_source=github&utm_medium=open-data) |
| 225/40R18 | 225/35R19 | +0.46% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-40r18-vs-225-35r19/?utm_source=github&utm_medium=open-data) |
| 225/45R18 | 235/45R18 | +1.36% | 101.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r18-vs-235-45r18/?utm_source=github&utm_medium=open-data) |
| 225/45R18 | 245/40R18 | -0.99% | 99 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r18-vs-245-40r18/?utm_source=github&utm_medium=open-data) |
| 225/45R18 | 255/35R19 | +0.21% | 100.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r18-vs-255-35r19/?utm_source=github&utm_medium=open-data) |
| 225/45R18 | 245/35R19 | -0.85% | 99.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-45r18-vs-245-35r19/?utm_source=github&utm_medium=open-data) |
| 235/40R18 | 245/40R18 | +1.24% | 101.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-40r18-vs-245-40r18/?utm_source=github&utm_medium=open-data) |
| 235/40R18 | 235/45R18 | +3.64% | 103.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-40r18-vs-235-45r18/?utm_source=github&utm_medium=open-data) |
| 235/40R18 | 255/35R18 | -1.47% | 98.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-40r18-vs-255-35r18/?utm_source=github&utm_medium=open-data) |
| 235/40R18 | 235/35R19 | +0.29% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-40r18-vs-235-35r19/?utm_source=github&utm_medium=open-data) |
| 235/45R18 | 245/45R18 | +1.35% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-45r18-vs-245-45r18/?utm_source=github&utm_medium=open-data) |
| 235/45R18 | 235/50R18 | +3.51% | 103.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-45r18-vs-235-50r18/?utm_source=github&utm_medium=open-data) |
| 235/45R18 | 255/35R19 | -1.14% | 98.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-45r18-vs-255-35r19/?utm_source=github&utm_medium=open-data) |
| 235/50R18 | 235/55R18 | +3.39% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-50r18-vs-235-55r18/?utm_source=github&utm_medium=open-data) |
| 235/50R18 | 255/40R19 | -0.81% | 99.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-50r18-vs-255-40r19/?utm_source=github&utm_medium=open-data) |
| 235/50R18 | 245/45R19 | +1.57% | 101.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-50r18-vs-245-45r19/?utm_source=github&utm_medium=open-data) |
| 245/35R18 | 255/35R18 | +1.11% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-35r18-vs-255-35r18/?utm_source=github&utm_medium=open-data) |
| 245/35R18 | 245/40R18 | +3.9% | 103.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-35r18-vs-245-40r18/?utm_source=github&utm_medium=open-data) |
| 245/40R18 | 245/45R18 | +3.75% | 103.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-40r18-vs-245-45r18/?utm_source=github&utm_medium=open-data) |
| 245/40R18 | 245/35R19 | +0.14% | 100.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-40r18-vs-245-35r19/?utm_source=github&utm_medium=open-data) |
| 225/35R19 | 235/35R19 | +1.09% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-35r19-vs-235-35r19/?utm_source=github&utm_medium=open-data) |
| 235/35R19 | 245/35R19 | +1.08% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-35r19-vs-245-35r19/?utm_source=github&utm_medium=open-data) |
| 245/35R19 | 255/35R19 | +1.07% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-35r19-vs-255-35r19/?utm_source=github&utm_medium=open-data) |
| 255/35R19 | 255/40R19 | +3.86% | 103.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/255-35r19-vs-255-40r19/?utm_source=github&utm_medium=open-data) |
| 235/75R15 | 235/70R16 | +0.26% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-75r15-vs-235-70r16/?utm_source=github&utm_medium=open-data) |
| 175/65R15 | 185/65R15 | +2.14% | 102.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r15-vs-185-65r15/?utm_source=github&utm_medium=open-data) |
| 175/65R15 | 185/60R15 | -0.9% | 99.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r15-vs-185-60r15/?utm_source=github&utm_medium=open-data) |
| 175/65R15 | 195/60R15 | +1.07% | 101.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r15-vs-195-60r15/?utm_source=github&utm_medium=open-data) |
| 175/65R15 | 185/55R16 | +0.23% | 100.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r15-vs-185-55r16/?utm_source=github&utm_medium=open-data) |
| 175/65R15 | 205/50R16 | +0.48% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/175-65r15-vs-205-50r16/?utm_source=github&utm_medium=open-data) |
| 195/45R16 | 205/45R16 | +1.55% | 101.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-45r16-vs-205-45r16/?utm_source=github&utm_medium=open-data) |
| 195/45R16 | 195/50R16 | +3.35% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/195-45r16-vs-195-50r16/?utm_source=github&utm_medium=open-data) |
| 185/55R16 | 195/55R16 | +1.8% | 101.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r16-vs-195-55r16/?utm_source=github&utm_medium=open-data) |
| 185/55R16 | 205/50R16 | +0.25% | 100.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r16-vs-205-50r16/?utm_source=github&utm_medium=open-data) |
| 185/55R16 | 195/50R16 | -1.39% | 98.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r16-vs-195-50r16/?utm_source=github&utm_medium=open-data) |
| 185/55R16 | 225/40R17 | +0.31% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r16-vs-225-40r17/?utm_source=github&utm_medium=open-data) |
| 185/55R16 | 215/40R17 | -1% | 99 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/185-55r16-vs-215-40r17/?utm_source=github&utm_medium=open-data) |
| 205/65R15 | 215/55R16 | -0.71% | 99.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r15-vs-215-55r16/?utm_source=github&utm_medium=open-data) |
| 205/65R15 | 205/60R16 | +0.76% | 100.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r15-vs-205-60r16/?utm_source=github&utm_medium=open-data) |
| 205/65R16 | 215/65R16 | +1.93% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r16-vs-215-65r16/?utm_source=github&utm_medium=open-data) |
| 205/65R16 | 225/60R16 | +0.52% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r16-vs-225-60r16/?utm_source=github&utm_medium=open-data) |
| 205/65R16 | 215/60R16 | -1.26% | 98.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r16-vs-215-60r16/?utm_source=github&utm_medium=open-data) |
| 205/65R16 | 215/55R17 | -0.68% | 99.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r16-vs-215-55r17/?utm_source=github&utm_medium=open-data) |
| 205/65R16 | 225/55R17 | +0.95% | 101 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-65r16-vs-225-55r17/?utm_source=github&utm_medium=open-data) |
| 215/55R17 | 225/55R17 | +1.65% | 101.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r17-vs-225-55r17/?utm_source=github&utm_medium=open-data) |
| 215/55R17 | 225/50R17 | -1.72% | 98.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r17-vs-225-50r17/?utm_source=github&utm_medium=open-data) |
| 215/55R17 | 235/45R18 | +0.06% | 100.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r17-vs-235-45r18/?utm_source=github&utm_medium=open-data) |
| 215/55R17 | 225/45R18 | -1.29% | 98.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-55r17-vs-225-45r18/?utm_source=github&utm_medium=open-data) |
| 225/60R16 | 225/55R17 | +0.43% | 100.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-60r16-vs-225-55r17/?utm_source=github&utm_medium=open-data) |
| 225/60R17 | 235/60R17 | +1.71% | 101.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-60r17-vs-235-60r17/?utm_source=github&utm_medium=open-data) |
| 225/60R17 | 225/65R17 | +3.21% | 103.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-60r17-vs-225-65r17/?utm_source=github&utm_medium=open-data) |
| 225/60R17 | 235/55R17 | -1.64% | 98.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-60r17-vs-235-55r17/?utm_source=github&utm_medium=open-data) |
| 225/60R17 | 235/50R18 | -1.37% | 98.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-60r17-vs-235-50r18/?utm_source=github&utm_medium=open-data) |
| 225/60R17 | 235/55R18 | +1.98% | 102 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-60r17-vs-235-55r18/?utm_source=github&utm_medium=open-data) |
| 225/65R17 | 235/60R17 | -1.45% | 98.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-65r17-vs-235-60r17/?utm_source=github&utm_medium=open-data) |
| 225/65R17 | 235/55R18 | -1.19% | 98.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-65r17-vs-235-55r18/?utm_source=github&utm_medium=open-data) |
| 225/65R17 | 255/55R18 | +1.85% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-65r17-vs-255-55r18/?utm_source=github&utm_medium=open-data) |
| 235/55R17 | 235/60R17 | +3.4% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-55r17-vs-235-60r17/?utm_source=github&utm_medium=open-data) |
| 235/55R17 | 235/50R18 | +0.28% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-55r17-vs-235-50r18/?utm_source=github&utm_medium=open-data) |
| 235/55R17 | 245/45R18 | -1.83% | 98.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-55r17-vs-245-45r18/?utm_source=github&utm_medium=open-data) |
| 235/60R17 | 235/55R18 | +0.27% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-60r17-vs-235-55r18/?utm_source=github&utm_medium=open-data) |
| 235/55R18 | 235/60R18 | +3.28% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-55r18-vs-235-60r18/?utm_source=github&utm_medium=open-data) |
| 235/55R18 | 245/45R19 | -1.76% | 98.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-55r18-vs-245-45r19/?utm_source=github&utm_medium=open-data) |
| 235/60R18 | 255/55R18 | -0.2% | 99.8 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-60r18-vs-255-55r18/?utm_source=github&utm_medium=open-data) |
| 245/45R18 | 255/40R19 | +1.31% | 101.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-45r18-vs-255-40r19/?utm_source=github&utm_medium=open-data) |
| 205/75R15 | 215/75R15 | +2.18% | 102.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-75r15-vs-215-75r15/?utm_source=github&utm_medium=open-data) |
| 205/75R15 | 215/65R16 | -0.38% | 99.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-75r15-vs-215-65r16/?utm_source=github&utm_medium=open-data) |
| 205/75R15 | 225/60R16 | -1.76% | 98.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/205-75r15-vs-225-60r16/?utm_source=github&utm_medium=open-data) |
| 215/75R15 | 215/70R16 | +0.55% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-75r15-vs-215-70r16/?utm_source=github&utm_medium=open-data) |
| 215/75R15 | 235/65R16 | +1.19% | 101.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-75r15-vs-235-65r16/?utm_source=github&utm_medium=open-data) |
| 215/70R16 | 225/70R16 | +1.98% | 102 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-70r16-vs-225-70r16/?utm_source=github&utm_medium=open-data) |
| 215/70R16 | 235/65R16 | +0.64% | 100.6 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-70r16-vs-235-65r16/?utm_source=github&utm_medium=open-data) |
| 215/70R16 | 225/60R17 | -0.79% | 99.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-70r16-vs-225-60r17/?utm_source=github&utm_medium=open-data) |
| 215/70R16 | 235/60R17 | +0.9% | 100.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/215-70r16-vs-235-60r17/?utm_source=github&utm_medium=open-data) |
| 225/70R16 | 235/70R16 | +1.94% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-70r16-vs-235-70r16/?utm_source=github&utm_medium=open-data) |
| 225/70R16 | 225/75R16 | +3.12% | 103.1 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-70r16-vs-225-75r16/?utm_source=github&utm_medium=open-data) |
| 225/70R16 | 235/65R16 | -1.32% | 98.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-70r16-vs-235-65r16/?utm_source=github&utm_medium=open-data) |
| 225/70R16 | 225/65R17 | +0.4% | 100.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-70r16-vs-225-65r17/?utm_source=github&utm_medium=open-data) |
| 225/70R16 | 235/60R17 | -1.05% | 98.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-70r16-vs-235-60r17/?utm_source=github&utm_medium=open-data) |
| 225/75R16 | 245/70R16 | +0.74% | 100.7 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-75r16-vs-245-70r16/?utm_source=github&utm_medium=open-data) |
| 225/75R16 | 235/70R16 | -1.14% | 98.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/225-75r16-vs-235-70r16/?utm_source=github&utm_medium=open-data) |
| 235/70R16 | 245/70R16 | +1.9% | 101.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/235-70r16-vs-245-70r16/?utm_source=github&utm_medium=open-data) |
| 245/70R16 | 245/75R16 | +3.27% | 103.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-70r16-vs-245-75r16/?utm_source=github&utm_medium=open-data) |
| 245/75R16 | 265/70R16 | +0.45% | 100.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-75r16-vs-265-70r16/?utm_source=github&utm_medium=open-data) |
| 245/75R16 | 265/65R17 | +0.31% | 100.3 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/245-75r16-vs-265-65r17/?utm_source=github&utm_medium=open-data) |
| 265/75R16 | 285/70R16 | +0.19% | 100.2 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-75r16-vs-285-70r16/?utm_source=github&utm_medium=open-data) |
| 265/75R16 | 265/70R17 | -0.14% | 99.9 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-75r16-vs-265-70r17/?utm_source=github&utm_medium=open-data) |
| 265/65R17 | 265/70R17 | +3.41% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-65r17-vs-265-70r17/?utm_source=github&utm_medium=open-data) |
| 265/70R17 | 275/65R18 | +1.48% | 101.5 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/265-70r17-vs-275-65r18/?utm_source=github&utm_medium=open-data) |
| 275/65R18 | 275/70R18 | +3.38% | 103.4 km/h | [compare](https://shitboxgarage.com/tyre-size-calculator/275-65r18-vs-275-70r18/?utm_source=github&utm_medium=open-data) |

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

Generated 2026-12-01. Corrections and new sizes are welcome as issues or pull requests.
