# Contributing Guide

## dbt Model Standards
- Keep raw cleaning inside staging models (`stg_*`).
- Expose business metrics and joins strictly in marts.
- Add `unique` and `not_null` tests for every primary key in `schema.yml`.

## Security
- Never commit `.env`, `profiles.yml`, or local database files.
