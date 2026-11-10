# sc-webframe reference

PHP, apt `simply-cpp-webframe` (noble and later). Guide: [Web framework](Web-Framework).

## Files

| Where | What |
|---|---|
| `/usr/share/php/sc-webframe` | The classes and `autoload.php` (`require_once 'sc-webframe/autoload.php'`) |
| `/usr/share/sc-webframe/public` | Served under `/framework`: `js/app.js`, `css/style.css`, `js/serviceworker.js`, `login.php`, `logout.php`, `resetpassword.php`, `signup.php`, `confirmemail.php`, `landing.php` (the menu), `admin/users.php`, `admin/password.php`, `admin/menu.php` and `admin/config.php` (Administer), `profile.php`, `privacypolicy.php`, `termsofuse.php`, `datadeletion.php`, `cookies.php`, `invalidinputs.php` |
| `/usr/share/sc-webframe/sql/schema.sql` | `access.users`, `access.levels`, `access.grants`, `framework.menu`, `framework.menu_access`, and the menu's own items |
| `/usr/share/doc/simply-cpp-webframe/examples/hello` | A Hello world site |

## Classes

| Class | Use |
|---|---|
| `Config` | `Init(Anonymous, Landing, Access, Current, Shown, Edit)` starts a page; `Get('app.name')` reads a setting by path, `Has()`, `Set()` (this request only); `File()`, `Load()`; `AppName()`, `CompanyName()`, `CompanyEmail()`, `FrameworkURL('login.php')`, `Home()`, `LoadPage()`, `Origin()` |
| `Page` | `AddContent()`, `AddScript()`, `Landing()` (the start page); shown when the script ends |
| `HTML\*` | Every HTML element; `HTML\Spec` holds what each allows; text is escaped |
| `BS\*` | Bootstrap 5.3: `Card`, `Button`, `Menu`, `ModalDialog`, `OffCanvas`, `Toast`, `Alert*`, `Grid`, `Container`, forms (`DatePicker`, `TimePicker`, `DateTimePicker`, `MultiSelect` with `Source()` and `Creatable()`, and since 1.17.0 `FileInput`, `Choices`, `PasswordInput`, `NumberInput`, `OtpInput`), tables, `Pagination`, `Avatar`, `Email`; enums `Color`, `Icon`, `ScreenSize`, `PadSize`, `Side`, `Dismiss` |
| `Auth\Base` | `LoggedIn()`, `ID()`, `Email()`, `FirstName()`, `HasAccess(code)`, `SystemAdmin()`, `Allowed(page)`, `CanEdit(page)`, `Approved()`, `Providers()`, `Login()`, `Logout()` |
| `Auth\Google`, `Microsoft`, `Apple`, `GitHub`, `Facebook` | The sign-in providers, on when their section is in the settings |
| `Auth\Password` | Email address and password sign-in (since 1.3.0; email only since 1.5.0), on with `auth.password.enabled`: every password is chosen through an emailed link (invitations, sign-up, resets, changes), Argon2id hashes, a lock after wrong passwords |
| `Auth\JWT` | The sign-in tokens: HS256 with `auth.secret`; providers' RS256 ID tokens checked against their published keys |
| `User` | `Register()`, `Access(id)`, `Levels()`, `All()`, `SetAccess(id, code, granted)`, `Profile(id)`, `DisplayName()`, `SetDisplay()`, `SetName()`, `SetPhoto()`, `RemovePhoto()`, `Blocked()` |
| `MenuLayout` | `Build(menu, section)`, `IsPublic(page)`, `Roles(page, edit)`, `All()`, `Parents()`, `Add()`, `Update()`, `SetAccess()`, `Delete()` |
| `DB` | PostgreSQL with `$1` parameters: `Rows()`, `Row()`, `Value()`, `Assoc()`, `Exists()`, `Exec()`, `Transaction(fn)`, `Sort(fields)`; booleans come back as `'t'` and `'f'` |
| `Storage\Backend`, `Storage\Postgres`, `Storage\Store` | Where users, access and the menu are kept; `Store::Get()`, `Store::Use()` |
| `Rest` | An HTTP client over curl |
| `PolicyPage` | The policy pages' layout |
| `Server`, `Post`, `QueryString`, `ErrorHandler`, `ErrorType` | The request, and errors shown in the page (in full for admins) |

## Settings

The first of: the `WEBFRAME_CONFIG` constant, the `WEBFRAME_CONFIG` environment variable, the `webframe.config` php.ini
setting, `/etc/sc-webframe/config.json`.

| Setting | Meaning |
|---|---|
| `app.name`, `app.description` | The site's name and description: the title, the policies |
| `app.company`, `app.country`, `app.email` | Who runs it, in the policies |
| `app.timezone` | PHP's timezone |
| `app.home` | The page Home opens (`/home.php`) |
| `app.logo`, `app.image`, `app.theme_color` | The menu's logo (else the name), the link preview image, the browser's colour |
| `app.framework_url` | Where the package's pages are served (`/framework`) |
| `app.policies_updated` | The date the policies show |
| `database.connection` | A libpq connection string; or `database.host`, `port`, `dbname`, `user`, `password`, `sslmode` |
| `auth.secret` | Signs the sign-in tokens; else the file `jwt.key` in `auth.keys_dir` |
| `auth.keys_dir` | Key files, e.g. Apple's .p8 (`/etc/sc-webframe/keys`) |
| `auth.cache_dir` | The providers' public keys, cached (`/var/cache/sc-webframe/jwks`, made by the package for www-data); not cached when it can't be written |
| `auth.first_admin` | While nobody is an admin, who becomes one at sign-in: `true` (the first to sign in, the default; on a public site, sign in straight away), an email address, or `false` |
| `auth.google` | `client_id`, `client_secret` |
| `auth.microsoft` | `client_id`, `client_secret`, `tenant` |
| `auth.apple` | `client_id`, `team_id`, `key_id`, `key_file` |
| `auth.github` | `client_id`, `client_secret` |
| `auth.facebook` | `app_id`, `app_secret` |
| `auth.password` | `enabled`, `min_length` (10), `session_days` (30), `signup` (false); needs mail |
| `mail.from`, `mail.redirect`, `mail.disabled` | `BS\Email`'s sender, a development redirect, and switching mail off |
| `storage.class` | A `Storage\Backend` instead of `Storage\Postgres` |
| `menu.editor` | The page that manages the menu: changes that would take it from admins are undone (default: the package's `admin/menu.php` when the menu has it) |
