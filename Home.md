Welcome to the QRcodeScanner wiki!

* This page will list all the details and problems I encounter when working on this project.

* This project's goal is to read user input as use it as the keyword, run the search in the SQL database, then retrieve and display data on a webpage.

* The page is created using ASP.NET.

1. Add jquery into cshtml file, include all jquery script in a @section. So that it can be recognized as a code script, not html.
* `@section Scripts {
        <script type="text/javascript">
            $('#submit').click(
                function () {
                    $("#code").submit();
                });
        </script>
    }`

2. The page will be directed to the form's action URL when the form is submitted. 
* `    <form id="code" action="/Scanner/Index" method="post"> </form>`
* In the code above, the page will be directed to '/Scanner/Index' when the form is submitted.
The method attribute specifies how to send form-data (the form-data is sent to the page specified in the action attribute).

### The form-data can be sent as URL variables (with method="get") or as HTTP post transaction (with method="post").

* Notes on GET:

    * Appends form-data into the URL in name/value pairs
    * The length of a URL is limited (about 3000 characters)
    * Never use GET to send sensitive data! (will be visible in the URL)
    * Useful for form submissions where a user want to bookmark the result
    * GET is better for non-secure data, like query strings in Google

* Notes on POST:

    * Appends form-data inside the body of the HTTP request (data is not shown is in URL)
    * Has no size limitations
    * Form submissions with POST cannot be bookmarked
