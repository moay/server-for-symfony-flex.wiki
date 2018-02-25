The server won't need much. You'll need:

* A server able to run Symfony 4 (PHP 7.1+, probably Apache)
* Git installed on your server
* Composer up and running

For a private recipes repo, you'll need a private Git repo server, like paid Github, Gitlab or anything similar. The repo needs to have url from which the flex server can clone and pull.

In order to setup the server behind a firewall or with really private stuff, you will want to setup an ssh key on your server which allows it to clone and pull the recipes repo.