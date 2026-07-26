# FleetBook — Lab 3 (CST8917)

Vehicle booking system using Azure Service Bus, Logic Apps, and Functions.

## Components
- `function_app.py` — Azure Function that checks fleet availability and calculates pricing
- `client.html` — web app for submitting bookings and tracking results
- `test-function.http` — REST Client test cases

## Setup
1. Create Service Bus namespace (Standard tier) with queue `booking-queue` and topic `booking-results`
2. Add subscriptions `confirmed-sub` and `rejected-sub` with SQL filters on `sys.label`
3. Deploy the function: `func azure functionapp publish <app-name>`
4. Build the `process-booking` Logic App per the lab steps
5. Open `client.html`, enter your namespace and SAS primary key, submit bookings

## Local dev
- Python 3.11
- `py -3.11 -m venv .venv` then `.venv\Scripts\Activate.ps1`
- `pip install -r requirements.txt`
- Copy `local.settings.example.json` to `local.settings.json`

## Demo
https://youtu.be/AeV15Iv9aZc