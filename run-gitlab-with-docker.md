### step1、 pull images

```
docker pull sameersbn/redis:latest
docker pull sameersbn/postgresql:latest
docker pull sameersbn/gitlab:latest
```

### step2、run images

#### PostgreSql

```
sudo mkdir -p /srv/docker/gitlab/postgresql
sudo chcon -Rt svirt_sandbox_file_t /srv/docker/gitlab/postgresql

sudo docker run --name gitlab-postgresql -tid \
    -e 'DB_NAME=gitlabhq_production' \
    -e 'DB_USER=gitlab' -e 'DB_PASS=password' \
    -v /srv/docker/gitlab/postgresql:/var/lib/postgresql \
    sameersbn/postgresql:latest
```

#### Redis

```
sudo mkdir -p /srv/docker/gitlab/redis
sudo chcon -Rt svirt_sandbox_file_t /srv/docker/gitlab/redis

sudo docker run --name gitlab-redis -tid \
    -v /srv/docker/gitlab/redis:/var/lib/redis \
    sameersbn/redis:latest
```

#### GitLab
```
sudo docker run --name gitlab -tid \
    --link gitlab-postgresql:postgresql --link gitlab-redis:redisio \
    -p 10022:22 -p 80:80 \
    -e 'GITLAB_HOST=gitlab.example.cn' \
    -e 'GITLAB_PORT=80' -e 'GITLAB_SSH_PORT=10022' \
    -e 'GITLAB_BACKUPS=daily' \
    -e 'GITLAB_BACKUP_TIME=20:00' \
    -e 'GITLAB_TIMEZONE=Beijing' \
    -e 'GITLAB_EMAIL=git@example.cn' -e 'GITLAB_EMAIL_DISPLAY_NAME=Git' -e 'GITLAB_EMAIL_REPLY_TO=noreply@example.cn' \
    -e 'NGINX_MAX_UPLOAD_SIZE=60m' \
    -e 'SMTP_DOMAIN=smtp.example.com' -e 'SMTP_HOST=smtp.example.com' -e 'SMTP_PORT=25' \
    -e 'SMTP_USER=git@example.cn' -e 'SMTP_PASS=example' \
    -e 'LDAP_ENABLED=true' \
    -e 'LDAP_HOST=218.104.82.226' -e 'LDAP_PORT=389' -e 'LDAP_METHOD=plain' \
    -e 'LDAP_UID=sAMAccountName' \
    -e 'LDAP_BIND_DN=cn=ldapuser,cn=users,dc=example,dc=com' \
    -e 'LDAP_PASS=example' \
    -e 'LDAP_ACTIVE_DIRECTORY=true' \
    -e 'LDAP_BASE=cn=users,dc=example,dc=com' \
    -e 'LDAP_BLOCK_AUTO_CREATED_USERS=false' \
    -e 'GITLAB_GRAVATAR_ENABLED=false' \
	-e 'GITLAB_SECRETS_DB_KEY_BASE=long-and-random-alpha-numeric-string' \
    -v /srv/docker/gitlab/gitlab:/home/git/data \
sameersbn/gitlab:latest
```