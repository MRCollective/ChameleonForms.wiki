Compare ChameleonForms to out-of-the-box ASP.NET MVC
====================================================

One of the easiest ways to understand ChameleonForms is to see an equivalent sample of something you are already familiar with (e.g. out-of-the-box ASP.NET MVC) alongside the equivalent with ChameleonForms. With this in mind we have created an example comparison in the [Example project](https://github.com/MRCollective/ChameleonForms/tree/master/ChameleonForms.Example) that you can run and inspect to illustrate how to implement an example form using:

* [Standard HTML helpers and HTML](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Views/Comparison/HtmlHelpers.cshtml)
* [Abstracted and templated Editor Templates](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Views/Comparison/EditorTemplates.cshtml)
* [ChameleonForms](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Views/Comparison/ChameleonForms.cshtml)

The example in question is an arbitrary signup form with the `SignupViewModel` and controller actions shown in the [`ComparisonController`](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Controllers/ComparisonController.cs).

<div style="float: left; width: 33%;">
**HTML Helpers**
```c#
    <fieldset>
        <legend>Your details</legend>
        <dl>
            <dt>@Html.LabelFor(m => m.FirstName) <em class="required">*</em></dt>
            <dd>@Html.TextBoxFor(m => m.FirstName) @Html.ValidationMessageFor(m => m.FirstName)</dd>
            <dt>@Html.LabelFor(m => m.LastName) <em class="required">*</em></dt>
            <dd>@Html.TextBoxFor(m => m.LastName) @Html.ValidationMessageFor(m => m.LastName)</dd>
            <dt>@Html.LabelFor(m => m.DateOfBirth) <em class="required">*</em></dt>
            <dd>@Html.TextBoxFor(m => m.DateOfBirth, new{data_val_format = "d/M/yyyy"})<div class="hint">DD/MM/YYYY</div> @Html.ValidationMessageFor(m => m.DateOfBirth)</dd>
        </dl>
    </fieldset>
```
</div>
<div style="float: left; width: 33%;">
**Editor Templates**
```c#
    using (Html.BeginSection("Your details"))
    {
        @Html.EditorFor(m => m.FirstName)
        @Html.EditorFor(m => m.LastName)
        @Html.EditorFor(m => m.DateOfBirth, new { hint = "DD/MM/YYYY"})
    }
```
</div>
<div style="float: left; width: 33%;">
**ChameleonForms**
```c#
    using (var s = f.BeginSection("Your details"))
    {
        @s.FieldFor(m => m.FirstName)
        @s.FieldFor(m => m.LastName)
        @s.FieldFor(m => m.DateOfBirth).WithHint("DD/MM/YYYY")
    }
```
</div>