# Web framework (PHP)

**sc-webframe** (apt `simply-cpp-webframe`, [repo](https://github.com/roelofrossouw/simply-cpp-webframe)) is a PHP web
framework: pages built from HTML and Bootstrap 5 classes, a menu that decides who may open which page, access levels
in PostgreSQL, and sign-in with Google, Microsoft, Apple, GitHub, Facebook, or an email address and password. It is plain PHP (8.3 or later, so Ubuntu
noble and later), nothing to compile, Apache-2.0.

```bash
sudo apt install simply-cpp-webframe
```

## A page

```php
<?php
  require_once 'sc-webframe/autoload.php';   // /usr/share/php/sc-webframe, on Debian's include_path

  use BS\{Button, Card, Icon};

  Config::Init();                            // Signed in, and allowed by the menu
  Page::AddContent($Card = new Card());
  $Card->AddChild(new HTML\Header(2, 'Orders'));
  $Card->AddParagraph('Today\'s orders, newest first.');
  foreach (DB::Rows('select id, customer from app.orders where placed > now() - interval \'1 day\' order by placed desc') as $Order)
  {
    $Card->AddChild($Button = new Button($Order['customer'], Icon::Box, '/app/order.php?id=' . $Order['id']));
    $Button->Modal();                        // Opens in the popup
  }
```

The page is shown when the script ends: in full when the browser opens it, or only the part that changes when the
site's script (`js/app.js`) loads it into the page, a popup, a side panel or a toast.

## A site

A site is a document root with an `index.php` (`Config::Init(Anonymous: true, Landing: true); Page::Landing();`), a
`home.php`, and its own pages; a settings file; the package's pages served under `/framework`; and the tables of
`/usr/share/sc-webframe/sql/schema.sql` in its database.

```apache
Alias /framework /usr/share/sc-webframe/public
<Directory /usr/share/sc-webframe/public>
    Require all granted
</Directory>
SetEnv WEBFRAME_CONFIG /etc/hello/config.json
```

```json
{
  "app": {"name": "Hello", "company": "Example Ltd", "email": "info@example.com", "timezone": "Africa/Johannesburg"},
  "database": {"host": "db.example.com", "dbname": "hello", "user": "hello", "password": "..."},
  "auth": {
    "secret": "a long random string",
    "google": {"client_id": "...", "client_secret": "..."},
    "github": {"client_id": "...", "client_secret": "..."}
  }
}
```

A sign-in provider is offered once its section is in the settings; its redirect URL is
`https://<site>/framework/login.php`. The package installs a whole Hello world site in
`/usr/share/doc/simply-cpp-webframe/examples/hello`.

## Who may open what

The menu decides, closed by default. Each item of `framework.menu` targets a page, and `framework.menu_access` gives
access levels the View right on it, and the Edit right too. A page is allowed for the levels of the items that target
it; a public item's page for everyone; a page in no item for nobody. Popups and pages that save changes name the menu
page they belong to:

```php
Config::Init(Access: '/app/orders.php', Shown: BS\Dismiss::Modal);   // A popup of the Orders page
Config::Init(Access: '/app/orders.php', Edit: true);                // Saves changes: the Edit right, read from the database
```

New users get the `public` level. The first to sign in also becomes an admin (`auth.first_admin`: `true`, an email address, or `false`; on a public site, sign in straight away after installing). Admins grant more under Administer → Users, and change the menu and its rights under Administer → Menu; everyone signed in has Your profile in the status bar.

With `"password": {"enabled": true}` in `auth` (since 1.3.0; email only since 1.5.0), people sign in with their email address and a password. Every password is chosen through a link emailed to the address, so an account works only once its address is shown to work: admins add accounts (Administer → Users → Add a user, which emails an invitation) and send password links with the key button; with `"signup": true` anyone can create an account from a link emailed to them; Forgot your password? and Your profile email links too, and a new email address is confirmed by a link sent to it. Five wrong passwords lock an account for 15 minutes. Load the schema again after upgrading: 1.3.0 added `access.passwords` and `access.sign_in_failures`.

## Keeping users elsewhere

`Storage\Postgres` keeps users, access and the menu in the settings' database. A site can keep them elsewhere, behind
its own REST service say, with a class implementing `Storage\Backend`, named in the settings
(`"storage": {"class": "MySite\\Storage"}`).

See the [reference](Reference-sc-webframe) for the classes and every setting.
