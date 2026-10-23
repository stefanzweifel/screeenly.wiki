# Read the Code or "How is the app structured?"

At its core screeenly is a [Laravel](http://laravel.com) application. In a typical Laravel installation, the logic and all classes of the application are stored in the `/app` folder.
In screeenly I've decieded to split the actual application code from the Laravel "core" code. You find the code related to screeenly in `/modules/Screeenly`.

## The `/modules/Screeenly` folder

This folder contains as already said the core of the application. In this section I would like to point out what each subfolder contains and how its content is used throughout the application.

### `Contracts`

Contracts contains interfaces which are bound in Laravels IoC Container. There's for example a `CanCaptureScreenshot` Interface. This interface is implemented by the browser classes in `Services`: `ChromeBrowser` (Browsershot with a local Chrome) and `AwsBrowser` (Browsershot on AWS Lambda through Sidecar).
If I would like to use a different technology to capture screenshots I could create a new class which implements this interface. 
Then I simply would have to switch the binding in the `ScreeenlyServiceProvider`.

### `Entities`

Entities contains simple PHP Objects / Classes with the only purpose to improve and simplify the code a bit. These are `Url` (the URL to capture) and `Screenshot` (the stored file, its public URL and its base64 representation).

### `Guards`

Guards contains custom Authentication Guards. You can read more about Guards [here](https://laravel.com/docs/13.x/authentication).
The `ScreeenlyTokenGuard` is responsible for the authentication of a user during an API call.
The class reads the provided ApiKey and checks if it's a valid key. The corresponding user is than added to the current Request Object.

### `Http`

The Http folder is very similar to the default Http folder found in every Laravel application. It contains `Controllers`, `Middleware`, `Requests` and the routes-files (`api.php`, `web.php` and `console.php`).

The API controller in `Controllers/Api/v1` serves `POST /api/v1/fullsize`. The dashboard, settings, API key management and GitHub OAuth controllers live in `Controllers/App`.

### `Models`

Models contains the [Eloquent](https://laravel.com/docs/13.x/eloquent) Models of the application.
The application is thankfully quite small and doesn't have many models.

### `Providers`

The Providers folder contains our `ScreeenlyServiceProvider`. This class registers our custom View Namespace, binds our `CanCaptureScreenshot` Interface to an Implementation and registers our `ScreeenlyTokenGuard`. It binds `AwsBrowser` when `SCREEENLY_USE_AWS_LAMBDA_BROWSER` is `true` and `ChromeBrowser` otherwise.

### `Resources`

In Resources you can find all Blade Views used by the application.

### `Services`

The Services folder contains the core logic how we pass width, height and other parameters from PHP to Chrome. `CaptureService` collects the parameters and calls the bound browser. `ChromeBrowser` and `AwsBrowser` create the screenshot with Browsershot. `InMemoryBrowser` is a fake used in the tests.

## The `/app` folder and Laravel's bootstrap

The app uses Laravel's slim structure. Middleware, exception handling, routing and the scheduler are configured in `bootstrap/app.php`. The scheduler runs the `screeenly:cleanup` command every hour. The command is defined in `modules/Screeenly/Http/routes/console.php`.

Configuration specific to screeenly is in `config/screeenly.php` (sandbox, storage disk, Lambda mode) and `config/sidecar.php`.