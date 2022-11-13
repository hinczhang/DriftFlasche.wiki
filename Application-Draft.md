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
<img src="https://github.com/favicon.ico" width="48">  
**Already Achieved**  
<img src="https://user-images.githubusercontent.com/70082542/201425969-95a470c8-3742-419e-9155-2ad09b85608b.jpg", width="300px"/>  
![f8666ba146fdf8d3fd250f1e8dbc9ee](https://user-images.githubusercontent.com/70082542/201426006-951564fc-d533-4d65-a8bf-20c58ad9d986.jpg)  
![d12c88ab9700746d50a87350b67a791](https://user-images.githubusercontent.com/70082542/201545238-05d07352-6318-42a0-93df-b8986b1c2b5e.jpg)  
![8b12a8b275311bbd8249426a5a4c3b6](https://user-images.githubusercontent.com/70082542/201545242-5c9b033d-d8d7-40e2-af55-cd016015409c.jpg)  
![c634f3bf01f8cb10988c7c5d163a690](https://user-images.githubusercontent.com/70082542/201545247-a5633702-11bb-4627-ba72-6474310f6071.jpg)  
**Not Achieved**  
- Dialog for operating the bottle:  
![image](https://user-images.githubusercontent.com/70082542/201427188-4d645cb4-a4f9-4c3b-8f45-eeb53aaac5fc.png)  
- Sidebar:  
![image](https://user-images.githubusercontent.com/70082542/201427640-344014df-879c-4a4a-b2df-89c69c13ef98.png)  
More...   
