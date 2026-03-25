# Stockify

Stock management system built with Laravel 10, MySQL, Tailwind CSS, and Flowbite.

## Features

- Authentication with roles (Admin, Manager, Staff)
- Product management
- Category management
- Supplier management
- Stock transactions (in/out)
- Dashboard with statistics

## Installation

1. Clone the repository
2. Run `composer install`
3. Run `npm install` (if using frontend)
4. Copy `.env.example` to `.env` and configure database
5. Run `php artisan migrate`
6. Run `php artisan db:seed` (if seeders exist)
7. Run `php artisan serve`

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
