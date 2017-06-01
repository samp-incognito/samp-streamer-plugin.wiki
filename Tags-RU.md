[Главная](Home-RU) ▸ **Теги**

* Если `STREAMER_ENABLE_TAGS` был объявлен перед файлом `streamer.inc`, то все элементы будут иметь следующие теги:
 * `DynamicObject`
 * `DynamicPickup`
 * `DynamicCP`
 * `DynamicRaceCP`
 * `DynamicMapIcon`
 * `DynamicText3D`
 * `DynamicArea`
* По умолчанию, если `STREAMER_ENABLE_TAGS` **не был** объявлен, текстовые 3D лейблы будут иметь тег `Text3D`.
 * Если перед файлом `streamer.inc` был объявлен `STREAMER_REMOVE_TEXT3D_TAG`, тег `Text3D` будет удалён.
 * Также, если `STREAMER_USE_DYNAMIC_TEXT3D_TAG` был объявлен перед `streamer.inc`, текстовые 3D лейблы будут иметь тег `DynamicText3D`.