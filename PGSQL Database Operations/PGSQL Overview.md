SQL offers deep complexity and flexibility, sometimes more than needed, while ORMs simplify but restrict direct access to these features, limiting control. Our PGSQL utilities strike a balance, simplifying queries with template literals for ease and allowing direct SQL for precision. This approach saves developers time and energy, ensuring swift development without sacrificing detail or control.
Although not the primary aim of our library, we've included table verification functions to bolster database integrity, enhancing the toolkit's overall utility.

Features that are supported with these database utilities include:
- PostgreSQL Parameter Handling: Simplifies the coordination of SQL placeholders and parameters.
- Execute Functionality:  Allows for the direct execution of SQL queries with parameters, ensuring a flexible yet secure way to manage custom database operations.
- Data Fetching: Robust functions for retrieving data from the database, with features supporting queries with parameters. This ensures secure and flexible data fetching, accommodating a broad range of SQL operations, and allowing precise control over the data retrieved.
- Auto-Increment Column Reset: Includes functions to reset the values in auto-incrementing columns. Useful for reordering records and managing legacy data, maintaining the continuity, and consistency of unique identifiers in your tables.
- Alert Management: Provides specialized routines designed for efficient handling of database alerts.
- Other Features: Functions like 'TableExists' and 'TableColumnExists' check for the existence of specific tables or columns in the database.

Note that there are modules from the [IntelliWakeTSFoundation](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/wiki) library needed to make this work.  The reason it is split between two libraries is that this library is primarily meant to be used on a back-end node server (to integrate with SQL databases), while the Foundation library provides utilities that work on both the front and backend.


## PGParams
PGParams offers a straightforward approach to managing PostgreSQL query parameters, removing the need to manually track their order and values. This tool simplifies dynamic SQL execution, enhancing security and reducing potential errors.

[[PGParams]]

## Fetch & Execute Functionality
This toolkit simplifies database interactions, blending custom SQL execution with templated data fetching. Execute lets you run bespoke SQL queries, ensuring precise control over database operations. Meanwhile, our fetching functions streamline common queries, reducing the need to manually craft SQL.

[[Fetch & Execute Functionality]]

## Auto-Increment Management
This toolkit feature is designed to reset auto-increment sequences in PostgreSQL databases, ensuring that new records are assigned IDs correctly following deletions or modifications.

[[Auto-Increment Management]]

## Alert Management
This toolkit offers the ability to manage time thresholds for tasks.

[[Alert Management]]

## Table verification
This toolkit offers the ability to verify the existence of tables.

[[Table Verification]]