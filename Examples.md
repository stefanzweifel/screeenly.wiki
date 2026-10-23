List of examples. If you have written an example in another language, open a discussion on GitHub with a link and we'll add it here.

## PHP Guzzle

```php
<?php

namespace App\Services\Screeenly;

use GuzzleHttp\Client;
use GuzzleHttp\Psr7\Response;

class HttpClient
{
    /**
     * Make request to screeenly to take screenshot of given URL
     * @param  string $url
     * @return \GuzzleHttp\Psr7\Response
     */
    public function get(string $url): Response
    {
        return (new Client())->request('POST', 'https://screeenly.com/api/v1/fullsize', [
            'headers' => [
                'Content-Type' => 'application/x-www-form-urlencoded',
                'Accept' => 'application/json',
            ],
            'form_params' => [
                'key' => 'YOUR_API_TOKEN',
                'url' => $url,
            ],
        ]);
    }

}

```

### Usage

```php
$response = (new HttpClient())->get('https://en.wikipedia.org/wiki/Special:Random');
$jsonBody = json_decode($response->getBody()->getContents(), true);

$path = $jsonBody['path'];
$base64 = $jsonBody['base64_raw'];
```


## cURL

```shell
curl -X POST https://screeenly.com/api/v1/fullsize \
  -H "Accept: application/json" \
  -d "key=YOUR_API_TOKEN" \
  -d "url=https://en.wikipedia.org/wiki/Special:Random"
```