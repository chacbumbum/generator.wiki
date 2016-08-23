### Install
```shell
    composer require qsoft/generator:dev-master
```
### Provider
```php
    Qsoft\Generator\GeneratorServiceProvider::class,
    Chumper\Zipper\ZipperServiceProvider::class,
```
### Alias
```php
    'Zipper'    => Chumper\Zipper\Zipper::class,
```
### Publish config
```shell
    php artisan vendor:publish --provider="Qsoft\Generator\GeneratorServiceProvider"
```
### Config
`config/qsoft-generator.php`
```php
    /**
     *
     * Url app generator
     * ex: http://example.com/generator
     */
    'url'                => 'generator',
```
`app/Http/Middleware/VerifyCsrfToken.php`
```php
    /**
     * The URIs that should be excluded from CSRF verification.
     *
     * @var array
     */
    protected $except = [
        '/api/*',
    ];
```

