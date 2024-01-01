# How To Use

```php
<?php

use TechKat\BackBlazeB2\Bucket;
use TechKat\BackBlazeB2\Client;

$keyID = '...';
$applicationKey = '...';

$client = new Client($keyID, $applicationKey);

$response = $client->createBucket([
  'bucketName' => 'This-Bucket-Is-So-Cool',
  'bucketType' => Bucket::TYPE_PRIVATE,
]);

return $response;
```

# Expected Result

```jsonc
{
  "accountId": "YOUR_ACCOUNT_ID",
  "bucketId": "BUCKET_ID",
  "bucketName": "This-Bucket-Is-So-Cool",
  "bucketType": "allPrivate",
  // ...
}
```

# Backblaze B2 API Documentation

https://www.backblaze.com/apidocs/b2-create-bucket