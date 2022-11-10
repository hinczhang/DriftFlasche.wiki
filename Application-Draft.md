**Idea:** Please click [here](https://github.com/hinczhang/DriftFlasche/blob/main/README.md). The application mainly creates a location based Internet communication function. The user could drop a bottle, and the other users who pass by could get the bottle and read the content, while accessing new privilege for further communication.  
### Function introduction
**LoginActivity**  
For the login function. Successful login will return a token from the backend, which could permit a login without a password within a certain duration.  
**RegisterActivity**  
For the registration function. Successful registration will create a new account in the backend database.  
**MapActivity**  
The main framework. It will show the positions of nearby draft bottles, also provide interactive functions of bottle content and viewing information of users.
### Technique stack pointed by the project handbook
**Compulsory functions**  
- use of different Views and ViewGroups including a ListView or RecyclerView: will be used in the side bar to show users' information or used in the draft bottle to show information;   
- use of Intents: use multiple intent for login, registration...  
- integration of a map with an own map style: will add the function for night styles (mainly achieved by GMAP, consider to add mapbox later).  
- use of GPS: use localization functions  
- use of a local SQLite database: for storing token  
- design and integration of an own launcher icon: will be done...  
### Technical structure
![TechnicalStructure drawio](https://user-images.githubusercontent.com/70082542/201195437-4ace2adc-f14a-4a56-bf34-a466909859ea.png)
### UI Draft
The basic draft has already been achieved, and further details will be added into our framework:  