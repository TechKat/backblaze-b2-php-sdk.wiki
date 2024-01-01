# How To Use

```php
<?php

use TechKat\BackBlazeB2\Client;

$keyID = '...';
$applicationKey = '...';

$client = new Client($keyID, $applicationKey);

$response = $client->createKey([
  'keyName' => 'A-Leash-A-Keys',
  'capabilities' => [
    'listKeys',
    'listAllBucketNames',
    'listBuckets',
    'readBuckets',
    'writeBuckets',
    // ...
  ],
  'validDurationInSeconds' => 86400,
  'bucketId' => 'BUCKET_ID',
  // ...
]);

return $response;
```

# Expected Result

```jsonc
{
  "keyName": "A-Leash-A-Keys",
  "applicationKeyId": "NEW_KEY_ID",
  "capabilities": [{
    "listKeys",
    "listAllBucketNames",
    "listBuckets",
    "readBuckets",
    "writeBuckets",
    // ...
  }],
  // ...
}
```

# Backblaze B2 API Documentation

https://www.backblaze.com/apidocs/b2-create-key