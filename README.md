# FoodBridge

FoodBridge is a web-based food donation and redistribution platform built with **Python, Flask, HTML, CSS, and TiDB Cloud**. It connects food donors with recipients, helping make surplus food easier to discover, request, approve, and collect.

The application provides separate experiences for donors and recipients, with workflows for publishing food donations, browsing available listings, managing requests, and tracking collections.

> **Project status:** This repository contains the Flask application and frontend templates. It expects a compatible MySQL database (such as TiDB Cloud) to be configured separately.

## Features

### User accounts
- User registration and login.
- Separate **Donor** and **Recipient** account roles.
- Password hashing using Werkzeug.
- Session-based login state and role-based route protection.
- Profile viewing and profile editing.

### Donor features
- Create food donation listings with food name, description, category, quantity, unit, preparation date, pickup deadline, and pickup location.
- Edit existing listings.
- Cancel donations.
- View active and past donations.
- Review incoming recipient requests.
- Approve or reject requests.
- Mark approved requests as collected.
- See a pending-request count in the navigation.

### Recipient features
- Browse available food listings.
- Search listings by keyword.
- Filter listings by country and city.
- View listing details and donor/pickup information.
- Request a quantity of food.
- Track active requests and view past requests.

### Request and collection workflow
- Listings track both their original quantity and currently available quantity.
- The application checks availability before accepting a request.
- Requested quantities are accounted for as requests are processed.
- Donors can approve or reject requests.
- Rejected or cancelled requests can release reserved quantity back to the listing when the listing is still eligible.
- Approved requests can be marked as collected, and collection records are updated.
- Listing, request, and collection statuses are used to represent the progress of a donation.

### Other application functionality
- Flash messages communicate successful actions and validation errors.
- A `/health` endpoint checks whether the application can connect to its configured database.
- Database connections use SSL configuration for TiDB Cloud connectivity.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, Jinja2 templates |
| Database | TiDB Cloud (MySQL-compatible) |
| Database driver | PyMySQL |
| Authentication | Flask sessions, Werkzeug password hashing |
| Configuration | python-dotenv, environment variables |
| Production server | Gunicorn |
| Hosting | Render |

## Application structure

```text
FoodBridge/
├── app.py                  # Flask application, routes, and application logic
├── requirements.txt        # Python dependencies
├── test_db.py              # Standalone database connectivity check
├── certs/
│   └── ca.pem              # CA certificate used for SSL database connections
├── static/
│   ├── style.css           # Application styles
│   └── foodbridge-favicon.png
└── templates/
    ├── base.html
    ├── index.html
    ├── register.html
    ├── login.html
    ├── donor_dashboard.html
    ├── recipient_dashboard.html
    ├── create_listing.html
    ├── edit_listing.html
    ├── listing_detail.html
    ├── donor_requests.html
    ├── my_requests.html
    ├── past_requests.html
    ├── past_donations.html
    ├── profile.html
    └── edit_profile.html
```

## How the application works

1. A user registers as either a donor or a recipient and logs in.
2. A donor creates a listing describing the surplus food and its quantity, preparation time, pickup deadline, and location.
3. A recipient browses or searches the available listings and opens a listing to review its details.
4. The recipient submits a request for the required quantity.
5. The donor reviews the incoming request and approves or rejects it.
6. Approved requests can be marked as collected after pickup.
7. Both sides can review relevant active and past donation/request information through their dashboards.

## Database

FoodBridge connects to a **TiDB Cloud** database through **PyMySQL**. TiDB is MySQL-compatible, allowing the application to use SQL queries through the PyMySQL driver.

The application code references these database tables:

| Table | Purpose in the application |
|---|---|
| `users` | User account, role, and profile information |
| `food_listings` | Food donation details, quantities, locations, deadlines, and listing status |
| `food_requests` | Recipient requests, requested quantities, and request status |
| `collections` | Collection records associated with approved requests |

**Database setup note:** The ZIP/repository source includes the application code but does not include a database schema or SQL migration file. Before running the application against a new database, create the required tables with columns compatible with the SQL statements in `app.py`. Do not assume that creating an empty TiDB database alone is sufficient.

## Run locally

### 1. Prerequisites

Install:

- Python 3.10 or later.
- Git.
- Access to a configured TiDB Cloud cluster (or another compatible MySQL database).
- The database CA certificate required by your database provider.

### 2. Clone the repository

```bash
git clone https://github.com/Faizann101/FoodBridge.git
cd FoodBridge
```

### 3. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

If dependency installation fails because of text encoding, save `requirements.txt` as UTF-8 and retry. The copy of the file supplied with the project archive is UTF-16 encoded.

### 5. Configure environment variables

Create a file named `.env` in the project root:

```env
FLASK_SECRET_KEY=replace-with-a-long-random-secret

DB_HOST=your-tidb-host
DB_PORT=4000
DB_USERNAME=your-tidb-username
DB_PASSWORD=your-tidb-password
DB_DATABASE=foodbridge
DB_SSL_CA=certs/ca.pem
```

Replace the example values with the connection details for your TiDB Cloud cluster. The variable names above match the ones read by `app.py`.

Make sure the CA certificate exists at the path configured in `DB_SSL_CA`. If your certificate is stored elsewhere, update the value accordingly.

**Important:** The database must already contain the tables and columns expected by the application. The repository does not currently provide a schema initialization script.

### 6. Start the application

```bash
flask --app app run --debug
```

Open the local address shown in the terminal (normally `http://127.0.0.1:5000`).

For a production-style local run, use:

```bash
gunicorn --workers 2 --bind 0.0.0.0:8000 app:app
```

### 7. Check database connectivity

Once the environment variables and database are configured, open:

```text
http://127.0.0.1:5000/health
```

A successful response reports `"status": "ok"` and the connected database name. A failed response indicates that the application could not connect to the configured database.

The repository also contains `test_db.py` as a separate database connection check. Note that this script currently reads `DB_NAME` and `DB_CA_PATH`, whereas `app.py` reads `DB_DATABASE` and `DB_SSL_CA`. Set the corresponding variables for the test script or update it to use the same names before relying on it.

## Deployment

The application has been deployed on **Render**, with **TiDB Cloud** used as its managed relational database.

For a Render deployment:

1. Push the project to a GitHub repository.
2. In Render, create a new **Web Service** and connect the repository.
3. Select the appropriate Python runtime.
4. Set the build command to:

   ```bash
   pip install -r requirements.txt
   ```

5. Set the start command to:

   ```bash
   gunicorn --workers 2 --bind 0.0.0.0:$PORT app:app
   ```

6. Add the environment variables used by `app.py` in the Render service's environment settings:
   - `FLASK_SECRET_KEY`
   - `DB_HOST`
   - `DB_PORT`
   - `DB_USERNAME`
   - `DB_PASSWORD`
   - `DB_DATABASE`
   - `DB_SSL_CA`

7. Ensure the database CA certificate is available to the deployed application at the configured path. If you use the repository's `certs/ca.pem`, confirm it is present in the deployed build.
8. Deploy the service and check the `/health` endpoint.

The database cluster must be reachable from the deployed service, and its network access settings must permit the connection.

## Security and configuration notes

- Do not commit `.env` files, database passwords, or private credentials.
- Use a strong, unique `FLASK_SECRET_KEY` in deployment; do not rely on the development fallback in `app.py`.
- Keep database SSL enabled and use the CA certificate supplied by the database provider.
- Restrict database access to the required application environment wherever possible.
- Review uploaded or user-submitted data and database permissions before using the application with real users or sensitive information.

## Repository

GitHub: [Faizann101/FoodBridge](https://github.com/Faizann101/FoodBridge)

---

FoodBridge demonstrates a full-stack workflow for food donation discovery and redistribution, combining role-based user experiences, listing management, request processing, collection tracking, relational database integration, and cloud deployment.
