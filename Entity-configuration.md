To configure entity you can you attributes or fluent configurator.

In most cases I try using a existing attributes used by Entity Framework.

1. Adding entity to Ilaro.Admin.

 ```C#
 Entity<Customer>.Add();
 ```
2. Setting SQL table name.

 By default table name is a plural name of entity.
 ```
 Customer => Customers
 Product => Products
 ```
 In both cases schema is optional and if not setted it use default db schema.

 Attribute:
 ```C#
 [Table("Customers", Schema = "dbo")]
 public class Customer
 ```
 Fluent:
 ```C#
 Entity<Customer>.Add().SetTableName("Customers", "dbo");
 ```
3. Setting columns.

 By default is displaying all properties.

 Attribute:

 Columns attribute take a list of properties names
 ```C#
 [Columns("CompanyName", "ContactName", ...)]
 public class Customer
 ```
 Fluent:
 ```C#
 Entity<Customer>.Add().SetColumns(c => c.CompanyName, c => c.ContactName, ...);
 ```