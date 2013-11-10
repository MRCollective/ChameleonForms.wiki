Custom Field Generator Handlers
===============================

If you want to use your own custom field generator handlers as well as or in-place of the built-in handlers then you will need to firstly create a custom [Field Generator](custom-field-generator) and then inside of that you can delegate to a different [FieldGeneratorHandlersRouter](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms/FieldGenerators/FieldGeneratorHandlersRouter.cs) that has a different set of handlers.