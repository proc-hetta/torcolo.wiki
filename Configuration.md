# Configuration file path

Configuration parameters can be edited via configuration file. The configuration file path (`${APP_WORKDIR}/config.ini` by default) can be specified using the environment variable `TORCOLO_CONFIG_PATH`. An [example](https://github.com/proc-hetta/torcolo/blob/master/config.ini) of configuration file can be found in the repository.

# Configuration parameters

```ini
[Core]
Token = changeme
DbUrl = sqlite:///db.sqlite
LogLevel = INFO
DefaultLimit = 100
# DefaultHealthBar = 10
```

* `Token`: the bearer token to be used for authentication. Currently the software only supports bearer token authentication.
* `DbUrl`: url to be used for database connection. Torcolo should be completely backend agnostic, but currently the only tested backend is [SQLite](https://www.sqlite.org/)
* `LogLevel`: log verbosity level, as specified in python logging [documentation](https://docs.python.org/3/library/logging.html#logging-levels).
* `DefaultLimit`: default number of files returned in manifest endpoint response.
* `DefaultHealthBar`: Default healthbar value, the file will be deleted after the specified number of downloads.

# Security concerns

Please note that if a custom configuration is not specified, the example one will be loaded by default. This is for simplify testing procedures, but the use of the example configuration (with `changeme` as value of `Token`) can be really dangerous and can lead to **grim** authentication issues.