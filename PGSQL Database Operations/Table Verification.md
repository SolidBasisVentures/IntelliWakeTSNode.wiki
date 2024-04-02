#### TableExists

The `TableExists` function verifies the existence of a specified table within a PostgreSQL database, optionally within a specific schema. It queries the database's information schema to check for the table's presence, returning a boolean indicating whether the table exists.

**Usage:**
```
TableExists(dbConnection, table, schema);
```

**Example without `schema`:** 
This checks for the existence of the `users` table in the default schema which is public.
```
TableExists(dbConnection, 'users')
	.then(exists => console.log("'users' table exists:", exists))
	.catch(err => console.log(err));
```

**Example with `schema`:** 
This checks for the existence of the `orders` table within the `public` schema.

```
TableExists(dbConnection, 'orders', 'public')
	.then(exists => console.log("'orders' table in 'public' schema exists:", exists))
	.catch(err => console.log(err));
```


#### TableColumnExists

The `TableColumnExists` function is designed to ascertain the existence of a specific column within a designated table in a PostgreSQL database. It performs a precise check against the database's information schema for the column's presence, offering a boolean result that confirms whether the targeted column exists.

**Usage:**
```
TableColumnExists(dbConnection, table, column, schema);
```

**Example without `schema`:** 
Checks for the presence of the `email` column in the `users` table of the default schema which is `public`.
```
TableColumnExists(dbConnection, 'users', 'email')
    .then(exists => console.log("'email' column in 'users' table exists:", exists))
    .catch(err => console.log(err));
```

**Example with `schema`:** 
Verifies whether the `price` column exists in the `products` table within the `sales` schema.
```
TableColumnExists(dbConnection, 'products', 'price', 'sales')
    .then(exists => console.log("'price' column in 'sales.products' table exists:", exists))
    .catch(err => console.log(err));
```


#### TablesArray Method

The `TablesArray` method retrieves the names of all tables within a specified database schema, providing a straightforward way to programmatically access and enumerate table names using a database connection.

**Usage:**
```
await TablesArray(dbConnection, schema);
```

**Example with `schema`:** 
Demonstrates retrieving the names of tables from the `public` schema.
```
const tables = TablesArray(dbConnection, 'public');
console.log(tables);  
// Example output: [ 'table1', 'table2', 'table3']
```

**Example without `schema`:** 
Shows how to obtain table names from the default schema which is `public`.
```
const tables = await TablesArray(dbConnection);
console.log(tables);  
// Example output: [ 'table4', 'table5', 'table6']
```
