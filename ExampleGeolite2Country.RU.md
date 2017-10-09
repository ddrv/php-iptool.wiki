# [Документация](Navigation.RU) / [Примеры](Examples.RU) / Пример создания БД используя данные GeoLite2 Country

Язык: [EN](ExampleGeolite2Country.EN) **RU**

```php
<?php
/* Используем директорию для хранения временных файлов. У скрипта должны быть права на запись в эту директорию. */
$tmpDir = __DIR__.DIRECTORY_SEPARATOR.'tmp';

/* Инициализируем класс Converter. */
$converter = new \Ddrv\Iptool\Converter($tmpDir);

/* Указываем путь для сохранения БД. Скрипт должен иметь права на запись этого файла. */
$dbFile = __DIR__.DIRECTORY_SEPARATOR.'data'.DIRECTORY_SEPARATOR.'iptool.geo.country.dat';

/* УРЛ для скачивания архива.*/
$url = 'http://geolite.maxmind.com/download/geoip/database/GeoLite2-Country-CSV.zip';

/* Имя временного файла. */
$tmpFile = $tmpDir . DIRECTORY_SEPARATOR . 'geolite2country.zip';

/* Скачиваем архив. */
copy($url,$tmpFile);

/* Ищем в архиве путь к нужным файлам. */
$zip = new ZipArchive();
if ($zip->open($tmpFile) !== true) die;
$i = -1;
$zipPath = null;
do {
    $i++;
    $csv = $zip->getNameIndex($i);
    preg_match('/(?<file>(?<zipPath>.*)\/GeoLite2\-Country\-Blocks\-IPv4\.csv)$/ui', $csv, $m);
} while ($i < $zip->numFiles && empty($m['file']));
$zipPath = $m['zipPath'];
$zip->close();

/* Запоминаем в переменные пути к нужным CSV файлам. */
$locations = 'zip://' . $tmpFile . '#'.$zipPath.DIRECTORY_SEPARATOR.'GeoLite2-Country-Locations-en.csv';
$networks = 'zip://' . $tmpFile . '#' . $m['file'];

/* Устанавливаем инфорацию об авторе. */
$converter->setAuthor('Ivan Dudarev');

/* Указываем лицензию. */
$converter->setLicense('MIT');

/* Добавляем исходники в формате CSV. */
$converter->addCSV('locations',$locations,1);
$converter->addCSV('networks',$networks,1);

/* Описываем справочник Geo. */
$country = array(
    'code' => array(
        'type' => 'string',
        'column' => 4,
        'transform' => 'low',
    ),
    'name' => array(
        'type' => 'string',
        'column' => 5,
    ),
);
$converter->addRegister('country','locations',0, $country);

/* Описываем диапазоны. */
$data = array(
     'country' => 1,
);
$converter->addNetworks('networks', 'inetnum', 0, 0, $data);

/* Компилируем БД. */
$converter->create($dbFile);

/* Удаляем временный файл */
unlink($tmpFile);

/* Получаем информацию о созданной БД */
$iptool = new \Ddrv\Iptool\Iptool($dbFile);
print_r($iptool->about());

/* Ищем в БД информацию по адресу */
print_r($iptool->find('95.215.84.0'));
```
