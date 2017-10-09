# [Документация](Navigation.RU) / Использование

Язык: [EN](Using.EN) **RU**

## Инициализация IP Tool
```php
$iptool = new \Ddrv\Iptool\Iptool('/path/to/iptool.database');
```

## Получение информации о базе данных
```php
print_r($iptool->about());
```
```text
Array
(
    [created] => 1507199627
    [author] => Ivan Dudarev
    [license] => MIT
    [networks] => Array
        (
            [count] => 276148
            [data] => Array
                (
                    [country] => Array
                        (
                            [0] => code
                            [1] => name
                        )
                )
        )
)
```
## Поиск информации об IP адресе
```php
print_r($iptool->find('81.32.17.89'));
```
```text
Array
(
    [network] => Array
        (
            [0] => 81.32.0.0
            [1] => 81.48.0.0
        )
    [data] => Array
        (
            [country] => Array
                (
                    [code] => es
                    [name] => Spain
                )
        )
)
```

## Получить все элементы справочника
```php
print_r($iptool->getRegister('country'));
```
```text
Array
(
    [1] => Array
        (
            [code] => cn
            [name] => China
        )
    [2] => Array
        (
            [code] => es
            [name] => Spain
        )
...
    [N] => Array
        (
            [code] => jp
            [name] => Japan
        )
)
```

## Получение элемента справочника по его порядковому номеру
```php
print_r($iptool->getRegister('country',2));
```
```text
Array
    (
        [code] => cn
        [name] => China
    )
)
```