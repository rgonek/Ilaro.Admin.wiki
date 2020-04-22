Like for entity, for property configuration you can use attributes or fluent configuration.

#### Configure property with fluent configuration
_Fluent:_
```C#
Entity<Customer>.Add()
        .ConfigureProperty(PropertyOf<Customer>.Configure(c => c.CompanyName))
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
PropertyOf<Customer>.Configure(c => c.CompanyName).SetColumnName("CompanyName");
```

***

#### On delete
_Attribute:_
```C#
[OnDelete(DeleteOption.SetNull)]
public ICollection<Order> Orders { get; set; }
```
_Fluent:_
```C#
PropertyOf<Customer>.Configure(c => c.Orders).OnDelete(DeleteOption.CascadeDelete)
```

***

#### Primary key
_Attribute:_
```C#
[Key]
public string CustomerId { get; set; }
```
_Fluent:_
```C#
PropertyOf<Customer>.Configure(c => c.CustomerId).IsKey()
```

***

#### Display name
_Attribute:_
```C#
[Display(Name = "Company")]
public string CompanyName { get; set; }
```
_Fluent:_
```C#
PropertyOf<Customer>.Configure(c => c.CompanyName).SetDisplayName("Company")
```

***

#### Templates
Templates are automatically determined based on property type.

But you can change template. You can create own custom template and pass their name to Ilaro.Admin.

You can also override existing partial view,
_Attribute:_
```C#
[Template(DisplayTemplate = Templates.Display.Html, EditorTemplate = Templates.Editor.Html)]
public string Address { get; set; }
```
_Fluent:_
```C#
PropertyOf<Customer>.Configure(c => c.CompanyName)
      .SetDisplayTemplate(Templates.Display.Html)
      .SetEditorTemplate(Templates.Editor.Html)
```

***

#### Image
_Attribute:_
```C#

```
_Fluent:_
```C#

```

***

#### Nullable and Required Properties
To make an attribute Nullable (not required), the underlying type has to be Nullable (notice the question mark after the type). 
Apparently, there's no way to make property Nullable using _Fluent_ configuration.
All properties that are not marked as Nullable are treated as Required in the View.

_Attribute:_
```C#
public DateTime? ArrivalDate { get; set; }
```