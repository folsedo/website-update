# website-update
# Procore Products Web App Fix — Cancelled Orders Removed

## Overview

Troubleshot and repaired a Procore Products web application running on an Apache web server. The task focused on removing cancelled orders/products from the live website and restoring proper frontend functionality.

## Environment

- Server: dev-performance
- Web Server: Apache HTTPD
- Web Root: `/var/www/html`
- Application Path: `/var/www/html/procore-products/`
- Tools Used: Linux, Apache, Vim, grep, find, sed, cp, systemctl

## What I Fixed

- Removed cancelled order rows from the dashboard order list
- Removed cancelled product rows from the products page
- Fixed incorrect deployment paths between multiple `products.html` locations
- Restored missing frontend assets including CSS, JavaScript, images, and fonts
- Removed leftover maintenance banner
- Reloaded Apache and verified the site rendered correctly

## Troubleshooting Steps

1. Verified Apache service status with `systemctl status httpd`
2. Located the correct application files under `/var/www/html`
3. Used `find` and `grep` to identify the active `products.html` and `index.html` files
4. Edited HTML files with `vi`
5. Removed full `<tr>` table row blocks for cancelled orders/products
6. Copied corrected files into the correct live Apache web paths
7. Reloaded Apache using `systemctl reload httpd`
8. Validated the updated pages in the browser

## Key Commands Used

```bash
systemctl status httpd
find . -name "products.html"
grep -n "<td" ./procore/products.html
vi ./procore/products.html
vi ./procore/index.html
sudo cp ./procore/products.html /var/www/html/products.html
sudo cp ./procore/products.html /var/www/html/procore-products/removeCancelledProducts/products.html
sudo cp ./procore/index.html /var/www/html/index.html
sudo systemctl reload httpd
