To configure entity you can use attributes or fluent configurator.

In most cases I try using a existing attributes used by Entity Framework.

#### Adding entity to Ilaro.Admin
```C#
Entity<Customer>.Add();
```

***

#### SQL table name
By default table name is a plural name of entity.

> Customer => Customers

> Product => Products
 
In both cases schema is optional and if not set it uses default db schema.

_Attribute:_
```C#
[Table("Customers", Schema = "dbo")]
public class Customer
```
_Fluent:_
```C#
Entity<Customer>.Add().SetTableName("Customers", "dbo");
```

***

#### Columns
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

***

#### Search properties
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

***

#### Properties group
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
	.AddPropertiesGroup("Contact section", true, c => c.ContactName, c => c.ContactTitle);
```

***

#### Display name of entity record
On create or edit form we want to see a list of foreign records, or on delete page we want to see what we could delete if we perform action. Off course we want to display a nice name for each record and to do tha we have a few options. Options are described from highest priority to lowest priority.

1. Display format.

 Set a display using a property name. You cannot do any operation on properties.

 _Attribute:_
 ```C#
 [RecordDisplay("{CompanyName} Id #{CustomerID}")]
 public class Customer
 ```
 _Fluent:_
 ```C#
 Entity<Customer>.Add().SetDisplayFormat("{CompanyName} Id #{CustomerID}");
 ```
 Sample result:
 > Around the Horn Id #AROUT

 > Berglunds snabbköp Id #BERGS

 > Bottom-Dollar Markets Id #BOTTM
2. ToString() method.

 In entity class just write a ToString() method. You can do anything you like with properties.

 ```C#
 public class Customer
 {
      public string CustomerID { get; set; }

      public string CompanyName { get; set; }

      public override string ToString()
      {
            return CompanyName.Take(5) + " Id #" + CustomerID;
      }
 }
 ```
 Sample result:
 > Aroun Id #AROUT

 > Bergl Id #BERGS

 > Botto Id #BOTTM
2. Automatic.
 Ilaro.Admin try automatic determine which property value display.

 Ilaro.Admin search for property contains words (in that order): "Name", "Title", "Description", "Value".

 If not found any value of primary will be displayed.

***

#### Primary key
_Attribute:_
 
To set a primary key for entity you need add a attribute to property not to entity.
```C#
public class Customer
{
      [Key]
      public string CustomerId { get; set; }
}
```
_Fluent:_
```C#
Entity<Customer>.SetKey(c => c.CustomerId);
```

***

#### Entity name
It used to display a friendly name of entity.

If not set Ilaro.Admin try determine singular and plural name.

_Attribute:_
```C#
[Verbose(Singular = "Customer", Plural = "Customers")]
public class Customer
```
_Fluent:_
```C#
Entity<Customer>.Add().SetDisplayName("Customer", "Customers");
```

***

#### Validation
Validation of data can only be done using [Data Annotations](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations) on attributes of the Model. It relies on the native ASP.NET MVC implementation of Model validation.