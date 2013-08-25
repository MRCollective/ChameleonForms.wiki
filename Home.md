# ChameleonForms Documentation
Note: This documentation is a work in progress.

## Overview
todo

## Philosophy
* [Why is ChameleonForms needed](why) - A rant about building forms and why ChameleonForms removes a lot of the pain

## Basic usage
* [Getting started](getting-started) - What does ChameleonForms do for me? How are ChameleonForms forms structured?
* [Changing to Twitter Bootstrap template](bootstrap-template) - Changing from the default template to the Twitter Bootstrap template
* [Automatically sentence case form labels](auto-sentence-case) - How to automatically sentence case your form labels without having to annotate them with `[DisplayName]` by adding a single line to `global.asax`
* [Form](form) - How to output and configure the containing form
* [Message](message) - How to output and configure a message
* [Section](section) - How to output and configure a form section
* [Navigation](navigation) - How to output and configure a form navigation area and add buttons to it
* [Fields](full-fields) - How to output and configure both standalone and templated fields
* [Labels](labels) - How to output and configure labels
* [Validation message](validation-message) - How to output validation messages for a field
* [FieldConfiguration](field-configuration) - An overview of the common options available to configure a form field via the `IFieldConfiguration` interface

## Field types
* [Boolean fields](boolean) - Display 
* [DateTime fields](datetime) - Including model binding and client-side validation that respects `[DisplayFormat]`
* [Enum fields](enum) - Display enums as drop-downs or a list of radio buttons
* [Multiple-select enum fields](multiple-enum) - Display enums as multi-select drop-downs or a list of radio checkboxes
* [Default (`<input type="text" />`) fields](default-fields)

## Advanced usage
* [Creating and using a custom template](custom-template)
* [Extending the field configuration](extending-field-configuration)
* [Extending the form components](extending-form-components)
* [Creating and using a custom field generator](custom-field-generator)
* [Creating and using custom field handlers](custom-field-handlers)

## Contributing
