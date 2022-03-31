## Resource Owner
This is the Photography Student. Since OAth2 protects the username and password of the resource owner, we do not know the student name. Gathering a student name and class is a requirement from the photography instructor. Eventually we will need to ask the student to provide that information and tag their photos with a Text Enrichment A work around will be to require the student to name their folder with their student name, class year, and trimester. We may need to find out how to join the teacher to the student photography albums. Rather than creating a shareable album, the student can quite easily add the teacher manually, see [https://www.youtube.com/watch?v=u6_1No1ajVM ](https://www.youtube.com/watch?v=u6_1No1ajVM )either to specific photos or an entire album folder.

## Client Application
This is our Photoboard website that Photography students and teachers use.

## Authorization Server
OATH2 uses accounts.google.com to get an authorization grant for our application to the resources we need

## Resource Server
A Google resource that holds the Photos for our project.

## Authorization Grant
We are granted access based on the scope our client requested that was approved by the Student. We need a way to create a folder, upload photos to the folder, and access photos from the folder. It is not clear yet if we will need delete (probably)?

## Redirect URI
Redirects back to our web application where we get an authorization code. We exchange the authorization code with the Authorization Server for an access token. Now we can go to Google Photos and offer features for photo sharing. During testing we redirect "http://localhost" in our credentials.json until we are ready to host our solution

## Access Token
Our client gets an access token from Google when the student grants us permission to access Google Photos

## OAuth 2.0 Flow
![image](https://user-images.githubusercontent.com/89166851/160959553-b00afc3b-388b-4cb2-a15c-d3f852ee33e1.png)

Requesting Access From Photo Showcase
Scary message comes up first. You better trust us!
![image](https://user-images.githubusercontent.com/89166851/160959600-f1132eca-1040-4cfb-a17b-488f67533143.png)


Now you have to give us access to Google Drive and Photos. We will drop Google Drive access if we don't need it after testing.
![image](https://user-images.githubusercontent.com/89166851/160959629-5f3bda06-5731-4923-bfdf-8748d0b5d4e1.png)


From here we expect to create folders, upload files, download or read files, and even delete files using Google Photos API.

Developer Notes
To create API credentials on Google Cloud we follow this short video. https://www.youtube.com/watch?v=pBVAyU4pZOU

Part of the video says to download the client secret. We rename it "credentials.json" file in our project Our program creates a token.json for a user after they connect the first time. This lets us reconnect over and over, but after a day (12 hours?) it stops working and Refresh() does not work. A fix is that if we get an error we manually delete the token.json file and have the user login again (re-connect). We can make the program smarter where we catch the error and deleting the file automatically then trying to login the user a second time (should work).