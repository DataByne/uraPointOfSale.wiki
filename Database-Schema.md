# DBDiagram.io
To create our database schema we are using [dbdiagram.io](https://dbdiagram.io/home). A quick and simple tutorial can be found [here](https://hackernoon.com/dbdiagram-io-a-database-diagram-designer-built-for-developers-and-analysts-975f310d4f13).

# Image

![Database schema](https://user-images.githubusercontent.com/4835175/67623664-f6badb80-f7f5-11e9-8dfa-319da0bb82eb.png)

# Code

```
table sales {
  sale_id bigint PK
  sale_date datetime
  total float
  employee int
  customer int
  items int
}
 
table employees {
  employee_id bigint PK
  name varchar
  age tinyint
  gender varchar
  hiring_date datetime
  phone_number varchar
  address varchar
  ssn char(9)
  email varchar
}

table clocks {
  employee_id bigint PK
  time_in datetime PK
  time_out datetime 
}

table customer {
  customer_id bigint PK
  email varchar
  name varchar
  age tinyint
  gender varchar
  address varchar
  phone_number varchar
}

table products {
  product_id bigint PK
  product varchar
  price float
  description varchar
  stock bigint
  last_refill datetime
  next_refill datetime
}

table subproducts {
  product_id bigint PK
  subproduct_id bigint PK
  price float
}

table combodeals {
  deal_id bigint PK
  name varchar
  start datetime
  end datetime
  active boolean
  deduction float
}

table combos {
  deal_id bigint PK
  product_id bigint PK
}

table categories {
  category_id bigint PK
  category_name varchar
}

table categoryitems {
  category_id bigint PK
  product_id bigint PK
}

table payment {
  payment_id bigint PK
  sale_id bigint
  debit_amount float
  cash_amount float
  gift_amount float
  total_payment float
}

Ref: "sales"."employee" < "employees"."employee_id"

Ref: "clocks"."employee_id" < "employees"."employee_id"

Ref: "sales"."customer" < "customer"."customer_id"

Ref: "combos"."deal_id" < "combodeals"."deal_id"

Ref: "combos"."product_id" < "products"."product_id"

Ref: "categoryitems"."category_id" < "categories"."category_id"

Ref: "categoryitems"."product_id" < "products"."product_id"

Ref: "payment"."sale_id" < "sales"."sale_id"

Ref: "subproducts"."product_id" < "products"."product_id"

Ref: "subproducts"."subproduct_id" < "products"."product_id"
```