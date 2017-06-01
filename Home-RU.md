> Language: [English](Home), **Russian**.

## Содержание
* [Функции](Definitions-RU)
* [Авто вызываемые функции](Callbacks-RU)
* [Определения](Definitions-RU)
* [Enumerator](Enumerator-RU)
* [Теги](Tags-RU)

Больше информации можно найти в [теме на форуме SA-MP](http://forum.sa-mp.com/showthread.php?t=102865).

## Установка плагина
* Создайте папку с названием `plugins` в папке с сервером, если она не существует.
* Скопируйте файл плагина (`streamer.dll` или `streamer.so`) в только что созданную папку.
* Добавьте следующую строку в файл `server.cfg`:
  * `plugins streamer.dll` (для Windows)
  * `plugins streamer.so` (для Linux)
* Если у вас Windows, то также скопируйте файл `streamer.inc` в папку `pawno\include`.
* Добавьте следующую строку во все скрипты, которые работают на сервере:
  * `#include <streamer>`

> Примечание! Версия для Windows требует наличия [Microsoft Visual C++ 2015 Redistributable Package (x86)](https://www.microsoft.com/ru-RU/download/details.aspx?id=48145).

## Компиляция из исходного кода
#### Windows
Откройте файл проекта (`streamer.sln`) в Microsoft Visual Studio 2015 (или выше) и затем соберите проект.

Для создания файлов проекта для разных версий Visual Studio, скачайте Premake 5.x (или выше), и введите `premake5 vs20xx` (где `xx` две последние цифры вашей версии, например `vs2015`), находясь в корневой директории проекта.

#### Linux
Установите GNU Compiler Collection и GNU Make. Введите `make`, находясь в корневой директории, чтобы скомпилировать исходный код.

Для повторного создания мейк-файлов (GNU makefiles), скачайте Premake 5.x (или выше) и введите `premake5 gmake`, находясь в корневой директории проекта.