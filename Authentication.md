# Authentication

Securing the access to Flower server is important if it runs in an untrusted environment. Below, we outline various forms of authentication available in Flower.

## HTTP Basic Authentication

Securing Flower with Basic Authentications is very simple:

`celery flower --basic_auth=user:password`

_--basic_auth_ option accepts a colon separated username and password. Clients trying to access Flower will be prompted to provide the credentials used to launch the server.

## Google OpenID

Flower also supports Google OpenID. It allows to authenticate users with Google accounts. Google OpenID authentication should be enabled with --auth option. It accepts a group of emails in the form of a regular expression.

`celery flower --auth=me@gmail.com|you@gmail.com`

Grants access to users me@gmail.com and you@gmail.com.

`celery flower --auth=.*@example\.com`

Grants access to all accounts in example.com domain
 