# MtaaWorks

![Tests](https://github.com/Denniskyalo1/MtaaWorks/actions/workflows/tests.yml/badge.svg)

Machine learning credit scoring for informal-sector borrowers in Kenya (final-year project, Strathmore University).

A borrower consents to share a password-protected M-Pesa statement, receives a score out of 100 and a risk tier (Tier 1 is the strongest) with the main reasons behind it, and then chooses which lender may see it. A lender sees only what the borrower approved, for 30 days.

**Important limitation.** The model was trained and tested on 5,000 *synthetic* borrower records, because no real labelled M-Pesa data was available. The results show that the pipeline works. They do not show how accurate the scores are for real borrowers.

## Contents

1. [What is in this repository](#what-is-in-this-repository)
2. [What is implemented](#what-is-implemented)
3. [How the score and tiers work](#how-the-score-and-tiers-work)
4. [What you need installed](#what-you-need-installed)
5. [Reproducibility checklist](#reproducibility-checklist)
6. [Run it from scratch](#run-it-from-scratch)
7. [Try it with a statement](#try-it-with-a-statement)
8. [Run the tests](#run-the-tests)
9. [Reproduce the model results](#reproduce-the-model-results)
10. [Pilot deployment and test builds](#pilot-deployment-and-test-builds)
11. [Settings reference](#settings-reference)
12. [Troubleshooting](#troubleshooting)

## What is in this repository

| Folder | What it is | Technology |
|---|---|---|
| `ml-service` | Scoring service: statement reader, model, credit report PDF | Python, FastAPI, scikit-learn |
| `laravel` | Backend API: accounts, consent, roles, lender access, loan requests, reports | Laravel 13, Sanctum, MySQL/MariaDB or SQLite |
| `mobile` | Borrower app (Android, iOS) | Flutter |
| `mobile/mtaaworks_lender_portal` | Lender and admin web portal | Flutter web |
| `.github/workflows` | `tests.yml` runs all automated tests on every push. `ios-ipa.yml` builds an unsigned iOS app on request. | GitHub Actions |

```
Borrower app ──────┐                         ┌── Scoring service (port 8000)
                   ├──> Laravel API (8001) ──┤    reads the statement, scores it
Lender/admin portal┘                         └── Database
 (port 5000)
```

## What is implemented

- Synthetic data generator, model training and evaluation (Logistic Regression with isotonic probability calibration, AUC-ROC 0.746 on the held-out test set).
- Statement reader with a fast reader and a fall-back reader, a check of its output against the statement's own totals, scoring of up to six statements of one account together, and a check that the name and phone number on the statement match the signed-in borrower.
- Registration, sign-in (including Google), email and phone verification (also from the profile), a set-password option for Google sign-ups, consent, and account deletion.
- An optional rule that a borrower must verify their phone before scoring (`REQUIRE_PHONE_VERIFICATION`).
- Borrower app home screen with quick actions, notifications, an upload progress bar, score history, a record of who opened the score, and scores stored encrypted.
- Lender requests, loan requests, and a lender portfolio summary.
- A PDF credit report with a verification code and QR code that a lender can check in the portal, and that the borrower can withdraw.
- Role checks (borrower, lender, admin) and server-side logout for every role.
- Admin pages in the portal: dashboard counts (no individual scores), adding lenders, suspending and reactivating them, a user list with masked phone and ID numbers, switching an account between borrower and admin, and an audit log of admin actions and lender score views.

Not implemented: automatic statement retrieval through the Daraja API, production hosting, a usability study with real users, and an independent security review. The system was tested on one development machine and on a small pilot server (see [Pilot deployment](#pilot-deployment-and-test-builds)); the pilot is not a production deployment.

## How the score and tiers work

1. The statement reader turns the transactions into **nine behaviour features** per borrower (monthly figures, averaged over the months in the statement).
2. A Logistic Regression model, calibrated with isotonic regression, gives a **probability of default (p)**.
3. **Score = 100 × (1 − p)**. A higher score means a safer borrower.
4. The score is placed in a **fixed risk band**:

| Tier | Score | Estimated default risk |
|---|---|---|
| Tier 1 (safest) | 90 and above | about 10% or less |
| Tier 2 | 80 to under 90 | about 10% to 20% |
| Tier 3 | below 80 | above 20% |

The cut-offs (90 and 80) are set in `ml-service/src/train.py` and stored in `ml-service/models/model_meta.json`. They are a stated assumption, not taken from a lender's loss data, so a real lender would set its own. "Default" follows the common 90-days-past-due convention.

On the 750-record test set, the observed default rate rises from tier to tier, as it should: **Tier 1 4.9%** (264 borrowers), **Tier 2 17.8%** (258) and **Tier 3 33.8%** (228).

The nine features, and how each one pushes the risk:

| Feature | Meaning | Effect on risk |
|---|---|---|
| `inflow_volatility` | How much monthly income swings around its average | Higher = riskier |
| `outflow_to_inflow_ratio` | Money out divided by money in | Higher = riskier |
| `fuliza_usage_frequency` | Fuliza (overdraft) draws per month | Higher = riskier |
| `loan_repayment_regularity` | Share of months with a loan repayment | Higher = safer |
| `bill_payment_consistency` | Share of months with a bill payment | Higher = safer |
| `account_age_months` | Months between first and last transaction | Higher = safer |
| `avg_monthly_inflow` | Average income per month | No effect on risk (by design) |
| `savings_deposit_frequency` | Savings deposits per month | No effect on risk (by design) |
| `transaction_count_monthly` | Transactions per month | No effect on risk (by design) |

The last three are left out of the synthetic default rule on purpose, so the score rewards behaviour and not income size or activity.

**How the synthetic data was made** (`ml-service/src/generate_data.py`, random seed 42): 5,000 borrowers, each with a hidden "reliability" trait that makes the features move together as they would in real behaviour. A default probability is calculated from the six risk features with a logistic formula plus random noise, and each borrower's default label is then drawn at random from that probability (about 18% default). Because the labels are random draws, even the true formula cannot predict them perfectly, which is why the model's AUC is about 0.75 and not close to 1.

## What you need installed

| Tool | Version | Used for |
|---|---|---|
| Python | 3.11 or newer (automated tests run on 3.12; also tried on 3.13 and 3.14) | Scoring service |
| PHP | **8.4 or newer** (developed on 8.5) | Backend. `composer.lock` needs 8.4.1 or newer. |
| Composer | 2.x | Backend dependencies |
| Flutter | Dart SDK `^3.13.5` | Borrower app and lender portal |
| Android Studio emulator | any recent device | Running the borrower app |
| Chrome | any recent | Running the lender portal |
| MySQL or MariaDB | optional | The project was developed on MySQL and the pilot uses MariaDB, but SQLite works and needs nothing installed |

The commands below are for Windows PowerShell, which the project was developed on. The scoring service and the backend also run on Linux (the pilot server runs Linux Mint) and macOS: use `source venv/bin/activate` instead of `venv\Scripts\Activate.ps1`, `export NAME=value` instead of `$env:NAME = "value"`, `cp` instead of `copy`, and `touch` instead of `New-Item ... -ItemType File`.

## Reproducibility checklist

Everything reported for this project can be re-run from this repository. The table shows what to run and what to expect. The retraining results and both test counts were last re-checked on 30 November 2026.

| To reproduce | Run (from the folder shown) | Expected result |
|---|---|---|
| The scoring service works | `ml-service`: start it, then open `/health` | `status: ok` |
| The trained model's results | `ml-service`: `python src/generate_data.py` then `python src/train.py` | Logistic Regression selected, threshold 0.26, test AUC-ROC 0.7458, Brier score 0.1313, accuracy 0.7747 |
| Tier cut-offs and default rate per tier | `ml-service`: `python tools/tier_evidence.py` | Default rate rises from Tier 1 (4.9%) to Tier 3 (33.8%) |
| AUC confidence interval, Gini, KS, PSI | `ml-service`: `python tools/scorecard_metrics.py` | Printed to the terminal |
| Scoring service tests | `ml-service`: `python -m pytest` | 69 passed |
| Backend tests | `laravel`: `php artisan test` | 51 passed |
| The whole flow end to end | [Try it with a statement](#try-it-with-a-statement) | A score, a tier and reasons in the app |

What makes the results repeatable:

- **Fixed seeds.** Data generation and the train, validation and test split (3,500 / 750 / 750, stratified) use seed 42.
- **Pinned dependencies.** `ml-service/requirements.txt` and `laravel/composer.lock` fix the library versions. Use them, because a saved model may not load under a different scikit-learn or Python version. If loading fails, retrain with `python src/train.py`.
- **Saved models included.** The files in `ml-service/models` are the ones used in the report, so scoring works without training. Retraining overwrites them.
- **No private data.** There are no real statements in the repository. The synthetic statement generator provides test input.
- **Automated checks.** GitHub Actions runs both test suites on a clean machine for every push (the badge at the top).

## Run it from scratch

Use four terminals, one for each running part. Start from the repository root.

### 1. Scoring service (terminal 1)

```powershell
cd ml-service
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt

$env:SCORING_SERVICE_KEY = "choose-a-long-random-string"   # the backend must use the same value
$env:OPENBLAS_NUM_THREADS = "1"                            # avoids a memory error on some machines
python -m uvicorn src.api:app --host 127.0.0.1 --port 8000
```

Check it at http://127.0.0.1:8000/health (it should answer `status: ok`). Interactive documentation is at http://127.0.0.1:8000/docs.

The trained model files are already in `ml-service/models`, so nothing needs training. To retrain from scratch (optional, it overwrites the model files), see [Reproduce the model results](#reproduce-the-model-results).

### 2. Backend (terminal 2)

```powershell
cd laravel
composer install
copy .env.example .env
php artisan key:generate
```

Open `laravel\.env` and set:

| Setting | Value |
|---|---|
| `SCORING_SERVICE_KEY` | The same string you used in step 1 |
| `APP_URL` | `http://127.0.0.1:8001`. Links in emails are built from it. |
| `ADMIN_EMAIL` and `ADMIN_PASSWORD` | The administrator account you want to create |
| `DB_CONNECTION` | Leave as `sqlite`, or switch to the MySQL block and create an empty database first |

Then create the tables and the administrator, and start the server:

```powershell
php artisan migrate        # answer "yes" if it offers to create the SQLite file
php artisan db:seed --class=AdminSeeder
php artisan serve --port=8001
```

Emails (verification, password reset, lender set-password links) are written to `laravel\storage\logs\laravel.log` because `MAIL_MAILER=log`. Open that file to read any link the system "sends". To receive real test emails instead, put Mailtrap or SMTP details in the `MAIL_` settings.

API documentation: http://localhost:8001/docs/api

### 3. Create a lender account (once)

Lenders cannot register themselves. The administrator creates them.

**In the portal (easiest).** Start the portal (step 4), sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`, open **Lenders** and choose **Add lender**. The admin pages also let you suspend or reactivate a lender, manage roles under **Users**, and read the **Audit log**.

**Or through the API:**

```powershell
$login = Invoke-RestMethod -Method Post -Uri http://localhost:8001/api/login -ContentType "application/json" `
  -Body '{"email":"YOUR_ADMIN_EMAIL","password":"YOUR_ADMIN_PASSWORD"}'

Invoke-RestMethod -Method Post -Uri http://localhost:8001/api/admin/lenders `
  -Headers @{ Authorization = "Bearer $($login.access_token)"; Accept = "application/json" } `
  -ContentType "application/json" `
  -Body '{"name":"Demo SACCO","type":"sacco","licence_number":"DEMO-001","contact_name":"Demo Lender","contact_email":"lender@example.com"}'
```

`type` is one of `sacco`, `mfi` or `digital_lender`. The set-password link for the lender is written to `laravel\storage\logs\laravel.log`. It opens the lender portal (step 4), so start the portal first and then open the link.

### 4. Lender portal (terminal 3)

```powershell
cd mobile\mtaaworks_lender_portal
flutter pub get
flutter run -d chrome --web-port=5000
```

The port matters: the backend builds the links in lender emails and report QR codes from `PORTAL_URL`, which is `http://localhost:5000` by default. By default the portal talks to the backend at `http://127.0.0.1:8001/api`. To point it somewhere else, add `--dart-define=API_BASE_URL=https://your-server/api` to the command.

The same portal serves lenders and admins: after sign-in, an admin account opens the admin pages and a lender account opens the lender dashboard. Borrower accounts are refused and pointed to the mobile app.

### 5. Borrower app (terminal 4)

Start an Android emulator first, then:

```powershell
cd mobile
copy .env.example .env      # the file is required by the build; it can stay empty
flutter pub get
flutter run
```

By default the app reaches the backend at `http://10.0.2.2:8001/api`, which is how the Android emulator sees the computer's `localhost`. On a physical phone, `10.0.2.2` does not work. Give the app your computer's LAN address (the phone and the computer must be on the same Wi-Fi) with:

```powershell
flutter run --dart-define=API_BASE_URL=http://<your-computer's-LAN-IP>:8001/api
```

The same `--dart-define=API_BASE_URL=...` option is used to point the app at any other backend, including the pilot server. No source file needs editing.

## Try it with a statement

Real M-Pesa statements contain personal data and are not in the repository. A synthetic statement generator is included. It makes a password-protected PDF of about six months of transactions with no real data:

```powershell
cd ml-service
venv\Scripts\Activate.ps1
python tools\make_synthetic_statement.py demo_statement.pdf 123456 2026-01-01 6 7
```

The arguments are the output file, the PDF password, the start date, the number of months and a random seed. Then, in the borrower app:

1. Register (the verification email is in `laravel\storage\logs\laravel.log`) and sign in.
2. Give consent when asked.
3. Choose **Score a statement**, select `demo_statement.pdf` and enter the password `123456`.
4. Read the score, tier and reasons. Try **Score history**, **Who viewed**, and **Credit report (PDF)**.
5. As the lender (portal), sign in, send an access request for the borrower's score, and approve it in the app; the lender can then open the score. Use **Verify report** in the portal with the code on the PDF report.

If `REQUIRE_PHONE_VERIFICATION=true` in `laravel\.env`, the borrower must verify their phone first (Profile → **Verify phone number**). With Africa's Talking in sandbox mode the code appears in the Africa's Talking simulator, not on a real phone, so leave the setting `false` when other people test the system.

A statement needs at least three full calendar months with no missing month in between, and it must be a PDF of up to 25 MB. The synthetic statement has no customer name, so the name check is skipped for it; on a real statement the name and phone number must match the signed-in borrower.

## Run the tests

Scoring service (69 tests, about 100 seconds). The test tools are in a separate file, so install both:

```powershell
cd ml-service
venv\Scripts\Activate.ps1
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest
```

Backend (51 tests, about 1 minute):

```powershell
cd laravel
composer install
New-Item mtaaworks_test -ItemType File   # empty SQLite file the tests use; it is not stored in the repository
php artisan test
```

The same two suites run automatically on GitHub for every push (see the badge at the top). The admin pages, the phone-verification rule and the set-password option for Google sign-ups have no automated tests yet; they were tested by hand through the portal and the app.

## Reproduce the model results

From `ml-service`, with the virtual environment active and the pinned requirements installed:

```powershell
python src\generate_data.py   # writes data\synthetic_training_data.csv (seed 42)
python src\train.py           # trains, evaluates and overwrites the files in models\
python tools\tier_evidence.py     # tier cut-offs, default rate per tier, calibration
python tools\scorecard_metrics.py # AUC with confidence interval, Gini, KS, PSI
```

`train.py` prints, in order: the split sizes (3,500 / 750 / 750); the best settings and validation F1 for each model; the selected model; a comparison of the fitted coefficients with the true ones used to generate the data; a 5-fold stability check; the decision threshold chosen on the validation set; and the test-set results (accuracy, AUC-ROC, Brier score, confusion matrix, per-tier default rates). It saves `credit_model.pkl`, `lr_pipeline.pkl` and `model_meta.json` in `models\` and some figures in `figures\`. Run `git checkout -- models` afterwards if you want the committed model files back.

Expected values:

| Step | Result |
|---|---|
| Validation F1 | Logistic Regression 0.4036, Random Forest 0.3594, Gradient Boosting 0.3524, so Logistic Regression is selected |
| 5-fold stability check (F1) | 0.409 ± 0.023 |
| Threshold | 0.26 (validation F1 at this threshold 0.441) |
| Coefficients | The fitted signs match the true ones, and the order of importance is the same: loan repayment regularity is the strongest, then bill payment consistency |

Results on the 750-record test set:

| Measure | Result | Plain meaning |
|---|---|---|
| AUC-ROC | 0.7458 | A defaulter is ranked riskier than a non-defaulter about 3 times in 4 |
| Gini | 0.49 | 2 × AUC − 1 |
| Brier score | 0.1313 | Average squared error of the probabilities (lower is better) |
| Accuracy | 77.5% (0.7747) | 581 of 750 correct |
| Default-class precision / recall / F1 | 0.39 / 0.41 / 0.40 | The model finds some, not most, defaulters |
| Confusion matrix | 525 correct clears, 89 false alarms, 80 missed defaulters, 56 caught | |

These numbers are modest on purpose: they come from synthetic data with random labels, so they show that the pipeline works and has some signal. They are not a claim about real-world accuracy. Real, consented repayment data and independent validation are needed before the scores are used for lending decisions.

## Pilot deployment and test builds

A pilot ran on a small home server (Linux Mint 22.3) so that other people could try the system. It is for testing only and may be offline.

| Part | How it ran on the pilot |
|---|---|
| Scoring service | Python 3.12, a systemd service named `mtaaworks-scoring`, listening only on `127.0.0.1:8000`. Its settings (including `SCORING_SERVICE_KEY`) are in `/etc/mtaaworks-scoring.env`, outside the repository. |
| Backend | PHP 8.4 (PHP-FPM) behind nginx. `APP_ENV=production`, `APP_DEBUG=false`. |
| Database | MariaDB 10.11 (`DB_CONNECTION=mysql`) |
| Web server | nginx, site `mtaaworks`, listening on `127.0.0.1:8090`. It serves the built lender portal from `/var/www/mtaaworks-portal` at `/`, and sends `/api` and `/up` (Laravel's health check) to the Laravel `public` folder through PHP-FPM. Uploads up to 30 MB are allowed (the app accepts statements up to 25 MB). |
| Public address | https://kyalospc.tail56bcf2.ts.net, published over HTTPS with Tailscale Funnel, which forwards to nginx on `127.0.0.1:8090` |
| Email | Gmail SMTP (`smtp.gmail.com`, port 587) |
| Phone verification | Off (`REQUIRE_PHONE_VERIFICATION=false`), because SMS was in sandbox mode |

Request path on the pilot: internet → Tailscale Funnel → nginx (port 8090) → portal files, or PHP-FPM for `/api`; the backend calls the scoring service on `127.0.0.1:8000`.

Quick health checks on the server:

```bash
systemctl is-active mtaaworks-scoring nginx php8.4-fpm mariadb
curl http://127.0.0.1:8000/health                      # scoring service
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8090/up      # Laravel health check, expect 200
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8090/api/login   # expect 405 (the route exists but needs POST)
tailscale funnel status
curl -s -o /dev/null -w "%{http_code}\n" https://kyalospc.tail56bcf2.ts.net/   # public address, expect 200
```

**Updating the pilot after a change.** Run these on the server from `~/MtaaWorks`:

```bash
git pull origin main

# Backend changed (or .env changed)
cd laravel
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache && php artisan route:cache
sudo systemctl restart php8.4-fpm
cd ..

# Scoring service or model changed
sudo systemctl restart mtaaworks-scoring
```

If a setting in `laravel/.env` seems to be ignored, run `php artisan config:clear` and `php artisan cache:clear`, then `php artisan config:cache` again.

**Updating the portal.** The portal is built on the development machine, not on the server (see "Portal for your own server" below). Copy the contents of `build\web` to the server (for example with `scp`) into `~/portal-web`, then publish it:

```bash
cp -r ~/portal-web/* /var/www/mtaaworks-portal/
```

nginx is set not to cache `index.html` and the Flutter start-up files, so users get the new version on their next visit.

**Android app.** The pilot APK is attached to the GitHub release `v1.0-pilot`. To build your own:

```powershell
cd mobile
flutter build apk --release --dart-define=API_BASE_URL=https://your-server/api
```

**iOS app.** There is no Mac in the project, so an unsigned app is built on GitHub: open the **Actions** tab, choose **ios-ipa-build**, and run the workflow. It needs a repository secret named `GOOGLE_CLIENT_ID` and a changed `API_BASE_URL` in `.github/workflows/ios-ipa.yml` if you use your own server. Download the `MtaaWorks-ipa` artifact and install it on an iPhone with Sideloadly from Windows. Apps installed this way with a free Apple ID stop opening after about 7 days and must be installed again.

**Portal for your own server:**

```powershell
cd mobile\mtaaworks_lender_portal
flutter build web --release --dart-define=API_BASE_URL=https://your-server/api
```

**HTTPS on your own machine (optional).** The local setup runs over HTTP on `localhost`. To test encryption in transit without a server, use a temporary tunnel:

```powershell
cloudflared tunnel --url http://localhost:8001
```

Then run the app with `--dart-define=API_BASE_URL=https://<printed-address>.trycloudflare.com/api`, and keep `APP_DEBUG=false` in `laravel\.env`.

## Settings reference

| Where | Setting | Purpose |
|---|---|---|
| Scoring service (environment) | `SCORING_SERVICE_KEY` | Shared secret. Without it the service refuses every scoring request. |
| Scoring service (environment) | `STATEMENT_PARSER` | `auto` (default), `fast` or `reliable` |
| Scoring service (environment) | `STATEMENT_IDENTITY_CHECK` | Set to `off` to skip the name and phone check |
| `laravel\.env` | `SCORING_SERVICE_URL`, `SCORING_SERVICE_KEY` | Where the scoring service is and its shared secret |
| `laravel\.env` | `APP_URL` | The backend's own address; links in emails (such as email verification) are built from it |
| `laravel\.env` | `PORTAL_URL` | Where the lender portal runs (default `http://localhost:5000`) |
| `laravel\.env` | `REQUIRE_PHONE_VERIFICATION` | `true` refuses scoring until the borrower's phone is verified. The code default is `false`, but `.env.example` sets `true`. Run `php artisan config:clear` after changing it. |
| `laravel\.env` | `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Used by `AdminSeeder` |
| `laravel\.env` | `GOOGLE_CLIENT_ID` | Optional, for Google sign-in |
| `laravel\.env` | `AT_USERNAME`, `AT_API_KEY`, `AT_SANDBOX`, `AT_SENDER_ID` | Optional, SMS for phone verification (Africa's Talking) |
| `mobile\.env` | `GOOGLE_CLIENT_ID` | Optional, for Google sign-in |
| Flutter build or run option | `--dart-define=API_BASE_URL=...` | Backend address for the borrower app and the portal |

Do not commit `.env` files. Only the `.env.example` files are stored in the repository. Never reuse the example `SCORING_SERVICE_KEY`, and change it if it has been shown anywhere public.

## Troubleshooting

| Problem | Fix |
|---|---|
| The scoring service stops with a memory allocation (OpenBLAS) error | Set `$env:OPENBLAS_NUM_THREADS = "1"` before starting it, and close other memory-heavy programs |
| The saved model fails to load (a pickle or version error) | Install the pinned `requirements.txt` in a fresh virtual environment, or retrain with `python src/train.py` |
| `pytest` says a module is missing | Run `pip install -r requirements.txt -r requirements-dev.txt` |
| `composer install` says the lock file is not compatible | PHP is older than 8.4. Install PHP 8.4 or newer. |
| Scoring returns "The scoring service is unavailable" | The scoring service is not running, or `SCORING_SERVICE_KEY` differs between the two |
| `php artisan test` says the database file does not exist | Create the empty file: `New-Item laravel\mtaaworks_test -ItemType File` |
| `flutter run` cannot find `.env` | Copy `mobile\.env.example` to `mobile\.env` |
| The borrower app shows "route could not be found" | The `API_BASE_URL` you passed is missing `/api` at the end |
| The borrower app cannot reach the backend on a phone | `10.0.2.2` only works in the emulator. Run with `--dart-define=API_BASE_URL=http://<LAN-IP>:8001/api` |
| A lender's set-password link does not open | The portal must be running on port 5000 (or `PORTAL_URL` changed to match) |
| An email verification link points to `10.0.2.2` and does not open | Set `APP_URL=http://127.0.0.1:8001` in `laravel\.env`, run `php artisan config:clear`, and request a new link. Old emails keep the old link. |
| `php artisan serve` says port 8000 or 8001 is forbidden | Windows sometimes reserves ports. Use another port (for example `--port=8002` for the scoring service) and update `SCORING_SERVICE_URL` in `laravel\.env` to match. |
| A lender cannot sign in: "This lender account is suspended" | An admin suspended the lender. Reactivate it in the portal under **Lenders**. |
| The admin account cannot sign in to the portal | Run `php artisan db:seed --class=AdminSeeder` after setting `ADMIN_EMAIL` and `ADMIN_PASSWORD`, then run `php artisan migrate` if the `audit_logs` table is missing. |
| The iOS app stopped opening | A free-Apple-ID install lasts about 7 days. Install the app again with Sideloadly. |

## Repository notes

- Commit `7738aa0` removed many files by mistake and the next commit restored them, so the history shows both.
- `ml-service/models` holds the trained models used in the report (`model_meta.json` records the model version, threshold and tier cut-offs). `ml-service/data` is empty until you generate data.
