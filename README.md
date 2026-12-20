# Tech Store

A PHP and MySQL storefront demo that takes shoppers from product browsing to a Cash on Delivery order confirmation. An administrator workspace supports catalog and order management.

## Features

- Product catalog, product details, and a browser shopping cart.
- Customer registration, sign-in, and order history.
- Cash on Delivery checkout with server-calculated totals and stock checks.
- Order confirmation with retry protection and customer-scoped receipt access.
- Administrator tools for products, users, and order status .

## Technology

PHP 8.4 or 8.5 with PDO, MySQL 8, HTML, CSS, and JavaScript. Checkout uses database transactions; no external payment API is required.

## Requirements

Use patched PHP 8.4.27+ within the 8.4 series, or PHP 8.5.12+ within the 8.5 series, with PDO MySQL. The application rejects older/unsupported runtime branches. Use a maintained, patched MySQL server; the schema uses MySQL 8-compatible collations and is not claimed compatible with MariaDB. A browser with JavaScript and localStorage is required.

## Fresh local setup

1. Create a NEW empty local database and a dedicated database account. Import [`database.schema.sql`](database.schema.sql), then [`database.catalog.sql`](database.catalog.sql). The catalog seed contains product information only; no user, order or contact-message records are seeded.
2. Set the `TECHSTORE_*` variables listed in [`.env.example`](.env.example) in the PHP process environment. The example file is a reference; PHP does not load it automatically. Supply your own local database credentials without committing them.
3. Start the local server with a writable absolute session directory as shown below, then open <http://127.0.0.1:8000/>. This server is for local development.
4. Register an account at `signup.html` with a unique password of 12–72 bytes. To grant that account administrator access, run `php tools/promote-admin.php your-registered-email` in a terminal using the same database variables. Log out and back in. The command refuses HTTP access and creates no default password.
5. Use `admin-panel.php` for products, users and order status. The runtime database account needs CRUD permissions on this project's tables, not server-wide privileges. Use a separate setup account for schema creation.

PowerShell startup from the project directory:

```powershell
$sessionPath = Join-Path (Get-Location) '.test-tools\sessions'
New-Item -ItemType Directory -Path $sessionPath -Force | Out-Null
php -d "session.save_path=$sessionPath" -S 127.0.0.1:8000 router.php
```

macOS or Linux startup from the project directory:

```bash
mkdir -p .test-tools/sessions
php -d "session.save_path=$PWD/.test-tools/sessions" -S 127.0.0.1:8000 router.php
```

Use an absolute path: a relative `session.save_path` can resolve under an endpoint's directory and cause login/CSRF state to disappear. The supplied development router denies hidden test storage; keep private files outside a production web root.

Existing databases need separately reviewed InnoDB/`login_attempts` changes and must allow the `cod` payment value. New schemas accept only `cod`. Do not silently convert historical payment values or import the fresh schema over real data. If `cod` is already supported, this checkout fix needs no schema migration: retry protection uses the existing unique `order_number` index. No real database was modified.

## Runtime configuration

| Variable | Purpose | Placeholder in `.env.example` |
| --- | --- | --- |
| `TECHSTORE_DB_HOST`, `TECHSTORE_DB_NAME`, `TECHSTORE_DB_USER`, `TECHSTORE_DB_PASS` | Local database connection | `localhost`, `tech_store`, placeholder user and password |
| `TECHSTORE_SITE_URL` | Base URL used in email links | `http://localhost/tech_store` |
| `TECHSTORE_ADMIN_EMAIL`, `TECHSTORE_MAIL_FROM` | Must be configured before enabling mail | `admin@example.com`, `noreply@example.com` |
| `TECHSTORE_ACTION_SECRET` | At least 32 random bytes, for signed action links | placeholder text, replace it |
| `TECHSTORE_MAIL_ENABLED` | Set to `1` to enable mail delivery (disabled otherwise) | `0` |

Keep these values outside version control.

Mail delivery is disabled unless `TECHSTORE_MAIL_ENABLED=1`. A separately configured mail transport and delivery verification are required. Signed links display a confirmation page; state changes require POST and a CSRF token. Cash on Delivery (COD) is the only checkout method. No bank/card details are requested and no online charge is made. Password recovery directs users to the contact page; there is no automatic password-reset email flow.

## Checkout and confirmation

Add products, enter the delivery fields and select Place Order. Prices, shipping, coupon calculations and stock are validated on the server within a transaction. The cart is cleared only after a successful save response, then the browser opens the canonical Thank You page with the saved order number, products, server total, delivery details and COD. Failures keep the cart and form fields for retry.

Both form and JSON checkout require a CSRF token and a session/account-bound `checkoutToken` from [`php/checkout_token.php`](php/checkout_token.php). Reusing the same attempt returns the saved order through the existing unique order number instead of reserving stock again. Attempts last 24 hours with the latest 20 retained per session; a completely new checkout attempt is a new purchase. Native form success uses HTTP 303 followed by a read-only GET confirmation. Receipt refresh never resubmits checkout or clears a new cart. Logged-in owners/admins and the originating guest session can view the appropriate receipt.

## Security and testing

CSRF tokens protect form/API changes, session IDs regenerate on login, protected requests recheck account status/role, and login attempts are throttled. Checkout derives prices and stock from the database. Cancellation/reopening adjusts stock transactionally. Order details require ownership or administrator access; guest receipts require the originating session. Dynamic product/cart/order text is escaped before HTML insertion. The order-email footer contains fictional contact information included for demonstration.

The checkout revision passed 40 HTTP/database checks and 17 checkout DOM-emulation checks. The existing 56 HTTP/security/path/JSON and 28 DOM checks were also rerun successfully, plus four fresh-schema checks. CLI administrator provisioning passed in the earlier review. The public demonstration coupon is `DEMO20`. DOM emulation does not verify a real browser's rendering, responsive layout or every pointer/keyboard interaction. Live mail and production deployment were not tested. Apache configuration was reviewed but not run; if using Apache 2.4, enable the supplied [`.htaccess`](.htaccess) rules and `mod_rewrite`. It fails closed without the rewrite module. Keep databases, test storage and private files outside public access.

### Automated tests

[`tests/integration_test.php`](tests/integration_test.php) drives the running application over HTTP against a disposable MySQL database. It covers router protection, the catalog API, CSRF on sign-up, password hashing, login, server-side order totals with a tampered client price, stock updates, idempotent checkout retries, COD-only payment, unpriced products, receipt access by another visitor, and login throttling. Every push and pull request runs it in [GitHub Actions](.github/workflows/ci.yml) with PHP 8.4 and MySQL 8.4, after a `php -l` check of every PHP file.

```bash
# with the server running and TECHSTORE_DB_* pointing at a throwaway database
php tests/integration_test.php
```

See the [security review](PUBLIC_RELEASE_SECURITY_REPORT.md) for release scope and limitations and the [file inventory](COMMIT_FILES.txt) for the reviewed release contents.
