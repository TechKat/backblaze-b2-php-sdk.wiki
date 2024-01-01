# Get the bucket's unique ID

```php
$bucketId = $bucket->getId();
// e.g: abc123def456ghi789jkl
```

# Get the bucket's friendly name

```php
$bucketName = $bucket->getName();
// e.g This-Bucket-Is-So-Cool
```

# Get the bucket's type

```php
$type = $bucket->getType();
// e.g allPublic
```

# Get the bucket's revision number

```php
$revision = $bucket->getRevision();
// e.g 2
```

# Get the bucket's Cross-Origin-Resource-Sharing rules as an array.

```php
$corsRules = $bucket->getCORSRules();
// e.g [0] => [
//              'allowedHeaders' => [
//                'authorization',
//                'range'
//              ],
//              'allowedOperations' => [
//                'b2_download_file_by_id',
//                'b2_download_file_by_name',
//              ],
//              'allowedOrigins' => ['https'],
//              'corsRuleName' => 'downloadFromAnyHttpsOrigin',
//              'exposeHeaders' => null,
//              'maxAgeSeconds' => 3600,
//            ],
//            ...
```

# Get the bucket's lifecycle rules as an array

```php
$lifecycleRules = $bucket->getLifeCycleRules();
// e.g [0] => [
//              'daysFromHidingToDeleting' => 7
//              'daysFromUploadingToHiding' => null,
//              'fileNamePrefix' => null,
//            ],
//            ...
```