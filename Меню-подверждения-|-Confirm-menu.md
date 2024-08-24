# Русский

Меню подтверждения - способ избежать случайных покупок. Всю недостающую информацию вы найдете на странице [Меню косметики](https://github.com/ItzIsonn/ItzCosmetics/wiki/Меню-косметики-%7C-Cosmetics-menu)

Рассмотрим классическую конфигурацию:
```
confirmMenu:
  enabled: true

  title: " » Подтверждение покупки"
  size: 27
  items:
    confirm:
      material: LIME_DYE
      slots: 12
      functions:
        confirm: ALL
        menu:cosmetics: ALL
      name: ""
      lore:
        - "  » <gradient:#62FF80:#00FF3B>Подтвердить</gradient>  "
        - ""
        - "  Тип: %type%  "
        - "  Название: %name%  "
        - "  Стоимость: <gold>%final_cost% монет  "
        - ""
    cancel:
      material: RED_DYE
      functions:
        menu:cosmetics: ALL
      slots: 14
      name: ""
      lore:
        - "  » <gradient:#EF473A:#CB2D3E>Отменить</gradient>  "
        - ""
    dec:
      material: BLACK_STAINED_GLASS_PANE
      slots:
        - 0
        - 8
        - 9
        - 17
        - 18
        - 26
```

## enabled
Включено ли меню подтверждения покупки. Если же меню все-таки выключено, покупка будет произведена сразу



# English

The confirmation menu is a way to avoid accidental purchases. All the missing information can be found on the [Cosmetics menu page](https://github.com/ItzIsonn/ItzCosmetics/wiki/Меню-косметики-%7C-Cosmetics-menu)

Let's look at the classic configuration:
```
confirmMenu:
  enabled: true

  title: " » Purchase confirmation"
  size: 27
  items:
    confirm:
      material: LIME_DYE
      slots: 12
      functions:
        confirm: ALL
        menu:cosmetics: ALL
      name: ""
      lore:
        - "  » <gradient:#62FF80:#00FF3B>Confirm</gradient>  "
        - ""
        - "  Type: %type%  "
        - "  Name: %name%  "
        - "  Cost: <gold>%final_cost% coins  "
        - ""
    cancel:
      material: RED_DYE
      functions:
        menu:cosmetics: ALL
      slots: 14
      name: ""
      lore:
        - "  » <gradient:#EF473A:#CB2D3E>Cancel</gradient>  "
        - ""
    dec:
      material: BLACK_STAINED_GLASS_PANE
      slots:
        - 0
        - 8
        - 9
        - 17
        - 18
        - 26
```

## enabled
Whether the purchase confirmation menu is enabled. If after all this menu is turned off, the purchase will be made immediately