# Welcome to the gsenha wiki!

## Introduction

GSenha is a password manager, but not an usual one. Its architecture was designed to avoid information leakage in the case of a compromise. It is possible to store a password and share it among a group of users in a secure way, and also store a personal password, just for yourself. Storing a personal password is just like using another well-known password manager like KeePass, PasswordSafe, Password Gorilla and others. The goal in GSenha is to be able to store a password and allow other users to have access to it in a secure way, without backdoors and no shared secret keys. This is done with asymmetric cryptography (private and public keys).

## General Documentation

* [Architeture](architeture)
* [How to deploy API](api-deploy)
* [How to deploy UI](ui-deploy)
* [Understand gsenha logs](logs)
* [Generating keys](user-keys)
* [User guide](user-guide)

## API Documentation

* [API Concepts - Errors and JSON format](api-concepts)
* [GET /healthcheck](api-routes-get-healthcheck): Healthcheck
* [POST /add/user](api-routes-post-add-user): Add a user
* [POST /login](api-routes-post-login): Login
* [POST /add/password/personal](api-routes-post-add-password-personal): Add a personal password
* [POST /add/password/shared](api-routes-post-add-password-shared): Add a shared password
* [POST /add/password/personal/external](api-routes-post-password-personal-external): Add a password to another user
* [POST /add/password/shared/external](api-routes-post-password-shared-external): Add a password to another group
* [GET /get/passwords](api-routes-get-get-passwords): Get all passwords
* [GET /get/groups](api-routes-get-get-groups): Get all groups
* [GET /get/mygroups](api-routes-get-get-mygroups): Get your groups
* [GET /get/folders](api-routes-get-get-folders): Get your folders
* [GET /get/tree](api-routes-get-get-tree): Get your directory tree
* [POST /unlock](api-routes-post-unlock): Unlock shared passwords to a new user - part 1
* [POST /unlocking](api-routes-post-unlocking): Unlock shared passwords to a new user - part 2
* [POST /add/folder](api-routes-post-add-folder): Add a folder
* [POST /delete/folder](api-routes-post-delete-folder): Delete a folder
* [POST /update/password](api-routes-post-update-password): Update a password
* [DELETE /delete/password/:idPassword](api-routes-delete-delete-password-idPassword): Delete a password
* [POST /search/password](api-routes-post-search-password): Get a specific password

## UI Documentation

* [GET /healthcheck](ui-routes-get-healthcheck): Healthcheck


## Development documentation

* [How to contribute by developing](developing-gsenha)