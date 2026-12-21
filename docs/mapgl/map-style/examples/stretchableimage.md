# Тянущаяся подложка подписи

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/examples/stretchableimage

Вы можете использовать растягивающееся изображение в качестве фона подписи на карте. Это позволяет создать выразительную подложку для подписей произвольной длины или многострочных подписей.

![Пример подписей с фоновым изображением](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/landing.png)

Чтобы изображение растягивалось качественно, необходимо явно обозначить монотонные участки изображения, искажение которых не будет заметно глазу. Эти участки будут автоматически растягиваться так, чтобы размер изображения соответствовал размеру подписи. На рисунке ниже синими участками обозначены зоны горизонтальной растяжки, а розовыми — вертикальной:

![Схема растяжения изображения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/tooltip-big-plot.svg)

Фон подписи создается с помощью SVG-изображения. Вы можете добавить собственное изображение или использовать существующую иконку из стиля.

> [!NOTE]
>
> **Настройки для растяжения текстур**
>
> Чтобы растянуть текстуру по ширине и высоте независимо, некоторым браузерам (например, Firefox) требуется наличие атрибута `preserveAspectRatio` со значением `none` у SVG-изображения.

## Добавление фонового изображения

1.  Откройте [Редактор стилей](https://styles.2gis.com/).
    
2.  Откройте меню **Иконки** и выберите **Загрузить иконки** -> **Выбрать файлы**:
    
    ![Загрузить иконки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/load_icons_ru.png) ![Выбрать файлы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/choose_files_ru.png)
3.  Дождитесь загрузки файла и нажмите **ОК**.
    
4.  Снова откройте меню **Иконки**, найдите загруженное изображение (воспользуйтесь поиском по имени файла) и выберите **Редактировать иконку**.
    
    ![Редактировать иконку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/select_tooltip_ru.png)
5.  В окне редактирования внизу укажите области растяжения по ширине (W) и по высоте (H):
    
    ![Области растяжения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/stretch_image_ru.png)
6.  Нажмите **Сохранить**.
    

## Настройка стилевого слоя

1.  Откройте или создайте точечный стилевой слой.
    
2.  В настройках слоя выберите загруженное фоновое изображение в качестве иконки.
    
    ![Фоновое изображение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/icon_layer_ru.png)
3.  Настройте атрибуты текста иконки.
    
    ![Настройки текста](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/label_layer_ru.png)
4.  Настройте отступы текста на иконке.
    
    ![Отступы текста](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/offset_layer_ru.png)

Результат:

![Result](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/stretchableimage/result_ru.png)
