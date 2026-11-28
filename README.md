# Magic QC: Garment Measurement System

Django application for garment quality control: manage purchase orders and products, upload measurements, compare them with size charts and report the results.

## Apps

| App | Purpose |
|---|---|
| `accounts` | Admin and operator login |
| `products` | Purchase orders, products and standard measurements |
| `measurements` | Upload, validation, QC results, analytics and daily CSV or PDF reports |

## Important

Text file measurements are parsed and validated against size charts. **Image uploads are not analysed yet**: `process_image_file` returns randomly generated placeholder measurements.

## Run locally

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py create_default_users
python manage.py runserver
```

Run the validation tests with `python run_tests.py`.

Default accounts, the Django secret key and the bundled database are for local development only. Replace them before any deployment.

## Documentation

See `QUICK_START.md`, `IMPLEMENTATION_SUMMARY.md` and `ARCHITECTURE_OVERVIEW.md`.
