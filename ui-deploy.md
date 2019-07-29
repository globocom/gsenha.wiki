# Deploy

There are multiple ways to run a Flask application, you can visit the [Flask official documentation for deployment](http://flask.pocoo.org/docs/0.10/deploying/).

It was tested with Ngnix + Gunicorn on a Ubuntu (14.04.3) server. First install all required python libraries (pip install -r requirements.txt).

You should also set some environment variables:

* BASE_URL="https://gsenha.example.com" (this should be whatever you setted to be the name)
* SECRET_KEY= a complex secret key

All the following should be the name you decided for the API. 

* SECRET_KEY= random string to sign cookies
* BASE_URL= base URL of GSenha UI (ex: https://gsenha-ui.example.com)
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

An example of this variables (for docker development environment):

```
export BASE_URL=http://localhost:5001
export SECRET_KEY=EFBF22BF-2C4B-4EDB-94D6-1E1CF4A56621
export API_HEALTHCHECK="http://localhost:5000/healthcheck"
export URL_GSENHA_ADDFOLDER="http://localhost:5000/add/folder"
export URL_GSENHA_ADDPERSONAL="http://localhost:5000/add/password/personal"
export URL_GSENHA_ADDPERSONALEXTERNAL="http://localhost:5000/add/password/personal/external"
export URL_GSENHA_ADDSHARED="http://localhost:5000/add/password/shared"
export URL_GSENHA_ADDSHAREDEXTERNAL="http://localhost:5000/add/password/shared/external"
export URL_GSENHA_DELFOLDER="http://localhost:5000/delete/folder"
export URL_GSENHA_DELPASSWORD="http://localhost:5000/delete/password"
export URL_GSENHA_GETFOLDERS="http://localhost:5000/get/folders"
export URL_GSENHA_GETGROUPS="http://localhost:5000/get/groups"
export URL_GSENHA_GETMYGROUPS="http://localhost:5000/get/mygroups"
export URL_GSENHA_GETTREE="http://localhost:5000/get/tree"
export URL_GSENHA_LOGIN="http://localhost:5000/login"
export URL_GSENHA_PASSWORDS="http://localhost:5000/get/passwords"
export URL_GSENHA_UNLOCK2="http://localhost:5000/unlocking"
export URL_GSENHA_UNLOCK="http://localhost:5000/unlock"
export URL_GSENHA_UPDATEPASSWD="http://localhost:5000/update/password"
export URL_GSENHA_UPDATEPUBKEY="http://localhost:5000/update/publickey"
export URL_GSENHA_USER="http://localhost:5000/add/user"
```