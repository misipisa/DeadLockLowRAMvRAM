#     DeadLockLowRAMvRAM
По сути руководство о сильной дооптимизации потребления ОЗУ и VRAM 
Набор для запуска **Deadlock** на компьютерах с очень маленьким объёмом ОЗУ и
видеопамяти. Ориентир — системы уровня **8 ГБ RAM + 1–2 ГБ VRAM** (встроенная
графика); ниже этого порога сжимать конфигурацию уже некуда.

- **Проверено на:** Ryzen 5 3500U, Vega 8, 8 ГБ ОЗУ, NVMe SSD, 576p–720p.
- **Файлы которые были модифицированы:** [OptimizationLock Maxfps Ver.2.1](https://github.com/Sqooky/Sqooky-configs-or-Optimizationlock)
  от Sqooky. Все мои изменения можно найти через поиск `remi` прямо в файлах, структура
  оригинала сохранена.

> [!WARNING]
> **Никогда не добавляйте `-preload`.** На 8 ГБ ОЗУ он съедает остатки памяти
> и только убивает производительность; польза возможна лишь при большом
> объёме RAM/VRAM (может убрать часть фризов).
- **Не используйте чистильщики памяти и другие "super fps booster app"** вроде Mem Reduct. Они не очищают
  память, а выкидывают нужные игре данные из быстрой RAM в файл подкачки —
  отсюда фризы и просадки.

## Содержание

- [Состав репозитория](#состав-репозитория)
- [Параметры запуска](#параметры-запуска)
- [Обязательные моды](#обязательные-моды)
- [Подготовка Windows](#подготовка-windows)
- [Ручная установка](#ручная-установка)
- [Установка модов через Deadlock Mod Manager](#установка-модов-через-deadlock-mod-manager)
- [Настройки внутри игры](#настройки-внутри-игры)
- [Дополнительные ссылки](#дополнительные-ссылки)
- [Благодарности](#благодарности)

## Состав репозитория

| Файл | Куда класть | Зачем |
|---|---|---|
| [`autoexec.cfg`](autoexec.cfg) | `game\citadel\cfg\autoexec.cfg` | 94 cvar в 9 секциях: память, текстуры, свет, частицы, UI, звук. |
| [`gameinfo.gi`](gameinfo.gi) | `game\citadel\gameinfo.gi` | Конфиг Sqooky Maxfps с моими правками; уже включает путь к `addons`. |
| [UI Reduce](https://github.com/misipisa/DeadLockIgpuOpt/releases/download/mod_1.0/low_uiraw_dir.7z) | VPK в `game\citadel\addons\` | Сжатые UI-текстуры: меньше места на диске и быстрее загрузка меню. Больше информации можно найти в релизах |

## Параметры запуска

Вставьте строку целиком в **Steam → Deadlock → Свойства → Общие → Параметры
запуска**:

```text
-dx11 -forcenovsync -dev -nojoy -high +exec autoexec.cfg -particles 1 -softparticlesdefaultoff -particle_disable_diffuse
```

| Параметр | Что делает |
|---|---|
| `-dx11` | Запускает игру на DX11. Vulkan в Deadlock ест больше RAM/VRAM и после 40+ минут показывает странный перерасход памяти. |
| `-forcenovsync` | Отключает вертикальную синхронизацию. |
| `-dev` | Включает dev-режим игры. |
| `-nojoy` | Отключает поддержку геймпадов и джойстиков. |
| `-high` | Даёт процессу игры высокий приоритет в Windows. |
| `+exec autoexec.cfg` | Выполняет `autoexec.cfg` при старте игры. |
| `-particles 1` | Снижает детализацию и количество частиц. |
| `-softparticlesdefaultoff` | Отключает мягкие частицы по умолчанию. |
| `-particle_disable_diffuse` | Отключает диффузное освещение частиц. |

## Обязательные моды

Ссылки актуальны на момент написания. Все моды ставятся в
`game\citadel\addons\` — вручную или через Deadlock Mod Manager.

### Базовые моды
	//предоставляю сразу ссылки на скачивание, через DeadLockModManager скопируйте названия, в самом низу можно найти ссылки на страницы авторов.

1. **[Sqooky VRAM Texture Downscaler 1.2](https://github.com/Sqooky/Sqooky-configs-or-Optimizationlock/releases/download/mod_1.2/Texture.downscaler_v1_2.7z)**
   — пересобирает текстуры игры в 25% размера. Главный мод для 1–2 ГБ VRAM:
   меньше загрузок с диска и меньше расход видеопамяти при небольшой потере
   чёткости.
2. **[Clutter Be Gone](https://gamebanana.com/mods/722853)** — убирает лишние частицы.
   Я рекомендую три подмода с наименьшим влиянием на геймплей и что не убивает ясность игры:
   - [screenspace_city_73612.zip](https://gamebanana.com/dl/1926623)
   - [walker_a09d8.zip](https://gamebanana.com/dl/1926630)
   - [clean_door_a0c41.zip](https://gamebanana.com/dl/1926629)
3. **[No Snow/No Snow Particles](https://gamebanana.com/dl/1928967)**
   — Удаляет снег с текущего ивента (ооооочень большой буст фпс сейчас)
5. **[Highfps Souls Outline](https://gamebanana.com/dl/1919075)** — облегчённые
   контуры душ. Начинает помогать только если вы уже выжали 60+ FPS; ниже
   60 кадров мод бесполезен.
6. **[Ultra Competitive Clean Map & FPS Boost](https://gamebanana.com/dl/1856987)**
   — чистит карту.
7. **[Borderless Fullscreen Mod](https://gamebanana.com/dl/1848431)** — окно без
   рамки; полезен, когда ставите разрешение ниже родного разрешения монитора.
8. **[Low LOD FPS Patrons pack](https://gamebanana.com/dl/1929671)** — снижает
   детализацию LOD моделей патронов(ama hidden king ye ye).

### Мои файлы

- **[UI Reduce (low_uiraw_dir.7z)](https://github.com/misipisa/DeadLockIgpuOpt/releases/download/mod_1.0/low_uiraw_dir.7z)**
  — сжатые UI-текстуры (фоны героев, панорама, часть in-world UI): 279 МБ
  вместо ~1,4 ГБ. Грузится в лобби и меню, поэтому на FPS в матче почти не
  влияет, зато ускоряет загрузку и экономит место.
- **[`autoexec.cfg`](autoexec.cfg)** — все параметры и их отличия от общих
  конфигов описаны в комментариях внутри.
- **[`gameinfo.gi`](gameinfo.gi)** — база Sqooky Maxfps, все изменения
  перечислены выше и в комментариях внутри.

## Подготовка Windows

- **Файл подкачки:** вручную поставьте **25–30 ГБ** на SSD (или оставьте
  системный с запасом не меньше 24 ГБ). При 8 ГБ ОЗУ отключать его нельзя.
- **Чистая Windows:** готовых сборок и гайдов в интернете достаточно. Из
  интересных инструментов
  [ChrisTitusTech/winutil](https://github.com/ChrisTitusTech/winutil).
- **Defender (по крайней рекомендации):** добавьте папку Deadlock и
  `%LOCALAPPDATA%\Deadlock` в исключения — будет меньше микрофризов при
  подгрузке текстур или полностью удалите/отключите его через программу выше.

## Ручная установка

Путь `C:\Program Files (x86)\Steam\steamapps\common\Deadlock` приведён для
примера. Если библиотека Steam на другом диске, замените его на свой; ниже
он сокращён до `…\Deadlock`.

1. **Закройте Deadlock и Deadlock Mod Manager.** В Steam откройте
   **Deadlock → Управление → Просмотреть локальные файлы** — попадёте в
   `…\Deadlock\game\citadel`.
2. **Сделайте резервные копии (по желанию)** рядом с оригиналами:
   - `gameinfo.gi` → `gameinfo.gi.bak`;
   - `cfg\autoexec.cfg` → `autoexec.cfg.bak` (если файл уже есть);
3. **Пропишите параметры запуска** из раздела
   [Параметры запуска](#параметры-запуска) в свойствах Deadlock в Steam.
4. **Установите `autoexec.cfg`:** скопируйте файл из репозитория в
   `…\Deadlock\game\citadel\cfg\autoexec.cfg` с заменой. Если папки `cfg` нет,
   создайте её;
5. **Установите `gameinfo.gi`:** скопируйте файл из репозитория в
   `…\Deadlock\game\citadel\gameinfo.gi` с заменой. В нём уже есть строка
   `Game "citadel/addons"` в `SearchPaths`, поэтому папка `addons` читается
   сразу.
6. **Добавьте моды вручную** (если не используете DMM):
   - распакуйте архив мода (`.zip` / `.7z` / `.rar`) и найдите внутри файл
     `*.vpk` (обычно `pakNN_dir.vpk` или `*_dir.vpk`; в `low_uiraw_dir.7z`
     лежит `low_uiraw_dir.vpk`);
   - скопируйте VPK в `…\Deadlock\game\citadel\addons\` (создайте папку, если
     её нет) — только в корень, без подпапок;
   - переименуйте файл в `pakNN_dir.vpk`, где `NN` — свободный номер от `01`
     до `99`, например `pak01_dir.vpk`, `pak02_dir.vpk`. Игра загружает только
     имена такого вида; при конфликте двух модов побеждает меньший номер.

## Установка модов через Deadlock Mod Manager

[Deadlock Mod Manager](https://deadlockmods.app/download)
([GitHub](https://github.com/deadlock-mod-manager/deadlock-mod-manager)) сам
раскладывает VPK по `addons`, ведёт номера `pakNN` и включает/выключает моды.
На Windows его можно поставить командой `winget install --id=Stormix.DeadlockModManager`.

1. Запустите DMM и дайте ему найти папку Deadlock (обычно определяется сам;
   путь можно поправить в **Settings → Game**).
2. Перед заменой `autoexec.cfg` и `gameinfo.gi` из этого репозитория закройте
   и игру, и DMM. После первого запуска DMM проверьте, что ваши файлы на
   месте: менеджер умеет сам переписывать `gameinfo.gi` и autoexec.
3. Откройте **Mods Library → Add Local Mod** (или страницу добавления модов).
   Перетащите в область загрузки скачанный файл мода: `.vpk`,
   или сразу `.7z`, к примеру `low_uiraw_dir.7z` или архивы с GameBanana.
4. Укажите название (остальное необязательно), добавьте мод в библиотеку и
   включите его файл в списке модов.
> [!WARNING]
> 5. НЕ ЗАБУДЬТЕ ВКЛЮЧИТЬ МОДИФИКАЦИИ в менеджере!!!

## Настройки внутри игры
	//Некоторые настройки которые проверял буду указывать потерю fps в % от того что замерял

   - **В игре:** 
1. Разрешение экрана - поставьте окно 1280×720 и с помощью мода выбрать эксклюзивный в окне без рамки,
   render scale 85–100%, советую все таки 100%, если у вас родное разрешение 1080p,
   будет уменьшение пикселей в 1.5 раз что выглядит гораздо чётче.
2. Сглаживание сразу отключить как fsr(15 - 20%) так и fxaa(10 - 15%), в игре не самая лучшая реализация обоих видов сглаживания,
   ОЧЕНЬ СПОРНО, НЕ СОВЕТУЮ!!! АХТУНГ!!!
   если все таки режет глаз и у вас слабая видеокарта nvidia или встройка от amd,
   советую разблокировать их родные решения через панель управления nvidia или adrenalin,
   можете спросить у ИИ(nvidia fxaa(3 - 5%), morfological AA amd(2 - 15%)), (если adrenalin нету,
   так как я знаю что его не ставят из-за обилия багов, тогда вариантов на amd нет, встроеки intel вне моих знаний).
3. Все настройки из-за `gameinfo.gi` и так должны быть выкручены в 0,
   но если вдруг нет, поставьте вручную все настройки в минималки и заново скопируйте конфиг в игру.

## Дополнительные ссылки

Мой дискорд - remisya, если заходите меня исправить или дополнить, возможно вы нашли решение чего то лучше чем я, буду рад услышать как и дальше оптимизировать рухлять.

## Благодарности

- **[Sqooky](https://github.com/Sqooky/Sqooky-configs-or-Optimizationlock)** —
  за OptimizationLock Maxfps, конфиги и текстурный downscaler, ставший основой
  `gameinfo.gi`.
- Авторам модов с GameBanana: [Clutter Be Gone](https://gamebanana.com/mods/722853), [No Snow/No Snow Particles](https://gamebanana.com/mods/754408), [Highfps Souls Outline](https://gamebanana.com/mods/750917), [Ultra
  Competitive Clean Map](https://gamebanana.com/mods/730134), [Borderless Fullscreen](https://gamebanana.com/mods/727733) и [Low LOD FPS Patrons pack](https://gamebanana.com/mods/754647).
