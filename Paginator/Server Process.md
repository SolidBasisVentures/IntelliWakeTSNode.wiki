Before proceeding, make sure you understand how the [[Client Request]] works.

The server process accepts the `IPaginatorRequest` object, then counts all rows that match the criteria(s) provided (search, active, filterValues), then retrieves all the records applicable to the page specified, and returns an `IPaginatorResponse`.

One of the key features our process supports is handling the case where a user specifies a page beyond what is available.  So, if they request page 10, but there are only 5 pages, the results of this process will recompute for page 5 and send the appropriate results back to the client, along with an updated page number so the client can become aware of the change.

The `IPaginatorResponse` meets the following interface type:
```
interface IPaginatorResponse<T = Record<string, any>> {  
    page: number  
    pageCount: number  
    rowCount: number  
    countPerPage: number  
    currentOffset: number  
    rows: T[]  
}
```

## Generics
The following generics allow your application to provide some context about your data structures to ensure type safety:

- **T** - This is the type of the row being returned.  Example: `{id: number, name: string, customer_id: number}` Note: this should match the &lt;SORT&gt; generic in the `IPaginatorRequest` interface
