# Why?
Prosody is the XMPP server for the MyEnvoy Chats

# How?
## Installation
Add Repository

```$ echo deb http://packages.prosody.im/debian $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list```

Add keyfile

```$ wget https://prosody.im/files/prosody-debian-packages.key -O- | sudo apt-key add -```

```$ sudo apt-get update```

Actually install Prosody

```$ sudo apt-get install prosody```

## Configuration
```$ sudo nano /etc/prosody/prosody.cfg.lua```

Sample:

```cfg

admins = { }

modules_enabled = {

        -- Generally required
                "roster"; -- Allow users to have a roster. Recommended ;)
                "saslauth"; -- Authentication for clients and servers. Recommended if you want to log in.
                "tls"; -- Add support for secure TLS on c2s/s2s connections
                "posix"; -- Enable mod_posix

        -- Admin interfaces
                "admin_telnet"; -- Opens telnet console interface on localhost port 5582

        -- HTTP modules
                "bosh"; -- Enable BOSH clients, aka "Jabber over HTTP"
};

modules_disabled = {
        -- "offline"; -- Store offline messages
        -- "c2s"; -- Handle client connections
        "s2s"; -- Handle server-to-server connections
};

cross_domain_bosh = true

allow_registration = false;

c2s_require_encryption = false

s2s_secure_auth = true

pidfile = "/var/run/prosody/prosody.pid"

authentication = "internal_plain"

disable_sasl_mechanisms = {}; -- Set of mechanisms that will never be offered. Introduced in 0.10. None, because MyEnvoy uses "DIGEST-MD5"

log = {
        info = "/var/log/prosody/prosody.log"; -- Change 'info' to 'debug' for verbose logging
        error = "/var/log/prosody/prosody.err";
        "*syslog";
}

VirtualHost "myenvoy.de"
        enable = true
```

* Registration is disabled, because MyEnvoy does this for the users

Then, restart Prosody.

```$ sudo /etc/init.d/prosody restart```

### nginx

```nginx
location /http-bind {
        proxy_pass http://127.0.0.1:5280;
        proxy_set_header Host myenvoy.de;
        tcp_nodelay on;
}