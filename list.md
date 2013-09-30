List Fields
===========

If you want the user to specify an item from an arbitrary list of objects you can use the `[ExistsIn]` attribute against a model property of the type of the value property, e.g.:

```c#

public class MyObject
{
    public string Name { get; set; }
    public int Id { get; set; }
}

public class MyViewModel
{
    public MyViewModel() {
        ListValues = new List<MyObject>
        {
            new MyObject { Id = 1, Name = "First item" },
            new MyObject { Id = 2, Name = "Second item" },
        };
    }

    ...
    public List<MyObject> ListValues { get; set; }

    [ExistsIn("ListValues", "Id", "Name")]
    public int ListId { get; set; }

    [ExistsIn("ListValues", "Id", "Name")]
    public int? NullableListId { get; set; }
}
```

The `ExistsIn` attribute looks like this:

```c#
    /// <summary>
    /// Indicates that the attributed property value should exist within the list property referenced by the attribute.
    /// </summary>
    [AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
    public class ExistsInAttribute : ValidationAttribute, IMetadataAware
    {
        /// <summary>
        /// Instantiates an <see cref="ExistsInAttribute"/>.
        /// </summary>
        /// <param name="listProperty">The name of the property containing the list this property should reference.</param>
        /// <param name="valueProperty">The name of the property of the list items to use for the value</param>
        /// <param name="nameProperty">The name of the property of the list items to use for the name/label</param>
        /// <param name="enableValidation">Whether or not to enable server-side validation</param>
        public ExistsInAttribute(string listProperty, string valueProperty, string nameProperty, bool enableValidation = true) { ... }
    }
```

Default HTML
------------

### Non-nullable list id (drop-down with no empty option)

When using the Default Field Generator then the default HTML of the [Field Element](field-element) for a non-nullable list id will be:

```html
<select %validationAttrs% %htmlAttributes% id="%propertyName%" name="%propertyName%">
%foreach item x in Model.{ListProperty}%
    <option value="%x.{ValueProperty}%">%x.{NameProperty}%</option>
%endforeach%
</select>
```

If the list id is non-nullable then the field will be Required regardless of whether you specified the `[Required]` attribute.

So in the above example when outputting the Field Element HTML for the `ListId` property it would have (assuming you didn't specify any additional HTML attributes):

```html
<select data-val="true" data-val-number="The field List id must be a number." data-val-required="The List id field is required." id="ListId" name="ListId">
    <option value="1">First item</option>
    <option value="2">Second item</option>
</select>
```

### Nullable list id (drop-down with empty option)

When using the Default Field Generator then the default HTML of the [Field Element](field-element) for a nullable list id will be:

```html
<select %validationAttrs% %htmlAttributes% id="%propertyName%" name="%propertyName%">
    <option selected="selected" value="">%noneDescription%</option>
%foreach item x in Model.{ListProperty}%
    <option value="%x.{ValueProperty}%">%x.{NameProperty}%</option>
%endforeach%
</select>
```

So in the above example when outputting the Field Element HTML for the `ListId` property it would have (assuming you didn't specify any additional HTML attributes):

```html
<select data-val="true" data-val-number="The field List id must be a number." id="ListId" name="ListId">
    <option selected="selected" value=""></option>
    <option value="1">First item</option>
    <option value="2">Second item</option>
</select>
```

Configurability
---------------

### Display as list of radio buttons

You can force a list field to display as a list of radio buttons rather than a drop-down using the `AsList` method on the Field Configuration, e.g.:

```c#
@s.FieldFor(m => m.ListId).AsList()
@s.FieldFor(m => m.NullableListId).AsList()
```

This will change the default HTML for the non-nullable list id field and the Required nullable list id field as shown above to:

```html
<ul>
%foreach item x in Model.{ListProperty} with increment i%
    <li><input %validationAttrs% %htmlAttributes% id="%propertyName%_%i%" name="%propertyName%" type="radio" value="%x.{ValueProperty}%"> <label for="%propertyName%_%i%">%x.{NameProperty}%</label></li>
%endforeach%
</ul>
```

And it will change the default HTML for the non-Required nullable list id field as shown above to:

```html
<ul>
    <li><input %validationAttrs% %htmlAttributes% id="%propertyName%_1" name="%propertyName%" type="radio" value=""> <label for="%propertyName%_1">%noneDescription%</label></li>
%foreach item x in Model.{ListProperty} with increment i%
    <li><input %htmlAttributes% id="%propertyName%_%i+1%" name="%propertyName%" type="radio" value="%x.{ValueProperty}%"> <label for="%propertyName%_%i+1%">%x.{NameProperty}%</label></li>
%endforeach%
</ul>
```

### Change the text description of none

When you display a nullable list id field as a drop-down or a non-Required nullable list id field as a list of radio buttons you can change the text that is used to display the `none` value to the user. By default the text used is an empty string for the drop-down and `None` for the radio button. To change the text simply use the `WithNoneAs` method, e.g.:

```c#
@s.FieldFor(m => m.NullableListId).WithNoneAs("No value")
```

This will change the default HTML for the nullable list id field as shown above to:

```html
<select %validationAttrs% %htmlAttributes% id="%propertyName%" name="%propertyName%">
    <option selected="selected" value="">No value</option>
    @* List item values as <options>... *@
</select>
```
