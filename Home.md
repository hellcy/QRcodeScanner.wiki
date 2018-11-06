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