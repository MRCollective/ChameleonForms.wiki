# Why is ChameleonForms needed?

Building HTML forms is a pain. All developers know it. There are so many places where inconsistencies and repetition come into play and make it harder to read, write and maintain the code (bare with me - I know ASP.NET MVC solves a lot of this):

* There is repetition in referencing each field in the form in numerous locations - setting default values, specifying server-side validation rules, specifying client-side validation rules and printing out the HTML for each field
* Writing out the HTML for the form is tedious because 90% of the time each field has practically the same boilerplate template HTML (e.g. &lt;li&gt; with label followed by field, &lt;dl&gt; with label in the &lt;dt&gt; and element in the &lt;dd&gt;, etc.) except for the field id (and the label - usuallly based on the field id) repeated a few times, and occasionally a different type of form control (e.g. select or textarea)
    * It's the other 10% of cases that are interesting and you want to spend most of your time on - not the boring 90%!
* Similarly, the repetition between server-side and client-side validation is tedious
* You need to be careful when printing out the HTML to ensure there is no possibility of HTML injection (i.e. you need to use `HttpUtility.HtmlEncode()` (ASP.NET), `HTMLEditFormat` (ColdFusion), `htmlentities` (PHP), etc. when printing out all variables
* You need to be careful to include labels for all fields for accessibility reasons and ensure their ids match up; it’s easy to miss a few if you are copying and pasting the same HTML for each field and changing a few attributes

Without continuing further with other reasons, the above list serves to demonstrate that, at its core, the process of creating a form is a tedious and repetitive process and certainly does not conform to the [DRY principle](http://en.wikipedia.org/wiki/Don't_repeat_yourself). This means that (without "help") form creation is often an error-prone process, resulting in inconsistencies, hard-to-maintain code and potential security, usability and accessibility holes.

At the same time, there are often situations where you need some slightly different field layouts that require different HTML and automated solutions often lack flexibility to facilitate this. Often in these situations it’s easier to break out into a more manual approach (depending on the flexibility of the solution, sometimes you might need to do the whole form manually!). This is a good indicator that whatever solution you are using goes too far and you should be looking elsewhere.