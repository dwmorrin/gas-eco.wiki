# Items
## Properties
- barcode {string}
- id {string}
- checkedOut {boolean}
- checkIn {string} - formatted date
- checkOut {string} - formatted date
- description {string} - concatenation of make, model, etc.
- quantity {integer}
- serialized {boolean}
## Life Cycle
### Server &#8594; Client
see `Sheets.js` `getAllItemsGas_`
returns `Item[]` to client