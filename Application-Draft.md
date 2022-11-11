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
**Already Achieved**  
![525ef37dcb5dc03405f5c60222fe450](https://user-images.githubusercontent.com/70082542/201425969-95a470c8-3742-419e-9155-2ad09b85608b.jpg)  
![f8666ba146fdf8d3fd250f1e8dbc9ee](https://user-images.githubusercontent.com/70082542/201426006-951564fc-d533-4d65-a8bf-20c58ad9d986.jpg)  
![dda443e8547b37b2468acce0790eee1](https://user-images.githubusercontent.com/70082542/201426021-3b3d2076-ccfd-4b32-8b32-7f4248740bb6.jpg)  
![4e125a708515b9028dd5d39f9c6ceaa](https://user-images.githubusercontent.com/70082542/201426039-1782e53f-4ea9-4639-a608-480072ba01fc.jpg)  
**Not Achieved**  
- Dialog for dropping the bottle:  
![image](https://user-images.githubusercontent.com/70082542/201426757-1682a99a-3497-4c22-b32b-304641a1dd09.png)  
- Dialog for operating the bottle:  
![image](https://user-images.githubusercontent.com/70082542/201427188-4d645cb4-a4f9-4c3b-8f45-eeb53aaac5fc.png)  
- Sidebar:  
![image](https://user-images.githubusercontent.com/70082542/201427640-344014df-879c-4a4a-b2df-89c69c13ef98.png)  
More...   
