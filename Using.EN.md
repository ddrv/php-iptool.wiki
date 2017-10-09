# [Documentation](Navigation.EN) / Using

language: **EN** [RU](Using.RU)

## Initialization IP Tool
```php
$iptool = new \Ddrv\Iptool\Iptool('/path/to/iptool.database');
```

## Get information about created database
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
## Search information about IP Address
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

## Get all items in register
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

## Get register item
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
