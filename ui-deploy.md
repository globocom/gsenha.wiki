# Deploy

There are multiple ways to run a Flask application, you can visit the [Flask official documentation for deployment](http://flask.pocoo.org/docs/0.10/deploying/).

It was tested with Ngnix + Gunicorn on a Ubuntu (14.04.3) server. First install all required python libraries (pip install -r requirements.txt).

You should also set some environment variables:

* BASE_URL="https://gsenha.example.com" (this should be whatever you setted to be the name)
* SECRET_KEY= a complex secret key

All the following should be the name you decided for the API. 

* API_HEALTHCHECK="https://gsenha-api.example.com/healthcheck"
* URL_GSENHA_ADDFOLDER="https://gsenha-api.example.com/add/folder"
* URL_GSENHA_ADDPERSONAL="https://gsenha-api.example.com/add/password/personal"
* URL_GSENHA_ADDPERSONALEXTERNAL="https://gsenha-api.example.com/add/password/personal/external"
* URL_GSENHA_ADDSHARED="https://gsenha-api.example.com/add/password/shared"
* URL_GSENHA_ADDSHAREDEXTERNAL="https://gsenha-api.example.com/add/password/shared/external"
* URL_GSENHA_DELFOLDER="https://gsenha-api.example.com/delete/folder"
* URL_GSENHA_DELPASSWORD="https://gsenha-api.example.com/delete/password"
* URL_GSENHA_GETFOLDERS="https://gsenha-api.example.com/get/folders"
* URL_GSENHA_GETGROUPS="https://gsenha-api.example.com/get/groups"
* URL_GSENHA_GETMYGROUPS="https://gsenha-api.example.com/get/mygroups"
* URL_GSENHA_GETTREE="https://gsenha-api.example.com/get/tree"
* URL_GSENHA_LOGIN="https://gsenha-api.example.com/login"
* URL_GSENHA_PASSWORDS="https://gsenha-api.example.com/get/passwords"
* URL_GSENHA_UNLOCK2="https://gsenha-api.example.com/unlocking"
* URL_GSENHA_UNLOCK="https://gsenha-api.example.com/unlock"
* URL_GSENHA_UPDATEPASSWD="https://gsenha-api.example.com/update/password"
* URL_GSENHA_UPDATEPUBKEY="https://gsenha-api.example.com/update/publickey"
* URL_GSENHA_USER="https://gsenha-api.example.com/add/user"