#Overview
This document will help you get started on how to use SMART on FHIR API to create your app with CERNER
#General Steps
* Create your project on any hosting platform and create two html files ( launch.html and index.html ), one javascript file (load_data.js) and one folder named lib
* Go to the SMART on FHIR client javascript file https://github.com/smart-on-fhir/client-js/blob/master/dist/fhir-client.js and download it and put it in under lib folder as fhir-client.js . This is the open source FHIR javascript library which would help us with OAUTH2 transactions.
* Now let us edit our html and javascript files. Firstly we will edit the launch.html file which will call the authorization server and do the OAUTH2 transactions. Place the following code in the file.

````
<html lang="en">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <title>SMART on FHIR Starter APP</title>
    <script src="./lib/fhir-client.js"></script>
    <script>
      FHIR.oauth2.authorize({
        "client_id": "df7c5a17-52dd-4c88-8a32-cdfb557ba758",
        "scope":  "patient/Patient.read launch"
      });
    </script>
  </head>
  Loading...
</html>
````

* Place the below code in load_data.js file. This file will load the patient data once the authorization server has authorized the user and given us access to the patient resource

````
(function(window){
  window.extractData = function() {
    var ret = $.Deferred();

    FHIR.oauth2.ready(function(smart){
      var patient = smart.patient;
      var pt = patient.read();
     
      $.when(pt).done(function(patient){
		 var gender = patient.gender;
		 var dob = new Date(patient.birthDate);
		 var fname = patient.name[0].given.join(" ");
		 var lname = patient.name[0].family.join(" ");
		 
		  p = defaultPatient();
		  p.birthday = {value:dob};
		  p.gender={value:gender};
		  p.givenName={value:fname};
		  p.familyName={value:lname};
		  
		  ret.resolve(p);
      });
    });
    return ret.promise();
  };
  
 
  function defaultPatient(){
	return {
      'givenName':    {'value': null}
	  ,'familyName':  {'value': null}
	  ,'gender':      {'value': null}
	  ,'birthday':    {'value': null}
    }
  };


})(window);

````
* Now we will edit the index.html file to display patient demographics. Place the following code in it.

````
<!DOCTYPE html>
<html>
  
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <title>SMART ON FHIR STARTER APP</title>
   
   <script src="./lib/fhir-client.js"></script>
    <script src='./load_data.js'></script>
    <script src='./lib/jquery.min.js'></script>
    
	<script>
      extractData().then(function(p){
          
          var table = '<table><thead><th>First Name</th><th>Last Name</th><th>Gender</th><th>Birth Date</th></thead><tbody>';
		  table += '<tr>';						
		  table += '<td>' + p.givenName.value + '</td>';
		  table += '<td>' + p.familyName.value + '</td>';
		  table += '<td>' + p.gender.value + '</td>';
		  table += '<td>' + p.birthday.value + '</td>';
		  table += '</tr>';
		  table += '</tbody></table>';
		  $( '#holder').html(table);		 

      });

    </script>
  </head>
  <body style="margin: none;">
    <h1>SMART on FHIR STARTER APP ( PATIENT DEMOGRAPHICS)</h1>
    <div id='holder' style='display: none;'>
    </div>
   
  </body>
</html>
````
* Once we have this done and hosted our APP, we will now register our APP with CERNER. Go to the link http://www.cerner.com/FHIR_Application_Authorization_Request/ and fill up following details
  * Application Name: Any name for your APP you want to give
  * Redirect URL: Just put your base app url. Like https://app_url/
  * Email Address: Your email address to get the details for client id
  * Logo URL:
  * SMART Launch URL: URL to the launch.html file . Like https://app_url/launch.html
  * Scope Required: Select User-Specific Scope
  * Select online_access, launch, openid, profile and Patient.read
  * FHIR version: Select DSTU Final

and click Submit. This is send the request to FHIR people on CERNER side for them to create client id for the app

* Once they create a client id you will receive email like below with client id in it

> Hi XYZ,

> Your OAuth 2 client id is CLIENT_ID.

> Right now I’ve set you up for the scopes: online_access launch openid profile patient/Patient.read. 

> When you call in to get the OAuth 2 authorization code, you’ll need to make sure you set the aud param to the url of our FHIR server. You’ll also request the “launch" scope (along with the other scopes you need) and pass a launch parameter in set to the launch parameter that’s passed to your application during the SMART launch.

> Here’s an example of the URL that our SMART server would use to launch your application:

> https://APP_URL/launch.html?iss=ABC&launch=XYZ

> This is a launch context for a particular patient in our sandbox FHIR server (id 1316024). If you have a different patient id in mind, let us know and we can generate a new launch URL for you.

> Our authorization server requires an authenticated user so when you’re going through the OAuth 2 workflow, our authorization server will redirect to a login page. For now, use user ARGONAUT / sprinttest when prompted to log in. We can setup a different user as needed as your testing progresses.

> Let us know if you have any questions or issues.

* Now go back to your launch.html file and put the CLIENT_ID you received from the email in the following line.

````"client_id": "CLIENT_ID",````
* Now commit your changes and hit the link mentioned in the email https://APP_URL/launch.html?iss=ABC&launch=XYZ. You should see your index.html page with Patient demographics in it



