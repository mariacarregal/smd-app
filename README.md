# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

The API, a PostgreSQL database and the web page, each in a container:

1. Copy `.env.example` to `.env` and choose your own password in it
   (`.env` is never committed):

       cp .env.example .env

2. Start everything:

       docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000/api
   (its documentation at http://localhost:8000/docs).

4. The database starts empty. Load the CSV file into it from your laptop, with the
   password of your `.env`:

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import data/transactions.csv

The data is kept in the Docker volume `pgdata`, so it survives `docker compose down`
(`docker compose down -v` deletes it).

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

mariacarregal