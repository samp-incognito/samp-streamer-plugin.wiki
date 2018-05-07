> Language: [English](Home), **Russian**

## Содержание
* [Функции](Natives-RU)
* [Авто вызываемые функции](Callbacks-RU)
* [Определения](Definitions-RU)
* [Enum](Enum-RU)
* [Теги](Tags-RU)

Больше информации можно найти в [теме на форуме SA-MP](http://forum.sa-mp.com/showthread.php?t=102865).

## Установка
* Создайте папку с названием `plugins` в папке с сервером, если она не существует.
* Скопируйте файл плагина (`streamer.dll` или `streamer.so`) в только что созданную папку.
* Добавьте следующую строку в файл `server.cfg`:
  * `plugins streamer.dll` (для Windows)
  * `plugins streamer.so` (для Linux)
* Если у вас Windows, то также скопируйте файл `streamer.inc` в папку `pawno\include`.
* Добавьте следующую строку во все скрипты, которые работают на сервере:
  * `#include <streamer>`

> Примечание! Версия для Windows требует наличия [Microsoft Visual C++ 2015 Redistributable Package (x86)](https://www.microsoft.com/ru-RU/download/details.aspx?id=48145).

## Компиляция
### Первоначальная настройка
* Скачайте и установите следующее:
  * [CMake](https://cmake.org/) (3.0+)
  * Компилятор C++
* Optionally, download and install the following (or, as explained below, download the latest versions automatically from GitHub):
* По желанию, скачайте и установите следующее (или, как описано ниже, скачайте последние версии автоматически через GitHub):
  * [Boost](https://boost.org/) (1.65.1+)
  * [Eigen](https://eigen.tuxfamily.org/) (3.3.4+)
* Клонируйте репозиторий:
  ```
  git clone https://github.com/samp-incognito/samp-streamer-plugin.git
  ```
* Перейдите в папку с клонированным репозиторием (`cd samp-streamer-plugin`).
* Обновите подмодули:
  ```
  git submodule update --init --recursive
  ```
  * Заметьте, что библиотеке Boost потребуется некоторое время для начальной загрузки. Если Boost уже установлен, то этот процесс можно пропустить, используя следующую команду:
    ```
    git submodule update --init --recursive . ":(exclude)lib/boost"
    ```
* Если у вас уже установлена библиотека Boost, то пропустите следующую секцию.

### Установка Boost

* Перейдите в папку с Boost (`cd lib/boost`).
* Введите `./bootstrap.sh` на Linux или `bootstrap` на Windows для подготовки системы Boost.Build.
* Введите `./b2 --with-system` на Linux или `b2 --with-system` на Windows для сборки библиотеки Boost.System.
* Вернитесь в папку с репозиторием (`cd ../..`), когда всё будет готово.

Для дополнительной информации, читайте руководство "[Getting Started](https://www.boost.org/doc/libs/release/more/getting_started/index.html)" на веб-сайте библиотеки Boost.

### Компиляция плагина
* Введите следующие команды:
  ```
  mkdir build && cd build
  cmake ..
  cmake --build . --config Release --target streamer_unity
  ```
  * Обратите внимание на то что CMake попытается найти Boost и Eigen автоматически. Если обе или одна из этих библиотек не будут найдены, то нужно будет указать путь к ним вручную через опции `BOOST_ROOT` и\или `EIGEN3_INCLUDE_DIRS` до начала сборки. Например, ввод следующей команды (вместо `cmake ..`) передаст CMake пути к обеим библиотекам:
    ```
    cmake .. -DBOOST_ROOT=/путь/к/boost -DEIGEN3_INCLUDE_DIRS=/путь/к/eigen
    ```
* Перейдите в папку `bin` (`cd bin`). После завершения компиляции файл `streamer.dll` или `streamer.so` должен появится в этой папке.

## Сборки для разработчиков

Последние версии сборок для разработчиков загружаются на [Bintray](https://dl.bintray.com/incognito/streamer-plugin/).

## Поддержка [sampgdk](https://github.com/Zeex/sampgdk)

Можно использовать [samp-streamer-plugin-sampgdk-invoke](https://github.com/IstuntmanI/samp-streamer-plugin-sampgdk-invoke) для вызова функций плагина, а также перехватывать вызовы из других плагинов, использующих sampgdk.