To use the API, you must have an API key. Just sign up for an account at [screeenly.com](http://screeenly.com). You find your API key at the dashboard.    
Next it's important to know that Screeenly doesn't store your screenshots forever. **12 hours after the creation of a screenshot, the file will be deleted on the server!**

## Available API Endpoints

The base url for all API calls is **`http://screeenly.com/api/v1`**.

### 1. `/fullsize`

Create a screenshot of a given URL.

#### Payload structure:

| keyname       | type          | validation  | default value  |  description | 
| ------------- |-------------| -----| ----- | ----- |
| key           | string | required | | Your Screeenly API Key |
| url      | string      | required| http://screeenly.com | Website which should be captured |
| height | integer | optional |  | Height of screenshot |
| width | integer | optional |  | Width of screenshot viewport (300 equals mobile device) |

