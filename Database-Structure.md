We use `MongoDB` as our data storage tool. The database is called **mobile**. Use the `use mobile` command to enter the database. The followings are collections in the `mobile` database: 
### users
The basic structure is:  
> **_id:** the id of the current cell  
> **username:** email address (should be unique)  
> **password:** the password stored by base64 coding  
> **truename:** the true name of users  
> **avatar: (optional)** for the avatar image path
### drafting bottles
The basic structure is:  
> **_id:** the id of the current cell  
> **username:** email address, confirming the host of current bottle  
> **content:** the bottle text, leaving the message  
> **type:** the bottle type, a message, a comment or a warning  
> **affiliate:** the affiliate comment from other users. Complex structure  
> **position:** the lat and lon of the bottle  

