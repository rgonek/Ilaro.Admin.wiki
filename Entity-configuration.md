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

 _Attribute:_
 ```C#
 [Table("Customers", Schema = "dbo")]
 public class Customer
 ```
 _Fluent:_
 ```C#
 Entity<Customer>.Add().SetTableName("Customers", "dbo");
 ```
3. Setting columns.

 By default is displaying all properties.

 _Attribute:_

 Columns attribute take a list of properties names.
 ```C#
 [Columns("CompanyName", "ContactName", ...)]
 public class Customer
 ```
 _Fluent:_
 ```C#
 Entity<Customer>.Add().SetColumns(c => c.CompanyName, c => c.ContactName, ...);
 ```
4. Setting search properties.

 By default search are executed on all string and numeric properties.

 _Attribute:_

 Columns attribute take a list of properties names.
 ```C#
 [Search("CompanyName", "ContactName", ...)]
 public class Customer
 ```
 _Fluent:_
 ```C#
 Entity<Customer>.Add().SetSearchProperties(c => c.CompanyName, c => c.ContactName, ...);
 ```
5. Setting properties group.

 Properties group are used in create or edit form. Properties are displaying in groups.
 By default properties groups are empty.

 _Attribute:_
 
 In this case we need attribute on Entity and on properties.

 In Groups attribute star after a group name means that a group by default is collapsed.
 ```C#
[Groups("Main section", "Contact section*")]
public class Customer
{
    [Display(GroupName = "Main section")]
    public string CompanyName { get; set; }

    [Display(GroupName = "Contact section")]
    public string ContactName { get; set; }

    [Display(GroupName = "Contact section")]
    public string ContactTitle { get; set; }
}
```
 _Fluent:_
 ```C#
Entity<Customer>.Add()
	.AddPropertiesGroup("Main section", c => c.CompanyName)
	.AddPropertiesGroup("Contact section", true, c => c.ContactName, c => c.ContactTitle)
 ```
6. Display name of entity record.
 On create or edit form we want to see a list of foreign records, or on delete page we want to see what we could delete if we perform action. Off course we want to display a nice name for each record and to do tha we have a few options. Options are described from highest priority to lowest priority.
 1. Display format.

   Set a display format. In format you can use a property name

   _Attribute:_
    ```C#
    [RecordDisplay("{ContactName} Id #{CustomerID}")]
    public class Customer
    ```
 2. ToString() method.
   In entity class just write a ToString() method
7. asdsa