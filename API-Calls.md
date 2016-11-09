##User

####1. createUser
>GET  
>Input - 

####2. deleteUser
####3. editUser
####4. getUser
####5. getUsers
####6. Login Verification 
>POST  
>In: username, password, rememberMe (Boolean)  
>Out:
* Valid Credentials: {token, expires, user}  
* Invalid Credentials: false   

Refer: https://www.sitepoint.com/using-json-web-tokens-node-js/

####7. Get Current User Details
>GET  
In: token  
Out:  
* Valid Token: Basic User details
* Invalid Token: {'invalid token'}

####8. Get Current User Details - In Details. Include Playlists
>GET  
In: token  
Out:  
* Valid Token: Reffer https://github.com/LetsBuildSomething/video-portal/blob/master/client/src/app/mock-data/user-data.json.js
* Invalid Token: {'invalid token'}

####9. Update Password and Name
>POST  
In: { Username, Current_Password, New_Name, New_Password}  
Out:  
* Valid Token: {If current password match, update password and return response saying "success", else return "invalid password"}  
* Invalid Token: 'invalid token'  
####9. Get List of PlayLists for the current user

## මොනවද මේ
####Playlist
* get contact details of list of users who can answer comments
* add users who can answer comments
* remove users who can answer comments

####Role
* createRole
* deleteRole
* getRoles
* addPlaylists
* removePlaylists