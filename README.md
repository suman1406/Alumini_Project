# Alumni Directory

An academic database-management web prototype for maintaining alumni records and associated events, contact information, education and employment history.

## What is implemented

- EJS-rendered pages for viewing alumni and event records, with forms for adding, editing and removing records.
- Controller modules for alumni, events, contact information, education history and employment history.
- Express router and MySQL connection pool.

## Project layout

- `index.js`: Express application and EJS configuration.
- `routes/route.js`: route mapping and view rendering.
- `controllers/`: database operations for each entity.
- `db.js`: MySQL connection.
- `views/`: server-rendered pages.

## Local setup

Use a disposable local MySQL database and your own development credentials. Review `db.js` to configure the host, user, database and password; don't reuse credentials committed in historical source. The expected database schema is not versioned in this repository, so create the required tables from the controller queries before running the application.

```bash
npm install
node index.js
```

The server is configured for port 3000; start at `/home`.

## Status

Academic prototype, not production-ready. The source should be reviewed for data validation, route correctness, access control and safe credential configuration before deployment. No automated tests are configured. Setup was checked from source but not executed.
