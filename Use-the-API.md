To use the API, you must have an API key. You find your API key at the dashboard.
Screeenly doesn't store your screenshots forever. **1 hour after the creation of a screenshot, the file will be deleted on the server!** (A scheduled command, `screeenly:cleanup`, runs hourly and deletes older files.)

## Available API Endpoints

The base url for all API calls is `https://domain-to-screeenly-instance.com/api/v1`.
In the case of screeenly.com the base URL would be `https://screeenly.com/api/v1`.
The response type is always JSON.

### `POST /fullsize`

Create a screenshot of a given URL. Authenticate with your API key. Send it as the `key` field of the request (form data, JSON body or query string). An `Authorization: Bearer` header is not supported.

#### Payload

| keyname | type    | validation | default value | description |
| ------- | ------- | ---------- | ------------- | ----------- |
| key     | string  | required   |               | Your Screeenly API key |
| url     | string  | required   |               | Website which should be captured. Must be a valid URL with a resolvable host. |
| width   | integer | optional   | 1024          | Width of the browser viewport in pixels (min 10, max 2000). 300 roughly equals a mobile device. |
| height  | integer | optional   |               | Height of the screenshot in pixels (min 10). If you leave it out, the full page is captured. |
| delay   | integer | optional   | 1             | Delay in seconds before the screenshot is taken (min 0, max 15) |

Without `height`, the browser window is 768 pixels high and the screenshot covers the full page. The screenshot is taken with a Chrome user agent that contains `screeenly-bot 2.0`.

#### Success response (HTTP 200)

| keyname    | description |
| ---------- | ----------- |
| path       | URL of the image file on the Screeenly server |
| base64     | Image as a data URI, usable as `<img src="$response->base64">` |
| base64_raw | Base64-encoded image. Use this if you want to store the image directly as a file. |

#### Error responses

| HTTP Code | Body | Cause |
| --------- | ---- | ----- |
| 401 | `{"title": "An error accoured", "message": "No API Key specified."}` | No API key, or a key that doesn't exist |
| 422 | `{"title": "An error accoured", "message": "Validation Error: ..."}` | Validation failed. The message contains the first validation error. |
| 500 | `{"title": "...", "message": "...", "error": {"status": 500, "detail": "..."}}` | The screenshot couldn't be created |

(The misspelling of "accoured" is part of the v1 contract and stays as it is.)

## A word about errors

Everything other than HTTP status 200 should be considered an error. Check the status code first, then read the body.
