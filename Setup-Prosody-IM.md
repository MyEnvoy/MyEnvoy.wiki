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
-- Prosody XMPP Server Configuration
--
-- Information on configuring Prosody can be found on
-- website at http://prosody.im/doc/configure


---------- Server-wide settings ----------

-- (see http://prosody.im/doc/creating_accounts for info)
admins = { }

-- Documentation on modules can be found at: http://prosody.im/doc/modules
modules_enabled = {

        -- Generally required
                "roster"; -- Allow users to have a roster. Recommended ;)
                "saslauth"; -- Authentication for clients and servers. Recommended if you want to log in.
                "tls"; -- Add support for secure TLS on c2s/s2s connections
                "dialback"; -- s2s dialback support
                "disco"; -- Service discovery
                "posix"; -- POSIX functionality, sends server to background, enables syslog, etc.

        -- Admin interfaces
                "admin_telnet";

        -- Not essential, but recommended
                "private"; -- Private XML storage (for room bookmarks, etc.)
                "vcard"; -- Allow users to set vCards

        -- Nice to have
                "ping"; -- Replies to XMPP pings with pongs

        -- HTTP modules
                "bosh"; -- Enable BOSH clients, aka "Jabber over HTTP"
};

allow_registration = false;

c2s_require_encryption = false

s2s_secure_auth = true

-- Required for init scripts and prosodyctl
pidfile = "/var/run/prosody/prosody.pid"

authentication = "internal_plain"

-- Logging configuration
-- For advanced logging see http://prosody.im/doc/logging
log = {
        info = "/var/log/prosody/prosody.log"; -- Change 'info' to 'debug' for verbose logging
        error = "/var/log/prosody/prosody.err";
        "*syslog";
}

----------- Virtual hosts -----------

VirtualHost "localhost"

VirtualHost "localdev.myenvoy.de"
        enabled = true -- Remove this line to enable this host
```

* Registration is disabled, because MyEnvoy does this for the users

Then, restart Prosody.

```$ sudo /etc/init.d/prosody restart```