# Карта расстояний G25 · G25 Distance Map

Интерактивная карта генетических расстояний по координатам Eurogenes Global25.
Interactive genetic distance map for Eurogenes Global25 coordinates.

**Открыть · Open:** https://robinyoter.github.io/g25-distance-map/

Интерфейс на русском и английском, светлая и тёмная тема переключаются в шапке.
The interface is available in Russian and English, with a light and dark theme switch in the header.

## Что умеет

- Встроенная база Global25: 11 899 современных образцов, 1 085 популяций, 592 народа, 19 регионов
- Свои координаты в формате Vahaduo: `Популяция:Образец,PC1,…,PC25`
- Три режима базы: отдельные образцы, средние по популяциям или по народам (Turkish_Kayseri, Turkish_Antalya… → Turkish)
- Расстояния во всех 25 измерениях, список ближайших групп и образцов
- Карты: MDS, радар от выбранной группы с точными расстояниями, PCA, исходные оси PC1/PC2
- Матрица расстояний, дерево UPGMA, оценка искажений карты (stress и диаграмма Шепарда)
- Карта мира: суша окрашена по генетическому расстоянию от выбранной группы или своего образца до 987 популяций базы, 12 областей от всего мира до Кавказа, свои пороги цвета («Красный до», «Синий от») и три проекции: Миллер, Меркатор, равнопромежуточная
- Древние эпохи на карте мира: бронзовый век, железный век, римское время и Средневековье — 1 169 древних популяций (5 253 образца) на местах раскопок; древнюю популяцию можно сделать целью и сравнить с современными
- Цвет по регионам, объединение групп в пулы, исключение выбросов, экспорт координат пулов и матрицы в CSV

Всё считается в браузере. Ваши координаты никуда не отправляются и хранятся только в вашем браузере.

## Features

- Built-in Global25 base: 11,899 modern samples, 1,085 populations, 592 peoples, 19 regions
- Your own coordinates in Vahaduo format: `Population:Sample,PC1,…,PC25`
- Three base modes: individual samples, population averages or people averages (Turkish_Kayseri, Turkish_Antalya… → Turkish)
- Distances across all 25 dimensions, nearest groups and samples
- Maps: MDS, a radar with exact distances from the selected group, PCA, raw PC1/PC2 axes
- Distance matrix, UPGMA tree, map distortion check (stress and a Shepard diagram)
- World map: land coloured by the genetic distance from the selected group or your own sample to 987 base populations, 12 areas from the whole world down to the Caucasus, your own colour thresholds (Red up to, Blue from) and three projections: Miller, Mercator, equirectangular
- Ancient eras on the world map: Bronze Age, Iron Age, Roman period and Middle Ages — 1,169 ancient populations (5,253 samples) at their dig sites; an ancient population can be the target and compared with present-day ones
- Colour by region, pooling and merging groups, outlier exclusion, export of pool coordinates and the matrix as CSV

Everything runs in the browser. Your coordinates are never uploaded and stay in your browser only.

## Данные · Data

Координаты взяты из [Eurogenes Global25](https://eurogenes.blogspot.com/2019/07/getting-most-out-of-global25_12.html) (Davidski): файл `Global25_PCA_modern_scaled.txt`, скачан 26.11.2026. Права на данные принадлежат их автору. Регион каждой популяции определён по названию народа, у переселенцев и смешанных групп он условный.

Места популяций на карте мира расставлены вручную по происхождению народа и приблизительны; диаспоры и выбросы на карту не попадают. Контуры стран — [Natural Earth](https://www.naturalearthdata.com/) (общественное достояние) из пакета [world-atlas](https://github.com/topojson/world-atlas), файл `data/countries-50m.json`.

Древние образцы — файл Davidski `Global25_PCA_scaled.txt` (скачан 05.12.2026). Место раскопок и дата каждого образца взяты из [Allen Ancient DNA Resource](https://reich.hms.harvard.edu/allen-ancient-dna-resource-aadr-downloadable-genotypes-present-day-and-ancient-dna-data) (AADR v66, Mallick et al. 2024); для 17 групп, которых там нет, место и дата расставлены вручную по названию. Популяция стоит в среднем месте своих раскопок, эпоха выбрана по средней дате её образцов. Файл: `data/g25_ancient.txt`.

Coordinates come from [Eurogenes Global25](https://eurogenes.blogspot.com/2019/07/getting-most-out-of-global25_12.html) (Davidski), file `Global25_PCA_modern_scaled.txt`, downloaded 2026-11-26. All rights to the data belong to its author. Regions are assigned by population name and are approximate for migrant and mixed groups.

Ancient samples come from Davidski’s `Global25_PCA_scaled.txt` (downloaded 2026-12-05). Each sample’s dig site and date come from the [Allen Ancient DNA Resource](https://reich.hms.harvard.edu/allen-ancient-dna-resource-aadr-downloadable-genotypes-present-day-and-ancient-dna-data) (AADR v66, Mallick et al. 2024); 17 groups missing there were placed and dated by hand from their names. Each population sits at the average of its dig sites, and its era follows the average date of its samples. File: `data/g25_ancient.txt`.

Population locations on the world map were placed by hand at each people’s origin and are approximate; diasporas and outliers are left off the map. Country outlines are [Natural Earth](https://www.naturalearthdata.com/) (public domain) from the [world-atlas](https://github.com/topojson/world-atlas) package, file `data/countries-50m.json`.

## Запуск у себя · Running locally

Это один файл `index.html`, база `data/g25_modern_scaled.txt` и контуры стран `data/countries-50m.json`. Страницу нужно открывать через веб-сервер. Для карты мира нужен интернет: библиотеки d3-geo и topojson-client загружаются с jsDelivr.
It is a single `index.html`, the base `data/g25_modern_scaled.txt` and the country outlines `data/countries-50m.json`. Serve the folder with any web server; the world map also needs the internet to load d3-geo and topojson-client from jsDelivr:

```
python -m http.server
```
