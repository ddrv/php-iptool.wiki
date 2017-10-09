# [Documentation](Navigation.EN) / Install

language: **EN** [RU](Install.RU)

## Requiriments
* PHP 5.3 or later
* PHP Extention PDO
* PHP Extention PDO SQLite

## Install with composer
1. Add package to requires:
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
2. Run in console
    ```text
    php composer.phar install
    ```
3. Include autoload file
    ```php
    include('vendor/autoload.php');
    ```
## Install without composer
1. Download [Archive](https://github.com/ddrv/iptool/archive/master.zip)
2. Unzip archive to /path/to/libraries/
3. Include files
    ```php
    /* If need converter */
    require_once('/path/to/libraries/iptool/src/Converter.php');
    /* If need finder */
    require_once('/path/to/libraries/iptool/src/Iptool.php');
    ```
