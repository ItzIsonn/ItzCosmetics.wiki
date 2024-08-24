# Русский

Эта секция конфига позволит настроить вам меню магазина.

Рассмотрим классическую конфигурацию:
```
cosmeticsMenu:
  title: " » Косметика"
  size: 54
  cosmeticsSlots:
    - 11-15
    - 20-24
    - 29-33
    - 38-42
  items:
    balance:
      material: SUNFLOWER
      slots: 0
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Баланс</gradient>  "
        - ""
        - "  Текущий баланс: <#7371ec>%playerpoints_points%  "
        - ""
    controlPages:
      material: COMPASS
      functions:
        next_page: LEFT
        prev_page: RIGHT
      slots: 45
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Страницы</gradient>  "
        - ""
        - "  Страница: <#7371ec>%page_num%<white>/<#7371ec>%page_total%  "
        - ""
    filter:
      material: MAP
      functions:
        menu:filter: ALL
      slots: 53
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Фильтры</gradient>  "
        - ""
    dec:
      material: BLACK_STAINED_GLASS_PANE
      slots:
        - 8
        - 9
        - 17
        - 18
        - 26
        - 27
        - 35
        - 36
        - 44
```

## cosmeticsSlots
Слоты, в которых будет размещаться косметика. Доступно одиночное упоминание (пример: 25) и список подряд идущих (пример: 10-15). Если для размещения косметики не будет хватать места, будет создана новая страница.

## items
Предметы, которые всегда будут отображаться в этом меню.
- `material` - тип предмета
- `slots` - слоты. Доступно 3 варианта: одиночный, список одиночных и список подряд идущих
- `name` - имя
- `lore` - описание, опционально
- `functions` - список функций формата айди:типКлика

## Доступные функции
- `NEXT_PAGE` - следующая страница меню
- `PREV_PAGE` - предыдущая страница меню
- `NEXT_SHOWTYPE` - следующий тип отображения
- `PREV_SHOWTYPE` - предыдущий тип отображения
- `NEXT_SORTTYPE` - следующий тип сортировки
- `PREV_SORTTYPE` - предыдущий тип сортировки
- `CONFIRM` - подтвердить покупку, только если включено [Меню подтверждения](https://github.com/ItzIsonn/ItzCosmetics/wiki/Меню-подтверждения-%7C-Confirmation-menu)
- `CLOSE` - закрыть меню
- `MENU:<type>` - открывает меню типа `<type>`, доступно 3 варианта: `COSMETICS`, `CONFIRM`, `FILTER`
- `TYPE:<id>:<action>` - изменяет статус отображения косметики по типу, где `id` - айди типа, а `action` - `on` (включено), `off` (выключено) или `toggle` (переключить) (ниже правила такие же)
- `RARITY:<id>:<action>` - изменяет статус отображения косметики по редкости
- `CATEGORY:<id>:<action>` - изменяет статус отображения косметики по категории, дополнительный вариант `id` - `WITHOUT` - показывать ли косметику без категорий
- `MESSAGE:<text>` - отправляет сообщение `<text>` игроку
- `PLAYER:<command>` - исполняет команду `<command>` от имени игрока (слеш не нужен)
- `CONSOLE:<command>` - исполняет команду `<command>` от имени консоли (слеш не нужен)

## Доступные типы клика
- `ALL` - любой
- `LEFT` - левая кнопка мыши
- `RIGHT` - правая кнопка мыши



# English

This section of the config will allow you to customize the shop menu.

Let's look at the classic configuration:
```
cosmeticsMenu:
  title: " » Cosmetics"
  size: 54
  cosmeticsSlots:
    - 11-15
    - 20-24
    - 29-33
    - 38-42
  items:
    balance:
      material: SUNFLOWER
      slots: 0
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Balance</gradient>  "
        - ""
        - "  Current balance: <#7371ec>%playerpoints_points%  "
        - ""
    controlPages:
      material: COMPASS
      functions:
        next_page: LEFT
        prev_page: RIGHT
      slots: 45
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Pages</gradient>  "
        - ""
        - "  Page: <#7371ec>%page_num%<white>/<#7371ec>%page_total%  "
        - ""
    filter:
      material: MAP
      functions:
        menu:filter: ALL
      slots: 53
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Filters</gradient>  "
        - ""
    dec:
      material: BLACK_STAINED_GLASS_PANE
      slots:
        - 8
        - 9
        - 17
        - 18
        - 26
        - 27
        - 35
        - 36
        - 44
```

## cosmeticsSlots
Slots where cosmetics will be placed. A single mention is available (example: 25) and a list of consecutive ones (example: 10-15). If there is not enough space to place cosmetics, a new page will be created.

## items
Items that will always be displayed in this menu.
- `material` - item material
- `slots' - slots. There are 3 options available: single, single list and consecutive list
- `name' - item name
- `lore` - description, optional
- `functions` - list of functions in the format id:clickType

## Available functions
- `NEXT_PAGE` - next menu page
- `PREV_PAGE` - previous menu page
- `NEXT_SHOWTYPE' - next show type
- `PREV_SHOWTYPE` - previous show type
- `NEXT_SORTTYPE' - next sort type
- `PREV_SORTTYPE' - previous sort type
- `CONFIRM` - confirm the purchase only if the [Confirmation menu](https://github.com/ItzIsonn/ItzCosmetics/wiki/Меню-подтверждения-%7C-Confirmation-menu) is enabled
- `CLOSE` - close the menu
- `MENU:<type>` - opens the menu type `<type>`, 3 options are available: `COSMETICS`, `CONFIRM`, `FILTER`
- `TYPE:<id>:<action>` - changes the display status of cosmetics by type, where `id` is the id of the type, and `action` is `on`, `off` or `toggle` (the rules below are the same)
- `RARITY:<id>:<action>` - changes the display status of cosmetics by rarity
- `CATEGORY:<id>:<action>` - changes the display status of cosmetics by category, additional option `id` - `WITHOUT` - whether to show cosmetics without categories
- `MESSAGE:<text>` - sends a message '<text>` to the player
- `PLAYER:<command>` - executes the command `<command>` from the player (slash is not needed)
- `CONSOLE:<command>` - executes the command `<command>` from the console (slash is not needed)

## Available click types
- `ALL` - any
- `LEFT` - left click
- `RIGHT` - right click