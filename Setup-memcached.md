# Why?
It's just optional if you prefer it.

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