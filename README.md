# accomio

**accomio** is a web application for searching and booking accommodation. Visitors can search for hotels by location, dates, and number of guests, browse rooms, make a reservation, and manage their account and bookings after signing in.

The project was created as a personal project for the Duke of Edinburgh's International Award (DofE) program in 2024-2025. The hotels and information shown in the application are fictional.

## Features

- Search for accommodation by location, dates, and number of guests.
- Browse hotel details and available rooms.
- Create bookings and view them in a user account.
- Register, sign in, and update account details.
- Browse reviews and a section for hotel partners.
- User interface available in Slovak, English, and German.

## Technology

- PHP
- MySQL with the `mysqli` extension
- HTML, CSS, and JavaScript
- Apache URL rewriting for extensionless URLs, configured in `.htaccess`

The project has no Composer or Node.js manifest and does not include an automated test suite.

## Repository structure

- `index.php` - home page and hotel listings
- `search.php`, `search-hotel.php` - hotel and room search
- `reservation.php` - booking flow
- `login.php`, `user.php`, `scripts/logout.php` - sign-in and account management
- `reviews.php`, `admin.php`, `partners.php` - reviews, administration, and partners
- `about.php`, `help.php`, `contact.php`, `terms.php`, `privacy.php` - information pages
- `styles/` - stylesheets, icons, language images, and hotel images
- `scripts/basic.js` - user interface scripts
- `.htaccess` - URL rewriting rules

## Running locally

1. Install a local web server with PHP and MySQL (for example, XAMPP). PHP must have the `mysqli` extension enabled; Apache must support `.htaccess` and have URL rewriting (`mod_rewrite`) enabled.
2. Place the repository in a directory named `accomio` under Apache's document root, for example `htdocs/accomio`. Some paths in `.htaccess` assume this location.
3. Create a MySQL database named `accomio` and provide the required tables and data.
4. Configure the database credentials in the PHP pages. The source files currently use local defaults (`localhost` / `root` / an empty password); do not use these settings on a public server.
5. Start Apache and MySQL, then open `http://localhost/accomio/`.

**Database note:** This repository does not include a SQL export, migrations, or sample data. Creating the database alone is not enough to run the application; the schema and table contents must be provided separately. The source code uses tables such as `hotels_info`, `hotels_rooms`, `bookings`, `customers`, `hotels_reviews`, and `translations`.

## License

The source code and files are the property of the copyright holder. Use, copying, or modification is not permitted without prior written consent. See [`LICENSE`](LICENSE) for details.
