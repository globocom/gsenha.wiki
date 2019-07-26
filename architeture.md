# Architeture

GSenha works as a REST API with JWT. There is a front-end (looks `/ui` folder), but anyone can write a custom one or use it as a command line tool. 

There is one dependency, you must have a LDAP base. GSenha does not perform user management, it uses the information provided in the LDAP base. Authentication and authorization are all handled by the LDAP. A new user must add herself/himself into the system informing his/her LDAP's credentials and a RSA public key. Gsenha will perform a query on the LDAP server and, once authentication is granted, all user information will be retrieved, like given name, surname, email, groups and it will be stored in a database with the public key. After that, the user will perform a login using his/her LDAP's credentials. In all requests of the API it will be performed a query into LDAP to see if there is any inconsistency with the user and his/her groups. The GSenha-API's database group table will mirror LDAP's base. This is how authorization is handled. 

Personal Passwords and Shared Passwords
---------------------------------------

As said before, it is possible to add personal and shared passwords. Personal passwords will be added into a personal folder as specified by the user. Only the user will be able to access this password. Shared passwords will be added into a shared folder and all members of the specified group will be able to access this passwords. 

A personal password is encrypted with the user's public key and stored in the database. A shared password is added n-times, where n is the number of users in the group, each one is encrypted with an user public key. In that way, all users from that group will have access to that password.

Private Keys
------------

The system will never get to know a user's private key. All the decryption process is made client-side. When requesting your passwords in the API, they will be retrieved encrypted, even its metadata, and the user needs to decrypt them. If you are using the front-end this is completely transparent for you. When performing the login, user will copy-and-paste the private key in the form, or select the private key's file. The private key is stored in the SesssionStorage of the browser, never being sent to the server.

Architecture
------------

* [Slides for presentation at the Nic.br Security Working Group (GTS25) - Portuguese](ftp://ftp.registro.br/pub/gts/gts25/07-GerenciamentoSenhas.pdf)
* [Video for presentation at the Nic.br Security Working Group (GTS25) - Portuguese with subtitles](https://www.youtube.com/watch?v=WNtcEJK80TU)

All communication must be over TLS. You should not use a self-signed certificate.

![Gsenha architeture](images/diagram_gsenha.png)