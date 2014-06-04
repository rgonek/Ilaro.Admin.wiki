Like for entity, for property configuration you can use attributes or fluent configuration.

#### Configure property with fluent configuration
_Fluent:_
```C#
Entity<Customer>.Add()
        .ConfigureProperty(Property<Customer>.Configure(c => c.CompanyName))
```
And now you ready to configure a CompanyName property.

***

#### SQL column name
_Attribute:_
```C#
[Column("CompanyName")]
public string CompanyName { get; set; }
```
_Fluent:_
```C#
Entity<Customer>.Add()
        .ConfigureProperty(Property<Customer>.Configure(c => c.CompanyName).SetColumnName("CompanyName"))
```