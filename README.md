# Bengali language support for MoonShine

Bengali (`bn`) localization package for the [MoonShine](https://getmoonshine.app) Laravel admin panel.

## Installation

```shell
composer require rabbybubun/moonshine-bn
```

```shell
php artisan vendor:publish --provider="Rabbybubun\MoonShineBn\Providers\BnServiceProvider"
```

Then add `bn` to the MoonShine locales configuration and set the locale to `bn`.

## Included translations

- `lang/bn/auth.php`
- `lang/bn/pagination.php`
- `lang/bn/ui.php`
- `lang/bn/validation.php`

## Disclosure

The Bengali translations were prepared with AI assistance and reviewed by a native Bengali speaker.

## License

MIT
