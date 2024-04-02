#### ResetIDs
The `ResetIDs` function resets the ID sequences of all tables in the connected PostgreSQL database. It adjusts the starting point of ID sequences for all tables with an `id` column.

**Usage:**
```
ResetIDs(dbConnection);
```

**Example:**
```
ResetIDs(dbConnection)
	.then(() => {  
	   console.log('ID sequences for all tables have been reset');  
	}).catch((error) => {  
	   console.log('An error occurred: ', error);  
});
```


#### TableResetIncrement
The `TableResetIncrement` function is crafted for precisely resetting the auto-increment counter of a specified column in a PostgreSQL table. It enables setting the sequence to either a specific value or to automatically adjust based on the highest current value in the column.

**Usage:**
```
TableResetIncrement(dbConnection, table, column, newStartValue);
```

**Example without `newStartValue`:**
Here the sequence is adjusted to continue from the largest existing value.
```
TableResetInrement(dbConnection, 'purchases', 'order_number')
	.then(() => console.log("'purchases.order_number' sequence adjusted to continue from the largest existing value."))
	.catch(err => console.log(err));`
```

**Example with `newStartValue`:**
Here the sequence is adjusted to continue from 500.
```
TableResetInrement(dbConnection, 'purchases', 'order_number', 500)
	.then(() => console.log("'purchases.order_number' sequence adjusted to continue from 500."))
	.catch(err => console.log(err));`
```