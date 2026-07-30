# Ticket Booking SQL Exercise

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL-336791.svg)](https://www.postgresql.org/docs/)

This repository is a small PostgreSQL learning exercise for a football ticket-booking domain. `query.sql` creates users, matches, and bookings tables, inserts sample rows, and demonstrates seven queries using filtering, pattern matching, joins, `COALESCE`, aggregation, and pagination.

It is an educational SQL script, not a production ticketing system. There is no application server, authentication, payment processing, seat inventory service, or deployment configuration.

## Features

- Relational tables for users, matches, and bookings
- Foreign keys with cascading deletes between bookings and parent records
- Check constraints for roles, ticket prices, match states, and payment states
- Sample football fixtures and booking records
- Query exercises covering filters, joins, null handling, averages, ordering, offset, and limit

## Tech Stack

- PostgreSQL
- SQL

## Setup and Usage

Install PostgreSQL and create an empty database, for example `ticket_booking`. Run the script with `psql`:

```bash
psql -d ticket_booking -f query.sql
```

The script creates its own tables and inserts its sample data. Use a disposable learning database because rerunning it will attempt to create the same tables and explicit IDs again.

The query blocks are labelled `Query1` through `Query7` in [query.sql](query.sql). The script now includes statement terminators so it can be executed as one learning exercise against a disposable database.

## Folder Structure

```text
ticket-booking-system/
├── query.sql    # Schema, sample data, and query exercises
└── README.md
```

## Deployment

Not applicable. This repository contains a local SQL exercise and no deployable service.

## Roadmap

- Add a clean repeatable reset script.
- Add seat-availability constraints and a unique booking rule where appropriate.
- Add explanatory comments or separate files for schema, seed data, and exercises.
- Add a small test dataset covering cancelled and refunded bookings.

## Known Issues

- The schema permits nullable `payment_status` and `seat_number`, which is useful for the exercise but not a complete booking model.
- Explicit IDs and sample rows make the script non-idempotent.
- The sample names, email addresses, and phone numbers are learning data only; replace them before using the script for any real dataset.

## Contributing

Keep changes focused on SQL clarity and learning value. Explain changes to constraints or query semantics in comments or in the pull request, and test the script against a disposable PostgreSQL database. Do not add real personal data or credentials.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

## Author

Maintained by [raskirayhan](https://github.com/raskirayhan).
