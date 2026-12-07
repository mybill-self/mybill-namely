# Namely (BD) integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `namely`
- Class: `Modules\DomainProviders\Namely\NamelyRegistrar`
- Installed path: `modules/domain_providers/namely/NamelyRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `nameservers` — read and save nameservers
- `dns` — manage DNS records
- `pricing` — import TLD pricing

## Settings

- `api_key` (password), required — API Key. Partner Portal → Settings → API & integrations.
- `default_purpose` (text) — Default Purpose. .bd domains need a purpose, e.g. Business/E-commerce. Blank uses the first one Namely lists.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
