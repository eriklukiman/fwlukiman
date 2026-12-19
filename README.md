# Lukiman Framework

A lightweight PHP application framework for building JSON and XML web services. It provides class-based routing, dependency loading, database and cache abstractions, authentication and authorization helpers, mail and trigger services, and PHPUnit support.

## Requirements

- PHP 8.5 or newer
- Composer
- Apache with `mod_rewrite` enabled, or another web server configured to route requests to `index.php`
- Optional services used by the example configuration:
  - MySQL-compatible database
  - Memcached, Redis, APC, or APCu

## Installation

1. Clone the repository and install PHP dependencies:

   ```bash
   git clone https://github.com/eriklukiman/fwlukiman.git
   cd fwlukiman
   composer install
   ```

2. Configure the application constants in `includes/const.php`:

   ```php
   define('ROOT_PATH', '/absolute/path/to/the/project/');
   define('LUKIMAN_ROOT_PATH', ROOT_PATH);
   define('LUKIMAN_NAMESPACE_PREFIX', 'Lukiman');
   ```

   `ROOT_PATH` and `LUKIMAN_ROOT_PATH` must point to the repository root.

3. Create the environment configuration:

   ```bash
   cp config/Env_example.php config/Env.php
   ```

   Available environments are `PRODUCTION`, `STAGING`, and `DEVELOPMENT`. Environment-specific files use names such as `config/Database.production.php` or `config/Database.staging.php`; if no environment-specific file exists, the framework falls back to `config/Database.php`.

4. Update the files under `config/` for your database, cache, authentication, encryption, mail, token, and Swoole database settings.

5. Start the application with Apache or PHP's development server:

   ```bash
   php -S localhost:8000 index.php
   ```

   When using PHP's development server, requests containing route information can be passed directly to `index.php`.

## Routing

The front controller maps a URL path to a controller class and action.

For example, `/Publics/Tes/Param` resolves to:

- Controller: `Lukiman\Modules\Publics\Tes`
- Action: `do_Param`
- Source: `Modules/Publics/Tes.php`

Action methods use the `do_` prefix. Controller names and URL segments are converted to namespace names, and any remaining path segments are passed to the action as parameters.

The framework includes an example JSON controller in `Modules/Publics/Tes.php`. It exposes actions such as:

```text
/Publics/Tes/Param
/Publics/Tes/Insert
/Publics/Tes/Select
/Publics/Tes/Summarized
/Publics/Tes/Cache
```

## Creating a Controller

Extend `Lukiman\Cores\Controller\Json` for JSON responses or `Lukiman\Cores\Controller\Xml` for XML responses:

```php
<?php

namespace Lukiman\Modules;

use Lukiman\Cores\Controller\Json;

class Hello extends Json
{
    public function do_Index(mixed $param): mixed
    {
        return ['message' => 'Hello, world!'];
    }

    public function do_Greet(mixed $param): mixed
    {
        $name = $param[0] ?? 'Guest';
        return ['message' => "Hello, {$name}!"];
    }
}
```

Place the controller at `Modules/Hello.php`, then access it through `/Hello` or `/Hello/Greet/Erik`.

## Configuration

Configuration files live in `config/`:

| File | Purpose |
| --- | --- |
| `Env.php` | Selects production, staging, or development configuration |
| `Database.php` | Database engine, driver, host, credentials, and options |
| `Cache.php` | Cache engine and connection settings |
| `Authentication.php` | Authentication providers and token settings |
| `Authorization.php` | Authorization configuration, if present |
| `Encryption.php` | Encryption engine settings |
| `Mail.php` | Mail provider settings |
| `Token.php` | Token configuration |

Environment-specific configuration is resolved by `Lukiman\Cores\Loader::resolveConfigFile()`.

## Testing

Run the PHPUnit suite:

```bash
composer test
```

The tests are located in `tests/` and use `includes/const.php` as the bootstrap. The repository also includes `tests.sh` for running PHPUnit with `includes/preLoading.php`.

## Project Structure

```text
Assets/       HTML and PHP assets
Components/   Shared application components
config/       Application and environment configuration
Cores/        Framework services and infrastructure
Libraries/    Framework library extensions
Models/       Data models and schemas
Modules/      Application controllers
Test/         Legacy/manual test controllers
tests/        PHPUnit tests
includes/     Bootstrap constants and autoloading
```
