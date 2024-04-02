`PGParams` is a class responsible for managing and substituting placeholders in PostgreSQL queries.


#### Properties

 **`lastPosition`: number**
Tracks the current position of the last parameter. This helps in automating the assignment of parameter positions in a SQL query.

 **`values`: any[]**
An array that stores the values of parameters to be used in a SQL query. These values are indexed according to the order they are added, aligning with their respective placeholders in the query.


#### Constructor
The constructor initializes a new instance of the `PGParams` class.
- Initializes `lastPosition` to `0`, indicating the start of parameter positioning.
- Initializes `values` as an empty array, ready to store SQL parameter values.  


#### `reset` Method
Essentially resets the properties `lastPosition` and `values` so that the same object can be used for many sql strings.
- Sets `lastPosition` to `0`
- Sets `values` to []

**Usage/Example:**
```
reset();
```


#### `add` Method

The `add` method in the PGParams class simplifies the process of preparing parameterized SQL queries. It appends a value to the internal `values` array and returns its placeholder, making query construction intuitive and error-free.

**Usage:**
```
params.add(value);
```

**Example:**
Demonstrates appending a value and utilizing the generated placeholder in a parameterized SQL query.
- `params.add(5)` returning the position of the value in the correct format: `$1 `
- `params.values` is equal to an array of the values that were input using `.add()`: `[5]`
```
const params = new PGParams(); 

// sql = `SELECT * FROM users WHERE id = $1`
const sql = `SELECT * FROM users WHERE id = ${params.add(5)}`;

// params.values = 5
FetchOne(dbConnection, sql, params.values) 
	.then(user => console.log("Fetched user:", user));
```


#### `addLike` Method

Adds a new LIKE value by prefix and suffixing the string with %'s, and returning the position of the value (like $1, $2, etc.) and appending the value to the 'values' array.


**Usage:**
```
params.addlike(value);
```

**Example:**
Demonstrates appending a value in the correct format and utilizing the generated placeholder in a parameterized SQL query.
- `params.addLike()` returning the position of the value in the correct format: `$1`
- `params.values` is equal to an array of the values that were input using `.addLike()`: `['%5%']`
```
const params = new PGParams(); 

// sql = `SELECT * FROM employee where name ILIKE $1`
const sql = `SELECT * FROM employee where name ILIKE ${params.addLike(5)}`;

// params.values = ['%5%']
FetchOne(dbConnection, sql, params.values) 
	.then(user => console.log("Fetched user:", user));
```



#### `addEqualNullable` Method

The `addEqualNullable` method dynamically constructs a conditional SQL string based on whether the value is null. For non-null values, it returns the condition in the format `<field> = <position>` and uses the `add()` method to add the value to the array `values`. For null values, it alters the condition to `<field> IS NULL`, making it incredibly useful for constructing queries with optional or nullable criteria.

**Usage:**
```
addEqualNullable(field, value);
```

**Example where `value` is `null`:**
- `params.addEqualNullable()` returning sql in the correct format: `salary IS NULL`
- `params.values` is equal to an array of the values that were input using `addEqualNullable()` : `[]`
```
const params = new PGParams(); 

// sql = `SELECT * FROM employee where salary IS NULL`
const sql = `SELECT * FROM employee where ${params.addEqualNullable('salary', null)}`;

// params.values = []
FetchMany(dbConnection, sql, params.values);
```

**Example where `value` is not `null`:**
- `params.addEqualNullable()` returning sql in the correct format: `salary = 50000`
- `params.values` is equal to an array of the values that were input using `addEqualNullable()` : `[50000]`
```
const params = new PGParams(); 

// sql = `SELECT * FROM employee where salary = 50000`
const sql = `SELECT * FROM employee where ${params.addEqualNullable('salary', 50000)}`;

// params.values = [50000]
FetchMany(dbConnection, sql, params.values);
```


#### `replaceSQLWithValues` Method

The `replaceSQLWithValues` method processes an SQL string, substituting placeholders (marked as `$<position>`) with actual values from the `values` array. This transformation facilitates dynamic SQL query construction, ensuring placeholders are accurately replaced by corresponding values, with string values appropriately quoted.

**Usage:**
```
replaceSQLWithValues(sql);
```

**Example:** 
Transforms an SQL query's placeholders into values
- Before: `"SELECT * FROM users WHERE name = $1 AND age = $2"`
- Assume `$1` is replaced with `'John'` and `$2` with `30`.
- After: `"SELECT * FROM users WHERE name = 'John' AND age = 30"`
```
const params = new PGParams();
params.add('John');
params.add(30);

const sql = params.replaceSQLWithValues("SELECT * FROM users WHERE name = $1 AND age = $2");
// Outputs: SELECT * FROM users WHERE name = 'John' AND age = 30
```