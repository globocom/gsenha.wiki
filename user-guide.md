# User guide

## Login

If you are already a member just go to login page and use your LDAP's credentials and your private key (**IT WILL NEVER LEAVE YOUR BROWSER**).

![Login interface](images/ui/login.png)

If you are not a member yet you must have a key pair. In order to generate it:

### Generating a private key

The private key is a main security concern of gsenha. You can generate this using the command bellow.

    $ openssl genrsa -out privkey.pem 4096

![openssl genrsa -out privkey.pem 4096](images/ui/privkey.png)

The file should be named "privkey.pem" and should begins with    `-----BEGIN RSA PRIVATE KEY-----` and ends with `-----END RSA PRIVATE KEY-----`.

and the public key:

    $ openssl rsa -in privkey.pem -outform PEM -pubout -out public.pem

![openssl rsa -in privkey.pem -outform PEM -pubout -out public.pem](images/ui/pubkey.png)

The file should be named "public.pem" and should begins with `-----BEGIN PUBLIC KEY-----` and ends with `-----END PUBLIC KEY-----`.

After generating your key pair you can add yourself. Your username and password should be the same as your LDAP's credentials. 

![Add user interface](images/ui/adduser.png)

If everything went fine you are now able to login.

## Main page: list of passwords

![List passwords](images/ui/login2.png)

On the navbar on top of the page you can see all actions available, and in the tree directory it is possible to see all your passwords. 

### Adding a password

You can go to "Add Password" on the navbar, there are four types of password addition.

* **Personal** : it will add a personal password, only yourself will be able to see this password. It should be added in a personal folder.
* **Group** : it will add a shared password in the chosen group. All members will be able to see this password. It should be added in a shared folder.
* **To other user** : it will add a password for a specified user, not for yourself. Only him/her will be able to see it.
* **To other group** : it will add a password for a specified group you are not a member of. All members of that group will be able to see the password.

![Add password menu](images/ui/addpasswd.png)

Choosing one of the four types of password addition will get you to a form like in the image below.

![Add passwrod interface](images/ui/addpasswd2.png)

It is possible to generate a random password, just click on "Gen. Passwd" button. Select the password length and click on "Generate" button.

![Password generation interface](images/ui/generatepasswd.png)

### Selecting a password

Click on the password's name on the directory tree and a panel will be prompted on the right side with the password and its metadata. The password will be offuscated, to see it in clear text click on the eye button. You can copy it to clipboard hitting the arrow button.
 
![Select a password lateral](images/ui/passwd.png)

![Select a password lateral (detail)](images/ui/passwd2.png)

![Select a password lateral (detail clear)](images/ui/clearpasswd.png)

You can search a password on the search field above the directory tree, if matched it will be highlithed in red.  

### Deleting a password

To delete a password just click on "Delete" button. You must confirm to delete it. 

Shared passwords will be deleted for all users.

![Delete a password](images/ui/delpasswd.png)

### Adding and removing folders

You can add and delete folders. Go to "Folders" on the navbar and select add or delete. 

![Folder's menu](images/ui/folder.png)

You just need to choose the path and a name for the folder. 

![Folder's interface](images/ui/addfolder.png)

To remove just select the folder, it must be empty.

### Atualizar chave pública

It is possible to change your public key. Remember that after changing it, you will have to use your new private key. If you decide to change your public key you should NOT one that have already been used. 

![Public key update interface](images/ui/updatepubkey.png)

### Unlocking a new user

A new user will not be able to see the previously added passwords in a group. An older member have to unlock this new user. This old member have to go to "Unlock User" on the navbar, select the group and the new user.

![Unlocking a new user interface](images/ui/unlock.png)

It may take some time, it will depend on how many passwords there are in this group.

### Import passwords

It is possible to import passwords from a password manager. Just go to "Import" and see the supported files and how they will be interpreted. 

![Import passwords interface](images/ui/import.png)

### Export personal passwords

To backup your passwords you can click on "Export" and a .csv file will be generated with your personal password in clear text, this file can be imported by Password Safe / Password Gorilla.