### SSH access

Team members with their SSH keys installed on the server can add this to their `~/.ssh/config` file:

```.ssh/config
Host lzm
    HostName monitoring.localzero.net
    User monitoring
    IdentityFile ~/.ssh/<private_key_file>
```

This enables easy login:

```sh
ssh lzm
```

### Deploying the reverse proxy initially
Copy related files to the server:
```sh
scp -C -r docker/reverseproxy/conf.d/ docker/reverseproxy/docker-compose.yml docker/reverseproxy/.env.server monitoring@monitoring.localzero.net:/tmp/reverseproxy
```
On the server:
```sh
cd ~/reverseproxy
cp -r /tmp/reverseproxy .
mv .env.server .env

docker compose up -d
```

### Deploying a new version
Note that only project maintainers and admins are authorized to deploy.

#### Testing
To deploy a new version to the *testing* environment, [create a pull request from main to `deploy-to-testing`](https://github.com/GermanZero-de/klimaschutzmonitor/compare/deploy-to-testing...main).
Merging the PR will trigger a [deployment workflow](https://github.com/GermanZero-de/klimaschutzmonitor/actions/workflows/deploy.yml) that deploys the new version, imports the latest production data to the testing environment and applies migrations.

#### Production
After deploying to testing, verify that the testing environment can be accessed in a browser, admin login and changing data works as expected, and new features work when deployed on the server.
If everything looks good, deploy to *production*: [create a PR from deploy-to-testing to deploy-to-production](https://github.com/GermanZero-de/klimaschutzmonitor/compare/deploy-to-production...deploy-to-testing) and merge it.

> [!IMPORTANT]
> Check that everything works in production after every deployment!

### Database Client
In order to view, manipulate and export the database in any of the environments (local, testing, production), the database webclient
[Cloudbeaver](https://github.com/dbeaver/cloudbeaver) is started automatically together with the application.

The client can be accessed at http://localhost/dbeaver (or http://monitoring-test.localzero.net/dbeaver, http://monitoring.localzero.net/dbeaver depending on
the environment) and the credentials can be found in the .env.local file. For testing and production, the credentials should be
configured in the respective .env files on the server.

### TLS Certificate and Renewal
#### Overview
We currently use a single TLS certificate for both monitoring.localzero.org and monitoring-test.localzero.org. The certificate is issued by letsencrypt.org and requesting and renewal is performed using [acme.sh](https://github.com/acmesh-official/acme.sh), which runs in a container. This solution allows us to have almost all necessary code and config in the repo instead of only on the server.

#### Initial Issuance
The initial certificate was issued using the following command:
```sh
docker exec acme-sh  --issue -d monitoring-test.localzero.net  -d monitoring.localzero.net --standalone --server https://acme-v02.api.letsencrypt.org/directory --fullchain-file /acme.sh/fullchain.cer --key-file /acme.sh/ssl-cert.key
```

#### Renewal
Renewal is performed automatically by acme.sh's internal cron job, which...
- checks if a renewal is necessary, and if so:
- requests a new certificate from letsencrypt,
- performs the challenge-response-mechanism to verify ownership of the domain
- and exports the full certificate chain and key to where nginx can find it.

A reload of the nginx config is independently triggered every four hours by our own cron job which can be found in [crontab](crontab) or by executing the following on the server:
```sh
crontab -l
```
This job runs [a script](reload-cert.sh) which applies the latest certificate that acme.sh has produced. This means there can be some delay between renewal and application of the certificate, but since acme.sh performs renewal a few days before expiry, there should be enough time for nginx to reload the certificate.

#### acme-sh Configuration and Debugging

The configuration used by acme-sh's cronjob (not our nginx reload cronjob!), e.g. renewal interval, can be changed in `reverseproxy/ssl_certificates/monitoring-test.localzero.net_ecc/`` on the server.

The following commands might be executed on the server to debug and test the acme-sh configuration:
```shell
# view certificate creation date and next renew date
docker exec acme-sh --list

# tell acme-sh to run its cronjob now, using letsencrypt's test environment (to bypass rate limiting)
docker exec acme-sh --cron --staging

# tell acme-sh to run its cronjob now, using letsencrypt's PROD environment (affected by rate limiting - 5 certs every couple weeks...)
docker exec acme-sh --cron

# force a renewal via letsencrypt's PROD environment, even if renewal time hasn't been reached yet
docker exec acme-sh --cron --force

# change mail address that will receive expiry warnings (only one address supported as of acme.sh v3.0.6)
docker exec acme-sh --update-account --accountemail '<the-new-address@somewhere.net>' --debug 2 --server https://acme-v02.api.letsencrypt.org/directory
```

#### TLS Certificates and Running Locally
When running locally, we instead use a [certificate created for localhost](ssl_certificates_localhost). Since ownership of localhost cannot be certified, this is a single self-signed certificate instead of a full chain signed by a CA like on the server, and an exception must be added to your browser to trust it.
