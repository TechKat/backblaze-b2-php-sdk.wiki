# How To Use

```php
<?php

use TechKat\BackBlazeB2\Client;

$keyID = '...';
$applicationKey = '...';

$client = new Client($keyID, $applicationKey);

$response = $client->cancelLargeFile([
  'fileId' => 'B2_FILE_ID',
]);

return $response;
```

# Expected Result

```jsonc
{
  "fileId": "B2_FILE_ID",
  "accountId": "YOUR_ACCOUNT_ID",
  "bucketId": "BUCKET_ID",
  "fileName": "bigfile.dat",
}
```

# Backblaze B2 API Documentation

https://www.backblaze.com/apidocs/b2-cancel-large-file