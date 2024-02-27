# IntelliWakeTSNode
IntelliwakeTSNode, short for the IntelliWake TypeScript Node Library provides multiple helper functions for back-end Node servers that are not present in vanilla JavaScript.

This library is meant to be used on the server side.

## Paginator Calculations
Paginators are a key feature for web-based solutions, particularly for large sets of data.  Users want to be able to see the first page of items and then be able to page through the rest of the items, or filter the items and see the results, possibly also in pages.

For this type of action, see our section on [[Paginator Calculations]]

## Command-Line-Interface (CLI) functions
Simple promise-based keyboard single key input function:

```
const answer = await KeyboardKey('Are you doing OK (Y/N)?', ['Y', 'N'])
console.log('Answer', answer)
```
