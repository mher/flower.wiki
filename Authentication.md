Protecting your Flower instance from unwarranted access is important if it runs in an untrusted environment. Below, we outline the various forms of authentication supported by Flower.

## HTTP Basic Authentication

Securing Flower with Basic Authentications is very simple:

`celery flower --basic_auth=user:password`

The `--basic_auth` option accepts a username and password separated by colon (`user:password`).
If configured, any client trying to access this Flower instance will be prompted to provide the credentials
specified in this argument.

## Google OpenID

Flower also supports Google OpenID. This way you can authenticate any user with a Google account. Google OpenID authentication is enabled using the --auth option, which accepts a group of emails in the form of a regular expression.

`celery flower --auth="me@gmail.com|you@gmail.com"`

Grants access to users `me@gmail.com` and `you@gmail.com`.

`celery flower --auth=.*@example\.com`

Grants access to all accounts in the `example.com` domain
 