# [Документация](Navigation.RU) / Установка

Язык: [EN](Install.EN) **RU**

## Системные требования
* PHP 5.3 или выше
* PHP Расширение PDO
* PHP Расширение PDO SQLite

## Установка с помощью composer
1. Добавьте пакет в зависимости:
    ```text
    php composer.phar require ddrv/iptool
    ```
    ```json
    {
        "require": {
            "ddrv/iptool":"*"
        }
    }
    ```
2. Установите пакет
    ```text
    php composer.phar install
    ```
3. Подключите автозагрузку классов
    ```php
    include('vendor/autoload.php');
    ```
## Ручная установка
1. Скачайте [архив](https://github.com/ddrv/iptool/archive/master.zip)
2. Распакуйте в директорию с библиотеками проекта /path/to/libraries/
3. Подключите файлы
    ```php
    /* Если вам нужно создать БД */
    require_once('/path/to/libraries/iptool/src/Converter.php');
    /* Если нужно искать IP адреса */
    require_once('/path/to/libraries/iptool/src/Iptool.php');
    ```