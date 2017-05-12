***Deprecated, MyEnvoy does NOT USE nodejs anymore.***

# Why?
Nodejs is required for the chat.

# How?
## Install
```
$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

## Replace npm with yarn
```
$ sudo npm uninstall npm -g

$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

$ sudo apt-get update && sudo apt-get install yarn
```
