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
- Цвет по регионам, объединение групп в пулы, исключение выбросов, экспорт координат пулов и матрицы в CSV

Всё считается в браузере. Ваши координаты никуда не отправляются и хранятся только в вашем браузере.

## Features

- Built-in Global25 base: 11,899 modern samples, 1,085 populations, 592 peoples, 19 regions
- Your own coordinates in Vahaduo format: `Population:Sample,PC1,…,PC25`
- Three base modes: individual samples, population averages or people averages (Turkish_Kayseri, Turkish_Antalya… → Turkish)
- Distances across all 25 dimensions, nearest groups and samples
- Maps: MDS, a radar with exact distances from the selected group, PCA, raw PC1/PC2 axes
- Distance matrix, UPGMA tree, map distortion check (stress and a Shepard diagram)
- Colour by region, pooling and merging groups, outlier exclusion, export of pool coordinates and the matrix as CSV

Everything runs in the browser. Your coordinates are never uploaded and stay in your browser only.

## Данные · Data

Координаты взяты из [Eurogenes Global25](https://eurogenes.blogspot.com/2019/07/getting-most-out-of-global25_12.html) (Davidski): файл `Global25_PCA_modern_scaled.txt`, скачан 26.11.2026. Права на данные принадлежат их автору. Регион каждой популяции определён по названию народа, у переселенцев и смешанных групп он условный.

Coordinates come from [Eurogenes Global25](https://eurogenes.blogspot.com/2019/07/getting-most-out-of-global25_12.html) (Davidski), file `Global25_PCA_modern_scaled.txt`, downloaded 2026-11-26. All rights to the data belong to its author. Regions are assigned by population name and are approximate for migrant and mixed groups.

## Запуск у себя · Running locally

Это один файл `index.html` и файл базы `data/g25_modern_scaled.txt`. Страницу нужно открывать через веб-сервер.
It is a single `index.html` plus the base file `data/g25_modern_scaled.txt`. Serve the folder with any web server:

```
python -m http.server
```
