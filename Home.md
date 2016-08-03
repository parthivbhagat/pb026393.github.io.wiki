#Overview
This document will help you get started on how to use SMART on FHIR API to create your app with CERNER
#General Steps
1. Create your project on any hosting platform and create two html files ( launch.html and index.html ), one javascript file (load_data.js) and one folder named lib
2. Go to the SMART on FHIR client javascript file https://github.com/smart-on-fhir/client-js/blob/master/dist/fhir-client.js and download it and put it in under lib folder as fhir-client.js . This is the open source FHIR javascript library which would help us with OAUTH2 transactions.
3. Now let us edit our html and javascript files. Firstly we will edit the launch.html file which will call the authorization server and do the OAUTH2 transactions. Place the following code in the file.

> <html lang="en">
>   <head>
>     <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
>     <meta http-equiv="X-UA-Compatible" content="IE=edge" />
>     <title>SMART on FHIR Starter APP</title>
>     <script src="./lib/fhir-client.js"></script>
>     <script>
>       FHIR.oauth2.authorize({
>         "client_id": "df7c5a17-52dd-4c88-8a32-cdfb557ba758",
>         "scope":  "patient/Patient.read launch"
>       });
>     </script>
>   </head>
>   Loading...
> </html>

4. 
