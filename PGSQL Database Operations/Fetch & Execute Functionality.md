
**Note to Developers:** This documentation frequently references and utilizes `PGParams` for handling dynamic SQL query parameters efficiently. For a comprehensive understanding of `PGParams` and its importance in constructing parameterized queries, please refer to our dedicated [[PGParams]]. Understanding `PGParams` will enhance your ability to implement the examples and concepts discussed here effectively.

## Execute
The `execute` method is designed to run plain SQL queries directly, offering you the flexibility to interact with your database with custom SQL commands. This method requires a database connection and the SQL query as essential parameters. Optionally, you can also pass a `values` parameter to safely inject data into your query, which is particularly useful for preventing SQL injection and for queries that need to be dynamic.

**Parameters:**
- `connection` (`TConnection`): An object holding the database connection details, ensuring a secure and stable connection for executing the SQL query.
- `sql` (`string`): The SQL query string to be executed. This query should be crafted to return only the necessary data, ideally limited to the columns of interest.
- `values` (`any`, optional): An optional array of values to be used in the SQL query, allowing for parameterized queries that prevent SQL injection and ensure the security of database operations.

**Returns:**
- `Promise<T | null>`: A promise that resolves to the first row fetched by the executed query, typed according to the generic parameter `T`. If the query does not return any rows, or if the selected row does not contain any values, the promise resolves to `null`.

**Usage:**
```
Execute(dbconnection, sql, [values]);
```

**Example without `values`:**
Here, we use `Execute` to update all users' status to 'active' without needing dynamic inputs. It's a simple, direct command affecting the entire `users` table.
```
Execute(dbConnection, "UPDATE users SET status = active");
```

**Example with `values`:**
This example demonstrates updating a user's name using `PGParams` for safe, dynamic inputs. `PGParams` helps prevent SQL injection by securely handling variable data, ideal for customizing SQL queries.
```
const params = new PGParams();

Execute(dbConnection, `UPDATE users SET name = ${params.add('John')} WHERE id = ${params.add(1)}`, params.values);
```


## Fetch Functions
#### FetchOne
The primary purpose of `FetchOne` is to streamline the process of fetching individual rows without the overhead of handling multiple results, making your code cleaner and more efficient. It abstracts the complexity of database queries, offering a straightforward promise-based interface that returns either the specific row you're looking for or null if no such row exists.

**Type Parameters:**
- `<T extends QueryResultRow>`: A generic type that must extend `QueryResultRow`. This constraint ensures that `T` will have a structure representing a row from your query result, allowing for type-safe usage of the returned data.

**Parameters:**
- `connection` (`TConnection`): The database connection through which the query will be executed. This parameter must be an object that conforms to the `TConnection` type, ensuring it has the necessary properties and methods to manage the communication with the database.
- `sql` (`string`): The SQL query string to be executed. This should be a valid SQL statement, optionally containing placeholders for parameterized queries to prevent SQL injection and enhance security.
- `values` (`any`, optional): An optional array or object representing the values to be used in the SQL query's placeholders. Providing this parameter helps in constructing dynamic queries safely and efficiently.

**Returns:**
- `Promise<T | null>`: Returns a promise that resolves to the first row of the result set as an object of type `T`, or `null` if no rows are returned by the query. This allows for straightforward handling of the query result in an asynchronous manner, integrating seamlessly with modern JavaScript practices.

**Usage:**
```
FetchOne(dbconnection, sql, [values]);
```

**Example without `values`:**
Here, the function fetches the first user in the `users` table without requiring any specific parameters. It's an example of how `FetchOne` can be used even when the query doesn't involve dynamic values.
```
FetchOne(dbConnection, "SELECT * FROM users LIMIT 1")
	.then(user => console.log("First user: ", user)) 
	.catch(err => console.log(err));
```

**Example with `values`:**
This example demonstrates fetching a single user of a specific age from the `users` table. The `values` parameter is used to safely inject the age into the query, avoiding SQL injection risks.
```
const params = new PGParams();

FetchOne(dbConnection, `SELECT * FROM users WHERE age = ${params.add(30)} LIMIT 1`, params.values) 
	.then(user => console.log("User of age 30:", user)) 
	.catch(err => console.log(err));
```


#### FetchOneValue

The `FetchOneValue` function is a streamlined tool designed to retrieve a single value from the first row of a result set returned by executing a specific SQL query against a database. Ideal for situations where only a single piece of data is needed, this function simplifies access to individual column values, making it highly efficient for fetching data like a user's name, age, or any other singular attribute from a database table. By handling the execution details and directly returning the first value found (or `null` if no data is available), `FetchOneValue` enhances code clarity and reduces boilerplate, focusing on the essence of data retrieval operations.

**Parameters:**
- `connection` (`TConnection`): An object holding the database connection details, ensuring a secure and stable connection for executing the SQL query.
- `sql` (`string`): The SQL query string to be executed. This query should be crafted to return only the necessary data, ideally limited to the columns of interest.
- `values` (`any`, optional): An optional array of values to be used in the SQL query, allowing for parameterized queries that prevent SQL injection and ensure the security of database operations.

**Returns:**
- `Promise<T | null>`: A promise that resolves to the first value fetched by the executed query, typed according to the generic parameter `T`. If the query does not return any rows, or if the selected row does not contain any values, the promise resolves to `null`.

**Usage:**
```
FetchOneValue(dbConnection, sql, [values]);
```

**Example without `values`:**
Fetches the age of the first user in the `users` table. This query does not use dynamic parameters.
```
FetchOneValue(dbConnection, "SELECT age FROM users LIMIT 1");
```

**Example with `values`:**
Retrieves the name of a user by ID using `PGParams` for easy parameter insertion, demonstrating dynamic query execution.
```
const params = new PGParams();

FetchOneValue(dbConnection, `SELECT name FROM users WHERE id = ${params.add(5)}`, params.values);
```


#### FetchMany

`FetchMany` executes a SQL query to fetch multiple rows from a database, returning them as an array. Ideal for queries expecting several records, it simplifies bulk data retrieval with a promise-based interface.

**Usage:**
```
FetchMany(dbConnection, sql, [values]);
```

**Example without `values`:**
Fetches all users from the `users` table.
```
FetchMany(dbConnection, 'SELECT * FROM users)
	.then(users => console.log("All users:", users));
```

**Example without `values`:**
Uses parameters to fetch users older than 30.
```
const params = new PGParams();

FetchMany(dbConnection, 'SELECT * FROM users WHERE age > ${params.add(30)}', params.values)
	.then(users => console.log("Users older than 30:", users));
```


#### FetchArray

`FetchArray` runs a SQL query and organizes the resulting data into an array, making it perfect for retrieving lists of specific data points from a database, such as names or IDs. This function simplifies the process of converting database rows into a straightforward array of values.

**Usage:**
```
FetchArray(dbConnection, sql, [values]);
```

**Example without `values`:**
Retrieves an array of usernames from the `users` table.
```
FetchArray(dbConnection, "SELECT username FROM users")
   .then(names => console.log("Usernames:", names));
```

**Example with `values`:**
Demonstrates how to fetch an array of names with a condition, showcasing parameterized query support.
```
const params = new PGParams();

FetchArray(dbConnection, `SELECT name FROM users WHERE age > ${params.add(30)}`, params.values)
	.then(names => console.log("Names of users older than 30:", names));
```


#### FetchExists

`FetchExists` checks for the existence of specific entities in the database using a "SELECT 1 FROM..." SQL query. It returns a boolean value, making it ideal for conditional checks within your application, such as verifying if a user or a table exists.

**Usage:**
```
FetchExists(dbConnection, sql, [values]);
```

**Example without `values`:**
Verifies the presence of any records in the 'users' table.
```
FetchExists(dbConnection, "SELECT 1 FROM users")
	.then(exists => console.log("The 'users' table has records:", exists));
```

**Example with `values`:** 
Determines whether a user with a specific username exists in the 'users' table.
```
const params = new PGParams();

const sqlUserExists = `SELECT 1 FROM users WHERE username = ${params.add('johndoe')`; 

FetchExists(dbConnection, sqlUserExists, params.values)
	.then(exists => console.log("User 'johndoe' exists:", exists));
```


## GetCountSQL
`GetCountSQL` is designed to execute a SQL query specifically aimed at counting records, using the "SELECT COUNT(*) ..." pattern. It simplifies the process of obtaining a count from a query, directly returning the count as a number. This function is particularly useful for determining the number of records that meet certain criteria, providing a straightforward, promise-based approach to handling count queries.

**Usage:**
```
GetCountSQL(dbConnection, sql, [values]);
```

**Example without `values`:** 
Calculates the total number of users in the 'users' table.
```
GetCountSQL(dbConnection, "SELECT COUNT(*) FROM users")
   .then(count => console.log("Number of users:", count));
```

**Example with `values`:** 
Determines how many users are older than 30.
```
const params = new PGParams();

const sqlWithParams = `SELECT COUNT(*) FROM users WHERE age > ${params.add(30)}`; 

GetCountSQL(dbConnection, sqlWithParams, params.values)
	.then(count => console.log("Number of users older than 30:", count));
```


