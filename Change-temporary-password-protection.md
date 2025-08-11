Local development does not require basic auth.

The credentials for testing are stored in `config/nginx/htpasswd`. A new user or password may be set with

```shell
htpasswd -c config/nginx/htpasswd <username>
```

The `htpasswd` tool might have to be installed before with (on Linux)

```shell
sudo apt install apache2-utils
```