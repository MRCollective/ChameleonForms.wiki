Compare ChameleonForms to out-of-the-box ASP.NET MVC
====================================================

One of the easiest ways to understand ChameleonForms is to see an equivalent sample of something you are already familiar with (e.g. out-of-the-box ASP.NET MVC) alongside the equivalent with ChameleonForms. With this in mind we have created an example comparison in the [Example project](https://github.com/MRCollective/ChameleonForms/tree/master/ChameleonForms.Example) that you can run and inspect to illustrate how to implement an example form using:

* [Standard HTML helpers and HTML](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Views/Comparison/HtmlHelpers.cshtml)
* [Abstracted and templated Editor Templates](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Views/Comparison/EditorTemplates.cshtml)
* [ChameleonForms](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Views/Comparison/ChameleonForms.cshtml)

Example Form
------------

The example in question is an arbitrary signup form against the `SignupViewModel` in the [`ComparisonController`](https://github.com/MRCollective/ChameleonForms/blob/master/ChameleonForms.Example/Controllers/ComparisonController.cs):

```c#
        public class SignupViewModel
        {
            [Required]
            public string FirstName { get; set; }
            [Required]
            public string LastName { get; set; }
            [Required]
            [DisplayFormat(DataFormatString = "d/M/yyyy", ApplyFormatInEditMode = true)]
            public DateTime DateOfBirth { get; set; }

            [Required]
            [DataType(DataType.EmailAddress)]
            public string EmailAddress { get; set; }
            [Required]
            [DataType(DataType.Password)]
            public string Password { get; set; }
            [Required]
            public MembershipType MembershipType { get; set; }

            [DataType(DataType.Url)]
            public string Homepage { get; set; }
            [DataType(DataType.MultilineText)]
            public string Bio { get; set; }

            [Required]
            public bool TermsAndConditions { get; set; }

        }

        public enum MembershipType
        {
            Standard,
            Bonze,
            Silver,
            Gold,
            Platinum
        }
```

Example Form Structure
----------------------

The sample implementation of the form has been split up as follows:

* Form
    * Information Message
        * Instructions to fill in the form to sign up for an account
    * Form Section to enter details
        * Fields for first name, last name and date of birth
    * Form Section to enter account details
        * Fields for email address, password, and drop down for membership type
    * Form Section to enter additional details
        * Field for homepage and text area for bio
    * Action Message
        * Link to terms and conditions and checkbox for user to confirm
    * Navigation area
        * Submit button

In-depth comparison of details Form Section
-------------------------------------------

Taking the example of the Form Section to ask the user to enter their details as a comparison here are the different implementations:

### HTML Helpers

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

### Editor Templates

```c#
    using (Html.BeginSection("Your details"))
    {
        @Html.EditorFor(m => m.FirstName)
        @Html.EditorFor(m => m.LastName)
        @Html.EditorFor(m => m.DateOfBirth, new { hint = "DD/MM/YYYY"})
    }
```

### ChameleonForms

```c#
    using (var s = f.BeginSection("Your details"))
    {
        @s.FieldFor(m => m.FirstName)
        @s.FieldFor(m => m.LastName)
        @s.FieldFor(m => m.DateOfBirth).WithHint("DD/MM/YYYY")
    }
```

### HTML output

```html
    <fieldset>
        <legend>Your details</legend>
        <dl>
            <dt><label for="FirstName">First name</label> <em class="required">*</em></dt>
            <dd><input data-val="true" data-val-required="The First name field is required." id="FirstName" name="FirstName" type="text" value="" /> <span class="field-validation-valid" data-valmsg-for="FirstName" data-valmsg-replace="true"></span></dd>
            <dt><label for="LastName">Last name</label> <em class="required">*</em></dt>
            <dd><input data-val="true" data-val-required="The Last name field is required." id="LastName" name="LastName" type="text" value="" /> <span class="field-validation-valid" data-valmsg-for="LastName" data-valmsg-replace="true"></span></dd>
            <dt><label for="DateOfBirth">Date of birth</label> <em class="required">*</em></dt>
            <dd><input data-val="true" data-val-date="The field Date of birth must be a date." data-val-format="d/M/yyyy" data-val-required="The Date of birth field is required." id="DateOfBirth" name="DateOfBirth" type="text" value="" /><div class="hint">DD/MM/YYYY</div> <span class="field-validation-valid" data-valmsg-for="DateOfBirth" data-valmsg-replace="true"></span></dd>
        </dl>
    </fieldset>
```

Commentary
----------

todo

Further comparison
------------------

The above commentary and comparison were for a single section of the form - if you want to compare the rest of the form then you can check out the [Example project](https://github.com/MRCollective/ChameleonForms/tree/master/ChameleonForms.Example).