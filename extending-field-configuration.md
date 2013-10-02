Extending Field Configuration
=============================

The `Bag` property, which is `dynamic` provides a way to store arbitrary data. The [`FieldConfiguration`](field-configuration) class, which is the default implementation of `IFieldConfiguration`, instantiates this property as an `ExpandoObject`.

To extend the Field Configuration you can create an extension method against `IFieldConfiguration`, which adds data to the `Bag` property (or alternatively, you can modify the `Attributes` property if you want your extension method to add HTML attributes).

If you are using the `Bag` property then you will likely need to create your own [custom template](custom-template) to then pull that data out of the `Bag` property on the `IReadonlyFieldConfiguration` (which will be referenced from the `IFieldConfiguration` when `.ToReadonly()` is called).

You would typically do this so you can use the custom data in a [custom template](custom-template).