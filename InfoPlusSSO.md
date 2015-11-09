# Login
* InfoPlus OAuth2: see more in [InfoPlus APIs](InfoPlusAPI)

# Logout
* Redirect to:  /infoplus/logout?retUrl=encodeURIComponent({Return_URL})  
* InfoPlus will try to logout Enterprise SSO first and then redirect back to you app's {Return_URL}