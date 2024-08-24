# Русский

Меню фильтров даёт возможность игроку видеть только ту косметику, которая ему нужна. Всю недостающую информацию вы найдете на страницах [Меню косметики](https://github.com/ItzIsonn/ItzCosmetics/wiki/Меню-косметики-%7C-Cosmetics-menu) и [Поддержка PlaceholderAPI](https://github.com/ItzIsonn/ItzCosmetics/wiki/Поддержка-PlaceholderAPI-%7C-PlaceholderAPI-support)

Рассмотрим классическую конфигурацию:
```
filterMenu:
  title: " » Фильтры - %page_name%"
  size: 27
  items:
    controlPages:
      material: COMPASS
      functions:
        next_page: LEFT
        prev_page: RIGHT
      slots: 18
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Страницы</gradient>  "
        - ""
        - "  Страница: <#7371ec>%page_num%<white>/<#7371ec>%page_total%  "
        - ""
    exit:
      material: SPRUCE_DOOR
      functions:
        menu:cosmetics: ALL
      slots: 26
      name: ""
      lore:
        - "  » <gradient:#EF473A:#CB2D3E>Назад</gradient>  "
        - ""
    dec:
      material: BLACK_STAINED_GLASS_PANE
      slots:
        - 0
        - 8
        - 9
        - 17
  pages:
    types:
      name: "Типы"
      items:
        typeWalkEffects:
          material: LEATHER_BOOTS
          functions:
            filter:type:walk_effect:toggle: ALL
          slots: 11
          name: ""
          lore:
            - "  » <gradient:#71bfec:#6b5db3>Эффекты от ходьбы</gradient>  "
            - ""
            - "  Показывать: %filter_type_walk_effect%  "
            - ""
```

## pages
Уникальность этого меню. Вы можете создавать сколько угодно страниц

## types
Айди страницы

## name
Имя страницы

## items
Предметы, отображаемые только на этой странице



# English

The filter menu allows the player to see only the cosmetics that he needs. All the missing information can be found on the [Cosmetics Menu](https://github.com/ItzIsonn/ItzCosmetics/wiki/Меню-косметики-%7C-Cosmetics-menu) and [PlaceholderAPI support](https://github.com/ItzIsonn/ItzCosmetics/wiki/Поддержка-PlaceholderAPI-%7C-PlaceholderAPI-support) pages 

Let's look at the classic configuration:
```
filterMenu:
  title: " » Filters - %page_name%"
  size: 27
  items:
    controlPages:
      material: COMPASS
      functions:
        next_page: LEFT
        prev_page: RIGHT
      slots: 18
      name: ""
      lore:
        - "  » <gradient:#71bfec:#6b5db3>Pages</gradient>  "
        - ""
        - "  Page: <#7371ec>%page_num%<white>/<#7371ec>%page_total%  "
        - ""
    exit:
      material: SPRUCE_DOOR
      functions:
        menu:cosmetics: ALL
      slots: 26
      name: ""
      lore:
        - "  » <gradient:#EF473A:#CB2D3E>Back</gradient>  "
        - ""
    dec:
      material: BLACK_STAINED_GLASS_PANE
      slots:
        - 0
        - 8
        - 9
        - 17
  pages:
    types:
      name: "Types"
      items:
        typeWalkEffects:
          material: LEATHER_BOOTS
          functions:
            filter:type:walk_effect:toggle: ALL
          slots: 11
          name: ""
          lore:
            - "  » <gradient:#71bfec:#6b5db3>Walk effects</gradient>  "
            - ""
            - "  Status: %filter_type_walk_effect%  "
            - ""
```

## pages
The uniqueness of this menu. You can create as many pages as you want

## types
Id of the page

## name
Page's name

## items
Items displayed only on this page