# DBDiagram.io
To create our database schema we are using [dbdiagram.io](https://dbdiagram.io/home). A quick and simple tutorial can be found [here](https://hackernoon.com/dbdiagram-io-a-database-diagram-designer-built-for-developers-and-analysts-975f310d4f13).

# Code

 ```
table sales{
  sale_id bigint PK
  sale_date datetime
  total float
  employee int
  customer int
  items int
  }
  
table employees{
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

table clocks{
  employee bigint
  in datetime
  out datetime
}

table customer{
  customer_id bigint PK
  email varchar
  name varchar
  age tinyint
  gender varchar
  address varchar
  phone_number varchar
  
}

Ref: "sales"."employee" < "employees"."employee_id"

Ref: "clocks"."employee" < "employees"."employee_id"

Ref: "sales"."customer" < "customer"."customer_id"
```