# Русский

Типы - главная фишка плагина. Вы можете создавать сколько угодно типов косметики, что даёт безграничные возможности.

Рассмотрим классическую конфигурацию:
```
types:
  walk_effect:
    name: "<#7371ec>Эффект от ходьбы"
    default: none
    activator: MOVE:PLAYER
    actions:
      default:
        - "RANDOM:first%50;second%50"
      first:
        - "ALL*PARTICLE:[world];[x];[y];[z];{particle1};{amount};{offsetX};{offsetY};{offsetZ};{speed}"
      second:
        - "ALL*PARTICLE:[world];[x];[y];[z];{particle2};{amount};{offsetX};{offsetY};{offsetZ};{speed}"
```

## default
Айди косметики по умолчанию. Будет выдана и экипирована, если у игрока нет такой косметики этого типа. Должна быть обязательно указана

## activator
Отвечает за то, когда будут исполняться действия (`actions`). Всего возможно 10 типов активаторов:
- `JOIN` - активируется при заходе, без аргументов
- `QUIT` - активируется при выходе, без аргументов
- `KILL` - активируется при убийстве, 1 аргумент - тип сущности (ALL - любой, PLAYER - игрок, ENTITY - любая сущность кроме игрока)
- `DEATH` - активируется при смерти, без аргументов
- `RESPAWN` - активируется при возрождении, без аргументов
- `MOVE` - активируется при движении, 1 аргумент - тип сущности (PLAYER - игрок, PROJECTILE - снаряд, принадлежащий игроку)
- `REPEAT` - активируется с определенной задержкой, 1 аргумент - задержка в тиках (целое число)
- `PLACEHOLDER` - возвращает текст, [написанный в data.text](https://github.com/ItzIsonn/ItzCosmetics/wiki/Косметика-%7C-Cosmetics), без аргументов
- `ANIMATED_PLACEHOLEDR` - возвращает текст, обновляющийся с интервалом (в тиках), строчки, [указанные в data.lines](https://github.com/ItzIsonn/ItzCosmetics/wiki/Косметика-%7C-Cosmetics), 1 аргумент - частота обновления (рекомендуемая от 10)
- `ON_USE` - активируется при применении косметики, без аргументов

## actions
Действия, выполняемые при триггере активатора косметики.  
Разделены на группы, группа `default` - обязательна. Остальные могут использоваться с любым айди, созданы для реализации рандома.

Каждое действие состоит из двух частей: цели (игроки) и само действие, разделенных *

Возможные цели:
- `ALL` - все игроки, находящиеся на сервере
- `R:<r>` - все игроки, находящиеся в радиусе `<r>`
- `<name>` - игрок с `<name>` ником

Возможные действия:
- `PARTICLE:<world>;<x>;<y>;<z>;<type>;<amount>;<offsetX>;<offsetY>;<offsetZ>;<speed>` - создает частицу в мире `<world>`, на координатах `<x>`, `<y>`, `<z>`, типа `<type>`, количества `<amount>`, с возможным смещением `<offsetX>`, `<offsetY>`, `<offsetZ>` и скоростью `<speed>`
- `SOUND:<world>;<x>;<y>;<z>;<type>;<volume>;<pitch>` - проигрывает звук в мире `<world>`, на координатах `<x>`, `<y>`, `<z>`, типа `<type>`, громкости `<volume>` и частотой `<pitch>`
- `MESSAGE:<text>` - отправляет сообщение `<text>` игроку
- `PLAYER:<command>` - исполняет команду `<command>` от имени игрока (слеш не нужен)
- `CONSOLE:<command>` - исполняет команду `<command>` от имени консоли (слеш не нужен)
- `WAIT:<ticks>` - ждет указанное время `<ticks>` в тиках
- `RANDOM:<group1>%<percent1>;<group2>%<percent2>;...` - случайно исполняет одну из указанных групп `<group>` с процентом `<percent>`. Сумма всех процентов не должна превышать 100

В действиях доступны плейсхолдеры от активатора (в квадратных скобках) и от [самой косметики](https://github.com/ItzIsonn/ItzCosmetics/wiki/Косметика-%7C-Cosmetics) (в фигурных скобках).  
Плейсхолдеры от активатора это всегда `[name]`, `[world]`, `[x]`, `[y]`, `[z]`. У них есть префикс, к примеру `[<id>_world]`. Если доступная сущность одна, то можно его опустить, иначе надо использовать префикс (возможные указаны ниже)

Плейсхолдеры активатора:
- `JOIN` - player (игрок)
- `QUIT` - player (игрок)
- `KILL` - opponent (оппонент), player (игрок)
- `DEATH` - player (игрок)
- `RESPAWN` - player (игрок)
- `MOVE` - player (игрок) и projectile (снаряд), если в аргументах указан `PROJECTILE`
- `REPEAT` - player (игрок)
- `PLACEHOLDER` - действия недоступны
- `ANIMATED_PLACEHOLEDR` - действия недоступны
- `ON_USE` - player (игрок)



# English

Types are the main feature of the plugin. You can create as many types of cosmetics as you want, which gives unlimited possibilities.

Let's look at the classic configuration:
```
types:
  walk_effect:
    name: "<#7371ec>Walk effect"
    default: none
    activator: MOVE:PLAYER
    actions:
      default:
        - "RANDOM:first%50;second%50"
      first:
        - "ALL*PARTICLE:[world];[x];[y];[z];{particle1};{amount};{offsetX};{offsetY};{offsetZ};{speed}"
      second:
        - "ALL*PARTICLE:[world];[x];[y];[z];{particle2};{amount};{offsetX};{offsetY};{offsetZ};{speed}"
```

## default
Cosmetics' id by default. It will be given and equipped if the player does not have such cosmetics of this type. It must be specified

## activator
Responsible for when the actions (`actions') will be executed. There are 10 possible types of activators:
- `JOIN` - activated on join, without arguments
- `QUIT` - activated on quit, without arguments
- `KILL` - activated on kill, 1 argument - type of entity (ALL - any, PLAYER - player, ENTITY - any entity except the player)
- `DEATH` - activated on death, without arguments
- `RESPAWN` - activated on respawn, without arguments
- `MOVE` - activated on move, 1 argument - type of entity (PLAYER - player, PROJECTILE - projectile belonging to the player)
- `REPEAT` - activated with a certain delay, 1 argument - delay in ticks (integer)
- `PLACEHOLDER' - returns the text [written in data.text](https://github.com/ItzIsonn/ItzCosmetics/wiki/Косметика-%7C-Cosmetics), without arguments
- `ANIMATED_PLACEHOLEDR` - returns text updated at intervals (in ticks), lines [specified in data.lines](https://github.com/ItzIsonn/ItzCosmetics/wiki/Косметика-%7C-Cosmetics), 1 argument - update rate (recommended from 10)
- `ON_USE` - activated on applying cosmetics, without arguments

## actions
Actions performed when a cosmetics activator is triggered.  
They are divided into groups, the `default` group is required. The rest can be used with any id, created to implement random.

Each action consists of two parts: target (players) and the action itself, separated with *

Possible goals:
- `ALL` - all players on the server
- `R:<r>` - all players within the radius of `<r>`
- `<name>` - the player with the `<name>` nickname

Possible actions:
- `PARTICLE:<world>;<x>;<y>;<z>;<type>;<amount>;<offsetX>;<offsetY>;<offsetZ>;<speed>` - creates a particle in the world `<world>`, at coordinates `<x>`, `<y>`, `<z>`, type `<type>`, amount of `<amount>`, with possible offset `<offsetX>`, `<offsetY>`, `<offsetZ>` and speed `<speed>`
- `SOUND:<world>;<x>;<y>;<z>;<type>;<volume>;<pitch>` - plays sound in the world `<world>`, at coordinates `<x>`, `<y>`, `<z>`, type `<type>`, volume `<volume>` and pitch `<pitch>`
- `MESSAGE:<text>` - sends a message '<text>` to the player
- `PLAYER:<command>` - executes the command `<command>` from the player (slash is not needed)
- `CONSOLE:<command>` - executes the command `<command>` on from the console (slash is not needed)
- `WAIT:<ticks>` - waits for the specified time `<ticks>` in ticks
- `RANDOM:<group1>%<percent1>;<group2>%<percent2>;...` - randomly executes one of the groups `<group>` with a percentage of '<percent>'. The sum of all percentages should not exceed 100

Placeholders from the activator (in square brackets) and from [cosmetics itself](https://github.com/ItzIsonn/ItzCosmetics/wiki/Косметика-%7C-Cosmetics) (in curly brackets) are available in the actions.  
Placeholders from the activator are always `[name]`, `[world]`, `[x]`, `[y]`, `[z]'. They have a prefix, for example `[<id>_world]'. If there is only one available entity, then you can omit it, otherwise you need to use the prefix (possible ones are listed below)

Activator placeholders:
- `JOIN` - player
- `QUIT` - player
- `KILL` - opponent, player
- `DEATH` - player
- `RESPAWN` - player
- `MOVE` - player and projectile, if the arguments specify `PROJECTILE`
- `REPEAT` - player
- `PLACEHOLDER` - actions are not available
- `ANIMATED_PLACEHOLEDR` - actions are not available
- `ON_USE` - player