#### DB_MS_ALERT
`DB_MS_ALERT` is an environment variable that stores the around of time in millisecond that an action needs to take before it will trigger and alert.


#### IgnoreDBMSAlert
A constant string used to suppress alerts in select statements.

**Example:**
In this example, 'SomeTable' is selected without triggering any alert.
```
const statement = IgnoreDBMSAlert + " SELECT * FROM SomeTable";
```


#### SetDBMSAlert
Sets DB_MS_ALERT to the specified amount of milliseconds

**Usage:**
```
SETDBMSAlert(milliseconds);
```

**Example without `milliseconds`:**
Deletes [[#DB_MS_ALERT]]
```
SETDBMSAlert();
```

**Example with `milliseconds`:**
Sets [[#DB_MS_ALERT]] to `1000` milliseconds.
```
SETDBMSAlert(1000);
```

