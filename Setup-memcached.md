***Deprecated, MyEnvoy uses normal session storage again, but you CAN use memcached if you prefer.***

# Why?
MyEnvoy uses memcached for session storage. Sessions can thus be shared between PHP and Nodejs.

# How?
## Install packages
```$ sudo apt-get install php5-memcached memcached```

## Configure
```$ sudo nano /etc/php5/fpm/php.ini```

```
session.save_handler = memcached
session.save_path = "127.0.0.1:11211"
```

```$ sudo /etc/init.d/php5-fpm restart```