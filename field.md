The Field is a single data collection unit; you create a Field by either calling the `Field` method on a Section or instantiating and outputting to the page a `Field<TModel, TTemplate>`. You can also create a parent field that can have child fields nested within it by instantiation a `Field<TModel, TTemplate>` within a `using` block wherein the start and end of the `using` block will output the start and end HTML for the Field and the inside of the `using` block will contain the child Fields.

The `Field` method on the Section looks like this:

```c#
        /// <summary>
        /// Outputs a field with passed in HTML.
        /// </summary>
        /// <param name="labelHtml">The HTML for the label part of the field</param>
        /// <param name="elementHtml">The HTML for the field element part of the field</param>
        /// <param name="validationHtml">The HTML for the validation markup part of the field</param>
        /// <param name="metadata">Any field metadata</param>
        /// <param name="isValid">Whether or not the field is valid</param>
        /// <returns>A field configuration that can be used to output the field as well as configure it fluently</returns>
        public IFieldConfiguration Field(IHtmlString labelHtml, IHtmlString elementHtml, IHtmlString validationHtml = null, ModelMetadata metadata = null, bool isValid = true) {...}
```

The `Field<TModel, TTemplate>` class looks like this and is in the `ChameleonForms.Component` namespace:

```c#
    /// <summary>
    /// Wraps the output of a single form field.
    /// </summary>
    /// <typeparam name="TModel">The view model type for the current view</typeparam>
    /// <typeparam name="TTemplate">The type of HTML template renderer the form is using</typeparam>
    public class Field<TModel, TTemplate> : FormComponent<TModel, TTemplate> where TTemplate : IFormTemplate
    {
        /// <summary>
        /// Creates a form field.
        /// </summary>
        /// <param name="form">The form the field is being created in</param>
        /// <param name="isParent">Whether or not the field has other fields nested within it</param>
        /// <param name="fieldGenerator">A field HTML generator class</param>
        /// <param name="config"> </param>
        public Field(IForm<TModel, TTemplate> form, bool isParent, IFieldGenerator fieldGenerator, IFieldConfiguration config)
            : base(form, !isParent) {...}
    }
```

The HTML for a Field is generated via the `Field` method in the template (or `BeginField` and `EndField` for the start and end HTML for a parent field).

A Field consists of 4 main sub-components:

* [Field Element](field-element) - The HTML that makes up a control to accept data from the user
* [Field Label](field-label) - Text that describes a Field Element to a user (and is linked to a Field Element)
* [Field Validation HTML](field-validation-html) - Markup that acts as a placeholder to display any validation messages for a particular Field Element
* [Field Configuration](field-configuration) - The configuration for a particular Field, Field Element and/or Field Label