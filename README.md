A sample project that uses the following dependencies
- Spring Web
- Spring Security
- Spring Thymeleaf
- Spring Oauth2 client

It requires to set up a new API for OAuth Credentials in Google Console as follows:

Go to [Google Cloud Console](https://console.cloud.google.com/)

    1. Create a project.
    2. Click on "APIs & Service" -> "Credentials"
    3. Click "Create Credentials" > "OAuth 2.0 Client IDs"
    4. Type:
        Application type: "Web Application"
        Name: Sample Spring Security project
        Authorized redirect URIs: http://localhost:8080/login/oauth2/code/google
        
        
  Lastly, copy the *client id* and *client secret* keys and paste them in the **application.properties**, into their respective properties.
  
   
        spring.security.oauth2.client.registration.google.client-id=[ADD YOUR CLIENT ID]
        spring.security.oauth2.client.registration.google.client-secret=[ADD YOUR SECRET KEY]
       
        
          



Reference:
https://dev.to/shelner/step-by-step-guid-google-authentication-with-spring-boot-3i98
