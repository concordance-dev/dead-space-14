# Rigs

Модульные костюмы RIG (Resource Integration Gear).
Всего: 53 типа костюмов (530 RSI внутри папок костюмов) + 3 общих пакета фреймов и контроллеров, всего 533 RSI (1 711 состояний, 32x32).

## Структура каталога костюма

Каждый каталог `Rigs/<suit_id>/` содержит 10 пакетов RSI:

- `icons.rsi` — иконки деталей в инвентаре (обычные и `_sealed`)
- `suit.rsi` — нагрудник на теле (`normal`, `sealed`)
- `helmet.rsi` — шлем на теле (`normal`, `sealed`)
- `gloves.rsi` — перчатки на теле (`normal`, `sealed`)
- `boots.rsi` — ботинки на теле (`normal`, `sealed`)
- `control.rsi` — блок управления на спине (`normal`, `sealed`)
- `unsealed.rsi` — полный набор слоёв в расстёгнутом виде (`control`, `suit`, `helmet`, `gloves`, `boots`)
- `sealed.rsi` — полный набор слоёв в герметичном виде (`control`, `suit`, `helmet`, `gloves`, `boots`)
- `inhand_left.rsi`, `inhand_right.rsi` — отображение контроллера в руках

Общие пакеты: [Rig_Frames.rsi](Rig_Frames.rsi), [control_inhand_left.rsi](control_inhand_left.rsi), [control_inhand_right.rsi](control_inhand_right.rsi).

Смежные ассеты для механики RIG: [Items/Rig_Modules.rsi](../Items/Rig_Modules.rsi), [HUDs/Healthbars_And_Modules.rsi](../HUDs/Healthbars_And_Modules.rsi), [Clothing/Back/rig_back.rsi](../Clothing/Back/rig_back.rsi), [Environment/Machines/store.rsi](../Environment/Machines/store.rsi), [Environment/Machines/suit_kiosk.rsi](../Environment/Machines/suit_kiosk.rsi), [Environment/Machines/suit_storage.rsi](../Environment/Machines/suit_storage.rsi).

## Костюмы (53)

### Инженерные, горнодобывающие и глубоководные (CEC)
- `standard_engineer`, `standard_engineer_anodized`, `standard_engineer_burnished`, `standard_engineer_forged`, `forged_legacy`
- `intermediate_engineer`, `intermediate_engineer_anodized`, `intermediate_engineer_burnished`, `intermediate_engineer_forged`, `intermediate_engineer_survivor`
- `advanced_engineer`, `advanced_engineer_anodized`, `advanced_engineer_burnished`, `advanced_engineer_forged`, `advanced_engineering`
- `legacy_standard_engineer`, `firesuit`
- `vintage`, `heavy_vintage`, `vintage_heavy_legacy`, `hazard_diving`, `elite_diving`
- `standard_miner`, `intermediate_miner`, `advanced_miner`, `excavation`

### Гражданские, медицинские и специальные
- `med`
- `emergency`, `eva_emergency`
- `astro`
- `hacker`
- `advanced`, `marksman`, `wasp`

### Охрана и армия (PCSI / EDF / Sprawl)
- `pcsi`, `pcsi_riot`, `pcsi_survivor`
- `security_standard`, `riot`, `patrol`
- `adv_soldier`, `adv_soldier_dark`, `special_forces`, `venture`, `carver`

### Экспедиционные (SCAF) и юнитологи
- `arctic_survival`, `witness`
- `scaf_elite`, `scaf_legionnaire`, `scaf_sharpshooter`
- `advanced_engineer_unitologist`, `security_standard_zealot`, `bloated`

---

## Механика работы RIG (референс по DS13 для переноса на SS14)

Спецификация составлена по исходному коду всех трёх репозиториев `DS-13-Dev-Team` (`Dead-Space-13-Old`, `DS13-1.0`, `DS13-2.0`).

### 1. Основа системы: спинной блок `control`

Во всех версиях основа RIG — это **не сам скафандр, а спинной блок управления (`control`)**, который надевается в слот спины (`back`, замена рюкзака):

- В `Dead-Space-13-Old` — `/obj/item/weapon/rig` (классический Baystation hardsuit).
- В `DS13-1.0` — `/obj/item/rig` (переработанный Dead Space hardsuit, предметы на полу/в руке из `rig_frames`, на спине из `rig_back`).
- В `DS13-2.0` — переезд на TGStation MODsuit (`/obj/item/mod/control` с темами `/datum/mod_theme/deadspace/*`).

Внутри `control` физически хранятся:

1. **Четыре выдвижных элемента костюма** (`suit` / `chest`, `helmet`, `gloves`, `boots`) либо `null` (у бескостюмного гражданского варианта в `DS13-1.0`).
2. **Питание и воздух:**
   - В `Old` и `1.0`: батарейка (`cell`, по умолчанию `/obj/item/cell/high`) и воздушный баллон (`air_supply`, по умолчанию `/obj/item/tank/oxygen`) находятся прямо внутри `control`.
   - В `2.0`: в `control` ставится энергоядро `/obj/item/mod/core` (`standard` с батарейкой `cell` внутри или `infinite`); воздушный баллон носится отдельно (маска + слот на костюме/в кармане).
3. **Установленные модули** ([Items/Rig_Modules.rsi](../Items/Rig_Modules.rsi)).
4. **Оверлеи спины** ([HUDs/Healthbars_And_Modules.rsi](../HUDs/Healthbars_And_Modules.rsi)): индикатор здоровья на позвоночнике (`healthbar_100`..`healthbar_0`), свет фонаря, джетпак, кинезис, огнемёт и др.

### 2. Жизненный цикл костюма: Сложен -> Развёрнут (`unsealed`) -> Герметизирован (`sealed`)

1. **Сложен на спине (`control` надет в `back`):**
   - Части костюма лежат внутри предмета `control`, слоты тела (`head`, `outerClothing`, `gloves`, `shoes`) свободны.
   - Персонаж отображается в обычной одежде, а на спине виден только позвоночный блок `control.rsi` и активные спинные оверлеи.
2. **Развёртывание (`Deploy` -> `normal` / `unsealed`):**
   - Куски выдвигаются из `control` в слоты головы, верхней одежды, перчаток и обуви.
   - На развёрнутые части вешается запрет снятия (`canremove = 0` в `Old`/`1.0`, `TRAIT_NODROP` в `2.0`), чтобы элементы нельзя было снять по отдельности в обход `control`.
   - Если слот уже занят обычной вещью: в `Old`/`1.0` эта часть не развернётся до освобождения слота; в `DS13-2.0` для перчаток и ботинок есть `CAN_OVERSLOT = TRUE` (MOD временно прячет надетые перчатки/обувь внутрь себя и возвращает при сворачивании).
   - В состоянии `normal` ([unsealed.rsi](pcsi/unsealed.rsi)) броня надета, но герметизации нет: шлем открыт, защита от вакуума и перепада давления выключена.
   - В `DS13-1.0` даже при активном костюме разрешено отдельно убирать и доставать шлем и перчатки (`toggleable_while_active = list("helmet", "gauntlets")`).
3. **Герметизация (`Toggle RIG` / `Activate` -> `sealed`):**
   - Происходит с поэтапной задержкой по частям (`SEAL_DELAY = 30` в `Old`, `SEAL_DELAY = 10` в `1.0`, а расстёгивание в `1.0` идёт в 2 раза быстрее; в `2.0` шаг задаётся `activation_step_time`).
   - Все части переключаются в спрайты `_sealed` ([sealed.rsi](pcsi/sealed.rsi)):
     - Включается герметичность и защита от давления/вакуума (`STOPPRESSUREDAMAGE` / `AIRTIGHT`), 100% биозащита (`bio = 100`) и термозащита (`heat_protection` / `cold_protection`).
     - Скрывается одежда под скафандром (`HIDEJUMPSUIT`) и маска/лицо/волосы шлемом (`HIDEMASK`, закрытие глаз и рта).
     - Переключается модификатор скорости (`offline_slowdown` / `slowdown_inactive` -> `online_slowdown` / `slowdown_active`).
     - В `DS13-1.0` включаются **автоматические шины на переломы** (`check_limb_support` / `supporting_limbs`): герметичный и заряженный костюм фиксирует сломанные конечности носителя.
   - **Разряд батареи (`offline`):** при нуле заряда в `Old`/`1.0` костюм переходит в `offline` — резко растёт штраф к скорости (`offline_slowdown`), визор затемняется (`offline_vision_restriction`), шины и все модули выключаются.

### 3. Гражданский RIG (`CEC Civilian`, `slim`, `inap`) и `ds_generic_rig`

**Гражданский RIG — это физический, надеваемый и снимаемый предмет в слоте спины (`back`), а не встроенный пассивный оверлей на одежде.** Если слот спины пустой или там обычный рюкзак — ни позвоночника, ни шкалы здоровья на персонаже нет.

- **Реализация в `DS13-1.0` (`/obj/item/rig/civilian`, `/slim`, `/inap`):**
  - Вся броня отключена (`chest_type = null`, `helm_type = null`, `boot_type = null`, `glove_type = null`).
  - В комплекте с завода стоят `/obj/item/rig_module/healthbar` и `/obj/item/rig_module/storage/light` (16 л внутреннего хранилища, заменяющего рюкзак).
  - При создании персонажа через лоадаут (`cost = 0`) ставится в `slot_back` с флагом `OUTFIT_ADJUSTMENT_SKIP_BACKPACK` (вместо обычного рюкзака) и сразу переводится в активный режим через `toggle_seals(..., instant = TRUE)`.
  - Поскольку части брони равны `null`, проверка `suit_is_deployed()` сразу проходит, костюм становится активным и поверх спинного блока рисуются оверлеи модулей (полоса здоровья `healthbar_100`..`healthbar_0`).
  - Модули с флагом `require_suit = TRUE` в гражданский RIG без нагрудника не ставятся.
- **Реализация в `DS13-2.0`:**
  - Для повседневного ношения сделаны обычные рюкзаки/сумки/баулы `/obj/item/storage/backpack/rig`, `/satchel/rig`, `/duffelbag/rig` со спрайтом `ds_civilian_rig_slim` из `rig_frames` / `rig_back` — они выдаются всем должностям по умолчанию вместо стандартного рюкзака.
  - Отдельная тема MODsuit `slim` помечена в коде `// needs work to remove the pieces` (заготовка под перенос бесскафандрового варианта).
- **Назначение спрайтов в `Rig_Frames.rsi` и `Clothing/Back/rig_back.rsi`:**
  - `ds_civilian_rig` — ранний/массивный нагрудно-спинной каркас гражданского RIG.
  - `ds_civilian_rig_slim` — тонкий позвоночник со светящимися делениями.
  - `inaprig` / `inapprig` — шуточный вариант гражданского RIG (в канон SS14 брать не нужно).
  - `ds_generic_rig` — **не игровой костюм** (в `.dm` не используется); в оригинале рядом лежит состояние `generic_rig_sprite_copy_and_rename`, это болванка-шаблон для художников.
  - Спрайт `ds_rigsuit` в униформе (`Clothing/Uniforms/`) — обычный подкостюмник, без логики оверлеев.

### 4. Установка, снятие и обслуживание модулей, батареек и баллонов

#### Вручную по спинному блоку `control`

Порядок инструментов в `Old`/`1.0` и `2.0` отличается (переставлены роли монтировки и отвёртки):

| Действие | `Dead-Space-13-Old` и `DS13-1.0` | `DS13-2.0` (MODsuit) |
| :--- | :--- | :--- |
| Предусловие | Разблокировать панель ID-картой; снять RIG со спины (если в `1.0` не установлен модуль `hotswap`) | Деактивировать (разгерметизировать) костюм |
| Открыть/закрыть крышку | Монтировка (`crowbar`) | Отвёртка (`screwdriver`) |
| Вставить модуль | Кликнуть модулем по открытому `control` (`do_after` 4 сек). Ограничения: дубликаты по `type`, `base_type`, `module_tags` (кроме `redundant`) и `require_suit` | Кликнуть `/obj/item/mod/module` по открытому `control`. Ограничения: бюджет `complexity <= complexity_max`, `incompatible_modules`, `module_blacklist`, `required_slots` |
| Вынуть модуль | Отвёртка (`screwdriver`), нельзя вынуть с `permanent = TRUE` | Монтировка (`crowbar`), требует ID-доступа, нельзя вынуть с `removable = FALSE` |
| Горячая замена на спине | В `1.0` — только с установленным модулем `/obj/item/rig_module/hotswap` (можно менять надетым и без открытия крышки) | Не поддерживается (нужно выключать костюм и открывать крышку) |
| Питание (батарейка / ядро) | Вставить `cell` в открытую панель; вынуть — отвёрткой (`screwdriver`) | Ядро `mod/core` вставляется в открытую панель, вынимается ключом (`wrench`, 3 сек). Батарейка `cell` вставляется в стандартное ядро, вынимается пустой рукой (1.5 сек) |
| Воздушный баллон | Вставить `tank` в открытую панель; вынуть — ключом (`wrench`) | Внутри `control` слота под баллон нет (баллон носится отдельно) |
| Провода и ремонт | Кусачки/мультитул — 5 проводов (доступ, ИИ, сбои, блок интерфейса, электрошок); нанопаста — ремонт EMP-сбоев; сварка/пласты — ремонт нагрудника | Использовать инструмент работы с проводами по открытой крышке; ID-карта по открытой крышке обновляет доступ |

#### Автоматически через Киоск / Магазин и крафт

- **Киоск магазина (`Store Kiosk`, `DS13-1.0`, [Environment/Machines/store.rsi](../Environment/Machines/store.rsi)):**
  - Игрок заходит в кабинку киоска, кладёт модули или новый RIG в приёмник (либо покупает новый RIG в магазине) и жмёт **Transfer** (`transfer_rig`).
  - Киоск сам сворачивает и снимает старый RIG, собирает модули из старого/нового RIG и приёмника, переносит лучшие версии (разрешая конфликты апгрейдов) в новый костюм, переносит баланс кредитного счёта и надевает/разворачивает готовый костюм на игрока.
- **Установщик модулей и хранилище (`MODsuit` / [suit_kiosk.rsi](../Environment/Machines/suit_kiosk.rsi), [suit_storage.rsi](../Environment/Machines/suit_storage.rsi)):**
  - Шкаф хранения костюмов (`suit_storage_unit`) очищает от радиации и подзаряжает батарейку внутри MODsuit.
  - `suit_kiosk.rsi` содержит анимацию автоматического установщика (`mod_installer*`) для бесконтактного обслуживания костюма.
- **Сборка с нуля (`DS13-2.0`, `mod_construction`):**
  - Заготовка `shell` -> `core` -> отвёртка -> `helmet` -> `chestplate` -> `gauntlets` -> `boots` -> ключ -> отвёртка -> внешняя обшивка `plating` (задаёт тему и характеристики костюма). Альтернативный вариант брони меняется через `skin_applier` (`legacy`, `anodized`, `burnished`, `forged`).

### 5. Типы модулей и основные механики для переноса

Все модули делятся на 4 режима работы:

1. **Passive** (пассивные, работают сами):
   - `healthbar` (`vitals monitor`) — отображает здоровье носителя на позвоночнике (`healthbar_100`..`healthbar_0`), даёт звук остановки сердца/смерти, управляет уровнем трекера (Выкл / Бинарный / Витальный / Витальный + Координаты, в том числе автоматически от уровня тревоги); версия `healthbar/advanced` при смерти транслирует сообщение и звук `flatline` в каналы Security/Medical/Command.
   - `storage` — внутренний инвентарь вместо рюкзака (`light` 16 л, `standard` 20 л, `heavy` 25 л); в `1.0` вещи закидываются `Alt+Click` или перетаскиванием.
   - `hotswap` — разрешает менять модули прямо на спине носителя.
   - `rad_protection`, `emp_shielding`, `armor_booster`, `cooling_unit`.
2. **Togglable** (переключаемые):
   - `maneuvering_jets` (джетпак в невесомости), `flashlight` (свет), `mounted/energy_blade`, визоры (`meson`, `thermal`, `nvg`, `medhud`, `sechud` — в `1.0` объединены в переключаемый мульти-визор).
3. **Usable** (разовое действие по кулдауну):
   - `chem_dispenser` / `injector` (впрыск реагентов носителю), `voice` (синтезатор речи), `datajack`, медицинские/служебные импульсы.
4. **Selectable / `MODULE_ACTIVE`** (выбираемый активный инструмент):
   - Выбирается активным (`selected_module`), после чего применяется **средней кнопкой мыши (Middle-Click)** по цели в мире (в `DS13-1.0` бинд настраивается через `client_preference/hardsuit_activation`, в `DS13-2.0` также может выдавать невыбрасываемый `device` в руку).
   - Главные модули: **`kinesis`** (захват и бросок объектов/некроморфов телекинетическим лучом), **`power_sink`** (откачка энергии из оборудования и щитков в батарею костюма), **`grenade_launcher`** (подствольный пускач световых/боевых гранат), **`drill` / `orescanner` / `rcd` / `healthscanner`**.
5. **Отдельные связанные механики:**
   - **`pathfinder`** (`DS13-2.0`) — привязывает костюм к импланту носителя и позволяет подозвать сложенный RIG по воздуху.
   - **`rig_remover`** (`DS13-1.0`, «RIG Retraction Device») — ручной прибор медиков/спасателей для принудительного безопасного сворачивания чужого тяжёлого RIG с пострадавшего/трупа.
   - **Встроенный кредитный счёт (`rig_account` в `DS13-1.0`)** — привязка кошелька прямо к контролу для оплаты покупок в киосках `Store`.

### 6. Сводка различий трёх репозиториев для выбора архитектуры в SS14

| Критерий | `Dead-Space-13-Old` | `DS13-1.0` | `DS13-2.0` (MODsuit) |
| :--- | :--- | :--- | :--- |
| Концепция | Базовый Baystation hardsuit | Зрелая уникальная система DS13 | Порт на модульную систему TG MODsuit |
| Хранение частей | 4 элемента внутри `rig` | 4 элемента (или `null` для гражданского) | 4 элемента + `CAN_OVERSLOT` + скин-варианты (`themes`) |
| Балансировка модулей | Без бюджета (только запрет дублей) | Запрет дублей по `base_type`/`module_tags` + авто-апгрейд при конфликте | Числовой бюджет `complexity <= complexity_max` + несъёмные `inbuilt_modules` |
| Питание и воздух | `cell` + `tank` внутри `control` | `cell` + `tank` внутри `control` | `mod/core` (`cell` или `infinite`) внутри `control`, баллон снаружи |
| Удобство интерфейса | Старый NanoUI + глаголы | TGUI + Middle-Click по цели + Alt-Click в `storage` + `Store` transfer | HUD-кнопки слева + радиальное меню частей + TGUI + Middle-Click |
| Что лучше взять в SS14 | Ничего (устаревшая база) | Гражданский бесскафандровый RIG, `healthbar`, `hotswap`, перенос в киоске (`transfer_rig`), `rig_remover`, авто-шины | Разделение логики на спинной контейнер + развёртываемые части (`Deploy` -> `Sealed`), бюджет сложности (`complexity`), `CAN_OVERSLOT`, сборка/скины |
