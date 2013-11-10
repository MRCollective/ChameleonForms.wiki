Twitter Bootstrap 3 Template
============================

ChameleonForms has a built-in Twitter Bootstrap 3 template that you can switch to with one line of code. This will allow you to rapidly develop forms for your Twitter Bootstrap 3 powered site (which we often use for quick prototyping), but give you the flexibility to easily change the template in the future if your quick prototype makes it big and warrants a custom redesign.

To easily change the form template for all forms using the [`BeginChameleonForm` extension method](the-form) simply use this snippet in `Global.asax.cs`:

```c#
using ChameleonForms;
using ChameleonForms.Templates.TwitterBootstrap3;
...
FormTemplate.Default = new TwitterBootstrapFormTemplate();
```

Stay tuned for more documentation (coming soon).