# Русский

Косметика - то, ради чего был создан плагин. Можно создать сколько угодно косметики абсолютно разной конфигурации.

Рассмотрим классическую конфигурацию:
```
cosmetics:
  kill_effect:
    none:
      name: "<gradient:#37FBCC:#3283FD>Отсутствует</gradient>"
      material: STRUCTURE_VOID
      rarity: DEFAULT
    flame:
      name: "<gradient:#37FBCC:#3283FD>Пламя</gradient>"
      material: BLAZE_ROD
      rarity: LEGENDARY
      categories:
        - MYSTICAL
      description:
        - ""
        - "Смерть противника озарится"
        - "разрастающимся пламенем"
        - ""
      data:
        particle: FLAME
        amount: 2
        offsetX: 0.1
        offsetY: 0.1
        offsetZ: 0.1
        speed: 0.01
```

## kill_effect
Тип всей косметики, указанной в этой секции

## name
Имя косметики

## material
Предмет, отображаемый в меню магазина

## rarity
Айди редкости, к которой принадлежит косметика

## categories
Список категорий, к которым принадлежит косметика (опционально)

## description
Описание косметики, может состоять из нескольких строчек (опционально)

## data
Данные косметики. Значение каждого пункта будет подставляться в действия типа вместо соответствующего ему ключа. В данном случае линия одного из действий этого типа `ALL*PARTICLE:[opponent_world];[opponent_x];[opponent_y];[opponent_z];{particle};{amount};{offsetX};{offsetY};{offsetZ};{speed}` станет `ALL*PARTICLE:[opponent_world];[opponent_x];[opponent_y];[opponent_z];FLAME;2;0.1;0.1;0.1;0.01`



# English

Cosmetics is what the plugin was created for. You can create as many cosmetics as you want in completely different configurations.

Let's look at the classic configuration:
```
cosmetics:
  kill_effect:
    none:
      name: "<gradient:#37FBCC:#3283FD>None</gradient>"
      material: STRUCTURE_VOID
      rarity: DEFAULT
    flame:
      name: "<gradient:#37FBCC:#3283FD>Flame</gradient>"
      material: BLAZE_ROD
      rarity: LEGENDARY
      categories:
        - MYSTICAL
      description:
        - ""
        - "The enemy's death will be"
        - "illuminated by a spreading flame"
        - ""
      data:
        particle: FLAME
        amount: 2
        offsetX: 0.1
        offsetY: 0.1
        offsetZ: 0.1
        speed: 0.01
        offsetX: 0.1
        offsetY: 0.1
        offsetZ: 0.1
        speed: 0.01
```

## kill_effect
The type of all cosmetics listed in this section

## name
Name of cosmetics

## material
The item displayed in the shop menu

## rarity
Idi of the rarity to which cosmetics belong

## categories
List of categories to which cosmetics belong (optional)

## description
Description of cosmetics, may consist of several lines (optional)

## data
Cosmetics data. The value of each item will be substituted into the type actions instead of the corresponding key. In this case, the line of one of the actions of this type is `ALL*PARTICLE:[opponent_world];[opponent_x];[opponent_y];[opponent_z];{particle};{amount};{offsetX};{offsetY};{offsetZ};{speed} `will become `ALL*PARTICLE:[opponent_world];[opponent_x];[opponent_y];[opponent_z];FLAME;2;0.1;0.1;0.1;0.01`