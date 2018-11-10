1. Install this extensional  - https://chrome.google.com/webstore/detail/disable-content-security/ieelmcmcagommplceebfedjlakkhpden
2. Register here -https://www.instagram.com/developer/clients/manage/
3. Register new Client - https://www.instagram.com/developer/clients/register/    
4. Then you shoul take token : 
* Setting access rights - https://instagram.com/oauth/authorize/?client_id=[YOUR_CLIENT_ID]&redirect_uri=http://instafeedjs.com&response_type=token&scope=public_content
*  Press : "Auth" and then you will get the token 
5. Test example : https://api.instagram.com/v1/tags/{tag-name}?access_token=ACCESS-TOKEN