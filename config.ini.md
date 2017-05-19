# Why?
The config.ini file in ```/application/config/``` is required to apply basic configuration settings.

# How?
Add a ```/application/config/config.ini``` file, paste the following content and adjust it to fit your requirements.

```ini
[famework]
public_root = HTTP_ROOT
view_path = VIEW_PATH
use_session = false

[database]
db_dsn = "mysql:dbname=myenvoy;127.0.0.1"
db_user = username
db_pass = password

[myenvoy]
env = prod
under_construction = 0
default_lang = de
support_https = 1
host = "myenvoy.de"
log = "/var/log/myenvoy/application.log"
log_error = "/var/log/myenvoy/error.log"
unique_salt = "someUniqueSaltForPasswordHashing"

[api]
openweathermap_apikey = getApiKeyFromOpenweathermapCom
myenvoy_jwtkey = addRandomJwtKeyForHashingTokens
```