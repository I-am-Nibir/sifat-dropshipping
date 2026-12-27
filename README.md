<div align="center">

# 🚀 SifatDropShipping

**An animated ecommerce and dropshipping platform priced in Bangladeshi Taka.**

[![Node.js](https://img.shields.io/badge/Node.js-Server-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/) [![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)](https://expressjs.com/) [![License](https://img.shields.io/badge/License-GPL%203.0-blue)](LICENSE)

</div>

## Overview

SifatDropShipping is a full stack store with accounts, guest checkout, order tracking, an admin dashboard, and a Master Sync webhook that lets vendor stores push orders into one master dashboard.

## Features

* Animated storefront with product cards, cart, promo codes, and live order tracking.
* Customer registration, login, profile, and order history.
* Guest checkout for buyers who do not want an account.
* Admin dashboard with live product management.
* Master Sync webhook with vendor keys and duplicate order protection.
* Server side order totals so client prices cannot be trusted blindly.
* Passwords stored with scrypt hashes and vendor keys stored as hashes.

## Built With

Node.js, Express, plain JavaScript, HTML, CSS, and JSON data files.

## Run Locally

```bash
npm install
npm start
```

## Notes

* Set ADMIN_EMAIL and ADMIN_PASSWORD before the first run. There is no default admin password.
* Set AUTH_SECRET in production.
* Point DATA_DIR at persistent storage in production.
* Opening the public page without Node gives a standalone browser demo, while accounts and Master Sync need the server.

## License

This project is licensed under the GNU General Public License version 3. See [LICENSE](LICENSE) for the full text.
