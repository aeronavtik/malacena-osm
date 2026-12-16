# MalaCena OSM export (Польша)

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://malacena.pl/sklepy/) сайта MałaCena (malacena.pl): продуктовые магазины
и торговые центры, аптеки и промтовары, ориентиры (станции, автовокзалы, рынки, ратуши, больницы, почта, костёлы, музеи)
и автоматы приёма тары (butelkomaty) — только Польша, обрезка по официальной границе.

Копия [aeronavtik/maza-kaina-osm](https://github.com/aeronavtik/maza-kaina-osm) (выгрузка maza-kaina.lt) с польскими
границей (`ISO3166-1=PL`), тегом `name:pl` и сетями (одежда и дисконт: Pepco, KiK, TEDi, Action, Dealz, Smyk).

Зачем: все точки карты malacena.pl берутся из OSM (сайты сетей не обходим). Без выгрузки сайт ходит в общие серверы
Overpass раз в неделю по 16 прямоугольникам, а они часто перегружены.

Каждую ночь (00:45 UTC) GitHub Actions:

1. скачивает свежую выгрузку Польши с [OpenStreetMap France](https://download.openstreetmap.fr/extracts/europe/) (~2,4 ГБ, несколько минут), запасной источник — [Geofabrik](https://download.geofabrik.de/europe/poland.html);
2. вырезает Польшу по границе и оставляет нужные объекты утилитой [osmium](https://osmcode.org/osmium-tool/);
3. `build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`);
4. публикует их на GitHub Pages.

Если объектов подозрительно мало (продуктовых меньше 20 000 или прочих меньше 5 000), выгрузка не публикуется,
и на Pages остаются прежние файлы.

## Настройка (один раз)

1. Создайте на GitHub **публичный** репозиторий `malacena-osm` и загрузите в него содержимое этой папки, включая `.github/`.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. **Actions → OSM export → Run workflow** — первый запуск вручную.
4. Проверьте, что открывается `https://aeronavtik.github.io/malacena-osm/meta.json`.

Сайт ищет выгрузку по этому адресу сам (`OsmData::exportUrl`, настройка `stores.osm_export` его меняет). Пока
адрес не отвечает, импорт идёт через Overpass раз в неделю; когда выгрузка появится — сайт загружает каждый новый выпуск (раз в неделю).
