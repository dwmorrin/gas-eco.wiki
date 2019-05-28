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
- notes {string} - initialized as an empty string, comma separated notes are written into this as they are added by the user
- missing {boolean} - initialized as false, it is set to true if the item is marked missing in the item modal window
## Life Cycle
### Server &#8594; Client
see `Sheets.js` `getAllItemsGas_`
returns `Item[]` to client