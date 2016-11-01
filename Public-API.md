# Receipts Search

## verb: 
 POST
## API: 
 /api/latest/receipts/search
## Payload: 
 {'*[field_name]*': {'*value*': '[field value]', '*operation*': '[SQL comparison Operator]'}}

``````
payload Example: {'bill_date': {'value': '2011-01-27', 'operation': '>='}}
``````
## Permissible Fields:
``````
bill_number
bill_date
b17_debit
description
unit
customs_station
warehouse_details
eou_details
other_procurement_source
invoice_no
invoice_date
procurement_certificate
procurement_date
weight
quantity
value
duty
transport_registration
receipt_timestamp
balance_quantity
balance_value
``````
## Permissible Operations:
``````
>=
<=
=
<>
``````
## Return Code:
### 200 OK
* Either a list of receipts or a blank list is returned

### 404 Not Found
* No data found matching the query

### 401 Unauthorized
* No Token
* Invalid Access Token
* Expired Token

### 500 Internal Server Error
* Any other exception to be investigated by support

