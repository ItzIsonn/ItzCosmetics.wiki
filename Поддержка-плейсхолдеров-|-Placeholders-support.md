# Русский

## PlaceholderAPI
В плагине предусмотрена поддержка PlaceholderAPI. Для того, чтобы её включить, достаточно поставить параметр `papi.enabled` в конфиге на `true`.  

- `%cosmetics_placeholder_<type>%` - выводит текущее значение используемой косметики типа `<type>`. Тип активатора у типа `<type>` должен быть `PLACEHOLDER` или `ANIMATED_PLACEHOLDER`
- `%cosmetics_bought%` - выводит количество купленной косметики
- `%cosmetics_bought_<type>%` - выводит количество купленной косметики типа `<type>`
- `%cosmetics_used_<type>%` - выводит имя используемой косметики типа `<type>`
- `%cosmetics_total%` - выводит общее количество косметики
- `%cosmetics_total_<type>%` - выводит общее количество косметики типа `<type>`

## Внутренние плейсхолдеры
Эти плейсхолдеры могут использоваться только внутри плагина. Доступны только в меню.

Информация о косметике:
- `%name%` - имя косметики
- `%name_raw%` - имя косметики без форматирования
- `%type%` - название типа косметики
- `%type_raw%` - название типа косметики без форматирования
- `%rarity%` - название редкости косметики
- `%rarity_raw%` - название редкости косметики без форматирования
- `%categories%` - список категорий косметики
- `%categories_raw%` - список категорий косметики без форматирования
- `%cost%` - цена косметики
- `%comment%` - комментарий к косметике
- `%comment_raw%` - комментарий к косметике без форматирования
- `%final_cost%` - финальная цена косметики
- `%sale_cost%` - цена косметики со скидкой (если существует скидка)
- `%sale_percent%` - процент скидки косметики (если существует скидка)
- `%expiry_time%` - оставшееся время скидки (если существует скидка)

Информация о меню:
- `%page_num%` - номер текущей страницы
- `%page_total%` - количество страниц
- `%page_name%` - имя страницы
- `%filter_showtype%` - значение фильтра по типу отображения
- `%filter_sorttype%` - значение фильтра по типу сортировки
- `%filter_type_<id>%` - значение фильтра по отображению типа с айди `<id>`
- `%filter_rarity_<id>%` - значение фильтра по отображению редкости с айди `<id>`
- `%filter_category_<id>%` - значение фильтра по отображению категории с айди `<id>` (также возможен `without`)



# English

## PlaceholderAPI
The plugin provides support for PlaceholderAPI. In order to enable it, it is enough to set the parameter `papi.enabled` in config to `true`.  

- `%cosmetics_placeholder_<type>%` - displays the current value of the used cosmetics of the type `<type>'. The activator type of the type `<type>` should be `PLACEHOLDER` or `ANIMATED_PLACEHOLDER`
- `%cosmetics_bought%` - displays the amount of cosmetics bought
- `%cosmetics_bought_<type>%` - displays the number of bought cosmetics of the type `<type>`
- `%cosmetics_used_<type>%` - displays the name of the cosmetics used of the type `<type>`
- `%cosmetics_total%` - displays the total amount of cosmetics
- `%cosmetics_total_<type>%` - displays the total number of cosmetics of the type `<type>`

## Internal placeholders
These placeholders can only be used inside the plugin. Available only in the menu.

Information about cosmetics:
- `%name%` - name of the cosmetics
- `%name_raw%` - name of cosmetics without formatting
- `%type%` - name of the cosmetics type
- `%type_raw%` - name of the cosmetics type without formatting
- `%rarity%` - name of the cosmetics rarity
- `%rarity_raw%` - name of the cosmetics rarity without formatting
- `%categories%` - list of cosmetics categories
- `%categories_raw%` - list of cosmetics categories without formatting
- `%cost%` - the cost of cosmetics
- `%comment%` - cosmetics comment
- `%comment_raw%` - cosmetics comment without formatting
- `%final_cost%` - final cost of cosmetics
- `%sale_cost%` - sale cost of cosmetics (if there is a sale)
- `%sale_percent%` - sale percentage of cosmetics (if there is a sale)
- `%expiry_time%` - remaining sale time (if there is a sale)

Menu Information:
- `%page_num%` - current page number
- `%page_total%` - amount of pages
- `%page_name%` - name of the page
- `%filter_showtype%` - filter value by show type
- `%filter_sorttype%` - filter value by sort type
- `%filter_type_<id>%` - the value of the filter for displaying the type with the id `<id>`
- `%filter_rarity_<id>%` - the value of the filter for displaying the rarity with the id `<id>`
- `%filter_category_<id>%` - the value of the filter for displaying the category with the ID `<id>` (`without` is also possible)