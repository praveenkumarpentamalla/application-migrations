# EC2 → Hostinger VPS Complete Migration Guide

## 1. Migration Overview

This guide explains how to migrate your complete application environment from an AWS EC2 server to your Hostinger VPS.

**Source EC2:**

```text
AWS EC2
/home/ubuntu
PostgreSQL
MySQL/MariaDB
Docker
Docker Compose
Node.js
PM2
Python/Django
Nginx
SSL certificates
Environment files
Application configuration
```

**Destination Hostinger VPS:**

```text
root@193.203.163.230
```

The recommended migration architecture is:

```text
                    AWS EC2
                       |
          +------------+-------------+
          |            |             |
          v            v             v
     Applications   PostgreSQL    MySQL
     /home/ubuntu     Dump          Dump
          |            |             |
          +------------+-------------+
                       |
                    rsync/scp
                       |
                       v
              Hostinger VPS
           193.203.163.230
                       |
        +--------------+---------------+
        |              |               |
        v              v               v
    Applications   PostgreSQL        MySQL
        |              |               |
        +--------------+---------------+
                       |
                       v
                    Nginx
                       |
                       v
                    Domains
```

---

# 2. Important Migration Rule

Do **not** copy the complete EC2 operating system using:

```bash
rsync -a / root@193.203.163.230:/
```

This is dangerous because an EC2 instance contains AWS-specific system configuration such as:

```text
/proc
/sys
/dev
/run
/etc/cloud
/etc/network
/var/lib/cloud
```

Instead migrate:

* Applications
* Databases
* Docker Compose files
* Docker volumes
* Environment files
* Nginx configuration
* SSL configuration
* Application configuration
* PM2 configuration
* Required runtime packages

---

# 3. Migration Phases

The migration should be performed in these phases:

```text
Phase 1   → Audit EC2
Phase 2   → Backup databases
Phase 3   → Backup applications
Phase 4   → Prepare Hostinger
Phase 5   → Transfer applications
Phase 6   → Transfer databases
Phase 7   → Install required software
Phase 8   → Restore databases
Phase 9   → Start applications
Phase 10  → Configure Nginx
Phase 11  → Configure SSL
Phase 12  → Test applications
Phase 13  → Change DNS
Phase 14  → Final verification
```

---

# 4. Source and Destination

## Source

```text
AWS EC2
```

Example:

```text
ubuntu@EC2_IP
```

## Destination

```text
root@193.203.163.230
```

Destination application directory:

```text
/home/ubuntu
```

---

# 5. Step 1 — Connect to EC2

From your local machine:

```bash
ssh -i YOUR_EC2_KEY.pem ubuntu@YOUR_EC2_IP
```

Example:

```bash
ssh -i CivilBook_Key_Pair.pem ubuntu@3.228.104.233
```

---

# 6. Step 2 — Check EC2 Server

Check OS:

```bash
lsb_release -a
```

Check CPU:

```bash
nproc
```

Check RAM:

```bash
free -h
```

Check disk:

```bash
df -h
```

Check `/home/ubuntu`:

```bash
ls -lah /home/ubuntu
```

Check directory sizes:

```bash
sudo du -sh /home/ubuntu/*
```

---

# 7. Step 3 — Check Running Services

## Docker

```bash
docker ps -a
```

Check images:

```bash
docker images
```

Check volumes:

```bash
docker volume ls
```

Check Docker networks:

```bash
docker network ls
```

---

## PM2

```bash
pm2 list
```

Check PM2 processes:

```bash
pm2 status
```

Check PM2 configuration:

```bash
pm2 ecosystem
```

---

## Nginx

```bash
sudo systemctl status nginx
```

Check complete configuration:

```bash
sudo nginx -T
```

Check enabled websites:

```bash
ls -lah /etc/nginx/sites-enabled/
```

Check available websites:

```bash
ls -lah /etc/nginx/sites-available/
```

---

## PostgreSQL

```bash
sudo systemctl status postgresql
```

List databases:

```bash
sudo -u postgres psql -c "\l"
```

List users:

```bash
sudo -u postgres psql -c "\du"
```

---

## MySQL

```bash
sudo systemctl status mysql
```

List databases:

```bash
sudo mysql -e "SHOW DATABASES;"
```

---

## Listening Ports

```bash
sudo ss -lntp
```

Example output:

```text
LISTEN 0 511 0.0.0.0:80
LISTEN 0 511 0.0.0.0:443
LISTEN 0 511 0.0.0.0:3000
LISTEN 0 511 0.0.0.0:5000
LISTEN 0 511 0.0.0.0:8000
LISTEN 0 511 127.0.0.1:5432
```

Record these ports because they will be needed on Hostinger.

---

# 8. Step 4 — PostgreSQL Backup

If PostgreSQL is being used, first list all databases:

```bash
sudo -u postgres psql -c "\l"
```

List users:

```bash
sudo -u postgres psql -c "\du"
```

Create a complete PostgreSQL backup:

```bash
sudo -u postgres pg_dumpall > /home/ubuntu/postgres_all.sql
```

Check the backup:

```bash
ls -lh /home/ubuntu/postgres_all.sql
```

You should see:

```text
postgres_all.sql
```

This backup contains:

* PostgreSQL users
* Roles
* Passwords
* Databases
* Permissions
* Schemas
* Tables
* Data
* Functions
* Other PostgreSQL objects

---

# 9. Alternative — Individual PostgreSQL Database Backup

For production migrations, you can also create separate backups.

List databases:

```bash
sudo -u postgres psql -t -c "SELECT datname FROM pg_database WHERE datistemplate = false;"
```

Example database:

```text
orderformdb
```

Backup:

```bash
sudo -u postgres pg_dump \
  -Fc \
  orderformdb \
  > /home/ubuntu/orderformdb.dump
```

Restore later using:

```bash
pg_restore
```

For multiple databases, individual dumps are often easier to manage.

---

# 10. Step 5 — MySQL Backup

Check if MySQL is installed:

```bash
mysql --version
```

List databases:

```bash
sudo mysql -e "SHOW DATABASES;"
```

Create complete backup:

```bash
sudo mysqldump \
  --all-databases \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  > /home/ubuntu/mysql_all.sql
```

Check:

```bash
ls -lh /home/ubuntu/mysql_all.sql
```

---

# 11. Step 6 — Backup `/home/ubuntu`

Create a backup archive:

```bash
sudo tar \
  --exclude='/home/ubuntu/.cache' \
  --exclude='/home/ubuntu/node_modules' \
  -czf /home/ubuntu/home-ubuntu-backup.tar.gz \
  /home/ubuntu
```

Check:

```bash
ls -lh /home/ubuntu/home-ubuntu-backup.tar.gz
```

This is an additional backup.

The actual migration should use `rsync`.

---

# 12. Step 7 — Check Environment Files

Find `.env` files:

```bash
find /home/ubuntu -type f -name ".env" -print
```

Also search for environment files:

```bash
find /home/ubuntu -type f \
  \( -name ".env" -o -name ".env.production" -o -name ".env.stage" \) \
  -print
```

Make sure these files are included in your migration.

Examples:

```text
/home/ubuntu/app/.env
/home/ubuntu/backend/.env
/home/ubuntu/frontend/.env
```

---

# 13. Step 8 — Check Git Repositories

Find Git repositories:

```bash
find /home/ubuntu -type d -name ".git" -print
```

Do not assume that Git repositories contain everything.

Important files such as:

```text
.env
uploads/
logs/
generated files/
configuration
```

may not be committed to Git.

Therefore, copy the actual application directories.

---

# 14. Step 9 — Prepare Hostinger VPS

Connect to Hostinger:

```bash
ssh root@193.203.163.230
```

Update packages:

```bash
apt update
apt upgrade -y
```

Create `/home/ubuntu`:

```bash
mkdir -p /home/ubuntu
```

Check disk:

```bash
df -h
```

Check RAM:

```bash
free -h
```

Check CPU:

```bash
nproc
```

---

# 15. Step 10 — Copy Applications Using rsync

This is the main application migration command.

Run this **from EC2**:

```bash
sudo rsync -avzP \
  --exclude='node_modules/' \
  --exclude='.cache/' \
  /home/ubuntu/ \
  root@193.203.163.230:/home/ubuntu/
```

Explanation:

```text
-a  = archive mode
-v  = verbose
-z  = compression
-P  = progress + resume partial files
```

The source:

```text
/home/ubuntu/
```

The destination:

```text
root@193.203.163.230:/home/ubuntu/
```

---

# 16. If the Transfer Gets Interrupted

Simply run the same command again:

```bash
sudo rsync -avzP \
  --exclude='node_modules/' \
  --exclude='.cache/' \
  /home/ubuntu/ \
  root@193.203.163.230:/home/ubuntu/
```

`rsync` will avoid retransferring files that are already synchronized.

This is one of the main reasons to use `rsync` instead of `scp`.

---

# 17. If You Want to Copy `node_modules`

Normally do **not** copy `node_modules`.

Instead:

```bash
cd /home/ubuntu/YOUR_APP
npm install
```

or:

```bash
npm ci
```

This is better because:

* OS-specific binaries are rebuilt
* dependencies are clean
* unnecessary files aren't transferred
* transfer size is much smaller

---

# 18. Step 11 — Verify Application Files

On Hostinger:

```bash
ls -lah /home/ubuntu
```

Check directory sizes:

```bash
du -sh /home/ubuntu/*
```

Check `.env`:

```bash
find /home/ubuntu -name ".env" -type f
```

Check application files:

```bash
find /home/ubuntu -maxdepth 2 -type f | head -100
```

---

# 19. Step 12 — Install Docker

On Hostinger:

```bash
curl -fsSL https://get.docker.com | sh
```

Enable Docker:

```bash
systemctl enable docker
systemctl start docker
```

Check:

```bash
docker --version
```

Check Compose:

```bash
docker compose version
```

---

# 20. Step 13 — Restore Docker Applications

Go to an application:

```bash
cd /home/ubuntu/YOUR_APP
```

Check files:

```bash
ls -lah
```

You may have:

```text
docker-compose.yml
.env
Dockerfile
backend/
frontend/
nginx/
```

Start:

```bash
docker compose up -d
```

Check:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs --tail=100
```

Follow logs:

```bash
docker compose logs -f
```

---

# 21. Docker Volumes

Check EC2 Docker volumes:

```bash
docker volume ls
```

Example:

```text
civilbook_postgres_data
civilbook_uploads
civilbook_logs
```

If important application data is stored in Docker volumes, **do not forget those volumes**.

Inspect a volume:

```bash
docker volume inspect VOLUME_NAME
```

Example:

```bash
docker volume inspect civilbook_uploads
```

Find its mount path:

```bash
docker volume inspect civilbook_uploads \
  --format '{{ .Mountpoint }}'
```

Example:

```text
/var/lib/docker/volumes/civilbook_uploads/_data
```

---

# 22. Backup Docker Volumes

For an important Docker volume:

```bash
docker run --rm \
  -v VOLUME_NAME:/source \
  -v /home/ubuntu:/backup \
  alpine \
  tar czf /backup/VOLUME_NAME.tar.gz -C /source .
```

Example:

```bash
docker run --rm \
  -v civilbook_uploads:/source \
  -v /home/ubuntu:/backup \
  alpine \
  tar czf /backup/civilbook_uploads.tar.gz -C /source .
```

Then your normal `rsync` transfers:

```text
/home/ubuntu/civilbook_uploads.tar.gz
```

to Hostinger.

---

# 23. Restore Docker Volume

Create volume:

```bash
docker volume create civilbook_uploads
```

Restore:

```bash
docker run --rm \
  -v civilbook_uploads:/destination \
  -v /home/ubuntu:/backup \
  alpine \
  tar xzf /backup/civilbook_uploads.tar.gz -C /destination
```

Verify:

```bash
docker volume inspect civilbook_uploads
```

---

# 24. Step 14 — Install PostgreSQL

On Hostinger:

```bash
apt update
apt install -y postgresql postgresql-contrib
```

Enable:

```bash
systemctl enable postgresql
```

Start:

```bash
systemctl start postgresql
```

Check:

```bash
systemctl status postgresql
```

---

# 25. Step 15 — Restore PostgreSQL

Check backup:

```bash
ls -lh /home/ubuntu/postgres_all.sql
```

Restore:

```bash
sudo -u postgres psql \
  -f /home/ubuntu/postgres_all.sql
```

Check databases:

```bash
sudo -u postgres psql -c "\l"
```

Check users:

```bash
sudo -u postgres psql -c "\du"
```

---

# 26. PostgreSQL Migration Verification

Test:

```bash
sudo -u postgres psql
```

Inside PostgreSQL:

```sql
\l
```

Check a database:

```sql
\c YOUR_DATABASE
```

List tables:

```sql
\dt
```

Check table count:

```sql
SELECT count(*)
FROM information_schema.tables
WHERE table_schema = 'public';
```

Exit:

```sql
\q
```

---

# 27. Step 16 — Install MySQL

Only if MySQL is being used:

```bash
apt update
apt install -y mysql-server
```

Start:

```bash
systemctl enable mysql
systemctl start mysql
```

Check:

```bash
systemctl status mysql
```

---

# 28. Restore MySQL

Check backup:

```bash
ls -lh /home/ubuntu/mysql_all.sql
```

Restore:

```bash
mysql < /home/ubuntu/mysql_all.sql
```

Check:

```bash
mysql -e "SHOW DATABASES;"
```

---

# 29. Step 17 — Install Node.js

Check your EC2 Node.js version first:

```bash
node -v
npm -v
```

Install the same major Node.js version on Hostinger.

For example, if EC2 uses Node 22:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
apt install -y nodejs
```

Check:

```bash
node -v
npm -v
```

---

# 30. Install PM2

```bash
npm install -g pm2
```

Check:

```bash
pm2 -v
```

Start application:

```bash
cd /home/ubuntu/YOUR_NODE_APP
```

If you have an ecosystem file:

```bash
pm2 start ecosystem.config.js
```

Otherwise:

```bash
pm2 start app.js --name my-app
```

Check:

```bash
pm2 list
```

Logs:

```bash
pm2 logs
```

Save:

```bash
pm2 save
```

Configure startup:

```bash
pm2 startup
```

PM2 will display a command. Run that command.

Then:

```bash
pm2 save
```

---

# 31. Step 18 — Python/Django Applications

Check Python version on EC2:

```bash
python3 --version
```

Install Python on Hostinger:

```bash
apt install -y python3 python3-pip python3-venv
```

Go to Django application:

```bash
cd /home/ubuntu/YOUR_DJANGO_APP
```

Create virtual environment:

```bash
python3 -m venv venv
```

Activate:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Check:

```bash
python manage.py check
```

Run migrations only if appropriate for your application:

```bash
python manage.py migrate
```

Collect static files:

```bash
python manage.py collectstatic --noinput
```

---

# 32. Step 19 — Fix `.env` Files

Check:

```bash
find /home/ubuntu -type f -name ".env"
```

Review:

```bash
cat /home/ubuntu/YOUR_APP/.env
```

Update database configuration.

Example PostgreSQL:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=YOUR_DATABASE
DB_USER=YOUR_USER
DB_PASSWORD=YOUR_PASSWORD
```

If your application previously used the EC2 private IP:

```env
DB_HOST=172.x.x.x
```

change it appropriately.

If PostgreSQL and the application are now on the same VPS:

```env
DB_HOST=127.0.0.1
```

is normally appropriate.

---

# 33. Step 20 — Install Nginx

On Hostinger:

```bash
apt update
apt install -y nginx
```

Start:

```bash
systemctl enable nginx
systemctl start nginx
```

Check:

```bash
systemctl status nginx
```

Test:

```bash
nginx -t
```

---

# 34. Nginx Configuration

Your existing EC2 configuration can be inspected with:

```bash
sudo nginx -T
```

Look for:

```text
server_name
proxy_pass
root
location
```

Example:

```nginx
server {
    listen 80;

    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Create:

```bash
nano /etc/nginx/sites-available/api.example.com
```

Enable:

```bash
ln -s /etc/nginx/sites-available/api.example.com \
      /etc/nginx/sites-enabled/
```

Test:

```bash
nginx -t
```

Reload:

```bash
systemctl reload nginx
```

---

# 35. Step 21 — SSL Certificates

Install Certbot:

```bash
apt install -y certbot python3-certbot-nginx
```

After DNS points to Hostinger:

```bash
certbot --nginx -d example.com
```

For API:

```bash
certbot --nginx -d api.example.com
```

Check certificates:

```bash
certbot certificates
```

Test renewal:

```bash
certbot renew --dry-run
```

For a clean migration, generating new certificates on Hostinger is generally preferable to copying `/etc/letsencrypt`.

---

# 36. Step 22 — Test Applications Before DNS Change

Check all containers:

```bash
docker ps
```

Check PM2:

```bash
pm2 list
```

Check Nginx:

```bash
nginx -t
```

Check ports:

```bash
ss -lntp
```

Test application:

```bash
curl http://127.0.0.1:3000
```

or:

```bash
curl http://127.0.0.1:5000
```

or:

```bash
curl http://127.0.0.1:8000
```

---

# 37. Step 23 — Test Nginx

```bash
curl -I http://127.0.0.1
```

Check Nginx logs:

```bash
tail -f /var/log/nginx/access.log
```

Error log:

```bash
tail -f /var/log/nginx/error.log
```

---

# 38. Step 24 — Test Hostinger Using Domain

Before changing DNS, you can test using the Host header.

Example:

```bash
curl -H "Host: api.example.com" \
  http://193.203.163.230
```

For HTTPS:

```bash
curl --resolve api.example.com:443:193.203.163.230 \
  https://api.example.com
```

This lets you test the new server before changing DNS.

---

# 39. Step 25 — DNS Migration

Once everything is tested, change your DNS records.

Before:

```text
api.example.com
        |
        v
AWS EC2
```

After:

```text
api.example.com
        |
        v
193.203.163.230
```

For an A record:

```text
Type: A
Name: api
Value: 193.203.163.230
```

Repeat for your other applications.

For example:

```text
apps.example.com
appsbackend.example.com
admin.example.com
api.example.com
```

---

# 40. Step 26 — Firewall

Check Hostinger firewall:

```bash
ufw status
```

If UFW is enabled:

```bash
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
```

Enable:

```bash
ufw enable
```

Check:

```bash
ufw status
```

---

# 41. PostgreSQL Remote Access

If your applications and PostgreSQL are on the same Hostinger VPS, you generally **do not need to expose PostgreSQL publicly**.

Prefer:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
```

Do not unnecessarily expose:

```text
5432
```

to the Internet.

If remote PostgreSQL access is genuinely required, configure `postgresql.conf` and `pg_hba.conf` carefully and restrict access to trusted IPs.

---

# 42. Step 27 — Check Application Logs

## Docker

```bash
docker logs CONTAINER_NAME --tail 200
```

Follow:

```bash
docker logs -f CONTAINER_NAME
```

## Docker Compose

```bash
docker compose logs --tail=200
```

## PM2

```bash
pm2 logs
```

## Nginx

```bash
tail -f /var/log/nginx/error.log
```

---

# 43. Step 28 — Verify Databases

PostgreSQL:

```bash
sudo -u postgres psql -c "\l"
```

MySQL:

```bash
mysql -e "SHOW DATABASES;"
```

Check PostgreSQL size:

```bash
sudo -u postgres psql -c "
SELECT datname,
       pg_size_pretty(pg_database_size(datname))
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
"
```

---

# 44. Step 29 — Compare EC2 and Hostinger

On EC2:

```bash
sudo -u postgres psql -c "
SELECT datname,
       pg_size_pretty(pg_database_size(datname))
FROM pg_database
ORDER BY datname;
"
```

Run the same on Hostinger:

```bash
sudo -u postgres psql -c "
SELECT datname,
       pg_size_pretty(pg_database_size(datname))
FROM pg_database
ORDER BY datname;
"
```

Compare database sizes.

For MySQL:

```bash
mysql -e "
SELECT table_schema,
       ROUND(SUM(data_length + index_length)/1024/1024,2) AS MB
FROM information_schema.tables
GROUP BY table_schema;
"
```

---

# 45. Final Migration Verification

Check Hostinger:

```bash
hostname
df -h
free -h
nproc
```

Check applications:

```bash
docker ps -a
pm2 list
```

Check databases:

```bash
sudo -u postgres psql -c "\l"
```

```bash
mysql -e "SHOW DATABASES;"
```

Check Nginx:

```bash
nginx -t
```

Check ports:

```bash
ss -lntp
```

Check services:

```bash
systemctl --type=service --state=running
```

---

# 46. Recommended Final Server Structure

After migration, your Hostinger server might look like:

```text
/home/ubuntu/
│
├── civilbook/
│   ├── backend/
│   ├── frontend/
│   ├── docker-compose.yml
│   └── .env
│
├── admin/
│   ├── backend/
│   ├── frontend/
│   └── .env
│
├── repair/
│   ├── backend/
│   ├── frontend/
│   └── .env
│
├── accountiez/
│   ├── backend/
│   ├── frontend/
│   └── .env
│
├── postgres_all.sql
├── mysql_all.sql
└── backups/
```

System services:

```text
/etc/nginx/
    ├── sites-available/
    └── sites-enabled/

/var/lib/postgresql/
/var/lib/mysql/

/var/lib/docker/
```

---

# 47. Recommended Migration Strategy for Production

Do **not** immediately shut down EC2.

Use this approach:

```text
                  EC2
                   |
                   | 1. Backup
                   |
                   v
              Hostinger
                   |
                   | 2. Restore
                   |
                   v
             Test everything
                   |
                   |
              DNS still EC2
                   |
                   v
            Final DB sync
                   |
                   v
             Stop writes
                   |
                   v
           Final DB backup
                   |
                   v
             Hostinger
                   |
                   v
             Start apps
                   |
                   v
             Change DNS
                   |
                   v
             Hostinger LIVE
```

This minimizes downtime.

---

# 48. Important: Final Database Sync

If your applications continue running on EC2 while you copy the database, the database can change during the migration.

For example:

```text
10:00 AM
Database dump
     |
     v
10:01 AM
New order created on EC2
     |
     v
10:05 AM
Restore dump to Hostinger
```

The new order from 10:01 AM would **not** be in the Hostinger database.

Therefore, for a production cutover:

1. Put applications into maintenance mode.
2. Stop application writes.
3. Take the final database dump.
4. Transfer the final dump.
5. Restore it on Hostinger.
6. Start applications on Hostinger.
7. Test.
8. Change DNS.

---

# 49. Final Cutover Example

On EC2:

```bash
# Stop applications

docker compose down
```

or:

```bash
pm2 stop all
```

Then PostgreSQL:

```bash
sudo -u postgres pg_dumpall > /home/ubuntu/final_postgres.sql
```

Copy:

```bash
rsync -avzP \
  /home/ubuntu/final_postgres.sql \
  root@193.203.163.230:/home/ubuntu/
```

On Hostinger:

```bash
sudo -u postgres psql \
  -f /home/ubuntu/final_postgres.sql
```

Start applications:

```bash
cd /home/ubuntu/YOUR_APP
docker compose up -d
```

or:

```bash
pm2 start ecosystem.config.js
```

Check:

```bash
docker ps
pm2 list
```

Then change DNS.

---

# 50. One-Command Application Transfer

The primary application transfer command is:

```bash
sudo rsync -avzP \
  --exclude='node_modules/' \
  --exclude='.cache/' \
  /home/ubuntu/ \
  root@193.203.163.230:/home/ubuntu/
```

---

# 51. One-Command PostgreSQL Backup

```bash
sudo -u postgres pg_dumpall \
  > /home/ubuntu/postgres_all.sql
```

---

# 52. One-Command MySQL Backup

```bash
sudo mysqldump \
  --all-databases \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  > /home/ubuntu/mysql_all.sql
```

---

# 53. Important Files to Migrate

Make sure you account for all of these:

```text
/home/ubuntu/
├── Application source
├── .env files
├── Docker Compose files
├── Dockerfiles
├── Uploads
├── User-generated files
├── Static files
├── PM2 ecosystem files
├── PostgreSQL dumps
├── MySQL dumps
├── Nginx configuration
├── SSL configuration
└── Application-specific configuration
```

Also check:

```text
/etc/nginx/
/etc/systemd/system/
/etc/cron.d/
/etc/crontab
/etc/letsencrypt/
```

You may have custom services or scheduled jobs there.

---

# 54. Check Cron Jobs

On EC2:

```bash
crontab -l
```

Root cron:

```bash
sudo crontab -l
```

Check system cron:

```bash
ls -lah /etc/cron.d/
```

Check:

```bash
cat /etc/crontab
```

If your applications have scheduled jobs, recreate them on Hostinger.

---

# 55. Check Systemd Custom Services

On EC2:

```bash
systemctl list-unit-files --type=service | grep enabled
```

Look for custom services:

```bash
ls -lah /etc/systemd/system/
```

If you have custom services, copy/recreate them on Hostinger.

After recreating:

```bash
systemctl daemon-reload
systemctl enable YOUR_SERVICE
systemctl start YOUR_SERVICE
```

---

# 56. Complete Migration Checklist

```text
[ ] Audit EC2
[ ] Check CPU/RAM/disk
[ ] Check applications
[ ] Check Docker
[ ] Check Docker volumes
[ ] Check PM2
[ ] Check Node.js
[ ] Check Python/Django
[ ] Check PostgreSQL
[ ] Check MySQL
[ ] Check Nginx
[ ] Check SSL
[ ] Check cron jobs
[ ] Check systemd services
[ ] Backup PostgreSQL
[ ] Backup MySQL
[ ] Backup Docker volumes
[ ] Backup /home/ubuntu
[ ] Prepare Hostinger
[ ] Install Docker
[ ] Install Node.js
[ ] Install PM2
[ ] Install Python
[ ] Install PostgreSQL
[ ] Install MySQL if required
[ ] Install Nginx
[ ] Transfer applications
[ ] Restore PostgreSQL
[ ] Restore MySQL
[ ] Restore Docker volumes
[ ] Configure .env files
[ ] Start Docker applications
[ ] Start PM2 applications
[ ] Start Django applications
[ ] Configure Nginx
[ ] Test Nginx
[ ] Test applications
[ ] Test databases
[ ] Test Docker
[ ] Test PM2
[ ] Test SSL
[ ] Final database sync
[ ] Stop EC2 applications
[ ] Start Hostinger applications
[ ] Change DNS
[ ] Verify production
[ ] Keep EC2 available as rollback
[ ] Decommission EC2 only after verification
```

---

# 57. Recommended Commands in Exact Order

### On EC2

```bash
# Audit
df -h
free -h
nproc
docker ps -a
docker volume ls
pm2 list
sudo ss -lntp
sudo -u postgres psql -c "\l"
sudo mysql -e "SHOW DATABASES;" 2>/dev/null

# PostgreSQL backup
sudo -u postgres pg_dumpall > /home/ubuntu/postgres_all.sql

# MySQL backup if applicable
sudo mysqldump \
  --all-databases \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  > /home/ubuntu/mysql_all.sql

# Transfer applications
sudo rsync -avzP \
  --exclude='node_modules/' \
  --exclude='.cache/' \
  /home/ubuntu/ \
  root@193.203.163.230:/home/ubuntu/
```

### On Hostinger

```bash
# Prepare server
apt update
apt upgrade -y

mkdir -p /home/ubuntu

# Docker
curl -fsSL https://get.docker.com | sh
systemctl enable docker
systemctl start docker

# Nginx
apt install -y nginx

# PostgreSQL
apt install -y postgresql postgresql-contrib
systemctl enable postgresql
systemctl start postgresql

# Restore PostgreSQL
sudo -u postgres psql \
  -f /home/ubuntu/postgres_all.sql

# Verify
sudo -u postgres psql -c "\l"

# Check applications
ls -lah /home/ubuntu

# Fix ownership
chown -R ubuntu:ubuntu /home/ubuntu
```

Then configure Node.js/PM2, Python/Django, Docker Compose, Nginx, SSL and DNS based on the applications actually present.

---

## Most important recommendation

**Do not terminate the EC2 immediately after the copy.** Keep it running until:

```text
Hostinger applications
        ↓
Database verified
        ↓
Docker verified
        ↓
Nginx verified
        ↓
SSL verified
        ↓
All domains tested
        ↓
Production traffic verified
        ↓
Backup confirmed
        ↓
Only then terminate EC2
```

This gives you a rollback server if something goes wrong during the migration.



========================================================================================================================================================================


# EC2 → Hostinger VPS Migration Guide

## 1. Current Files on Hostinger

Current location:

```bash
cd /home/ubuntu
pwd
```

Expected files:

```text
brokerage-client
brokerage-client2
home-ubuntu-backup.tar.gz
nginx-backup.tar.gz
letsencrypt-backup.tar.gz
postgres_all.sql
script.sh
user.sh
shubham-jewelry
```

---

## 2. Restore Nginx Configuration

First install Nginx if it is not installed:

```bash
sudo apt update
sudo apt install nginx -y
```

Restore the Nginx backup:

```bash
sudo tar -xzf /home/ubuntu/nginx-backup.tar.gz -C /
```

Verify:

```bash
sudo ls -la /etc/nginx/
```

Test the configuration:

```bash
sudo nginx -t
```

If the test is successful:

```bash
sudo systemctl restart nginx
sudo systemctl enable nginx
```

Check status:

```bash
sudo systemctl status nginx
```

---

## 3. Restore Let's Encrypt SSL Certificates

Restore the Let's Encrypt backup:

```bash
sudo tar -xzf /home/ubuntu/letsencrypt-backup.tar.gz -C /
```

Verify:

```bash
sudo ls -la /etc/letsencrypt/
```

Check certificates:

```bash
sudo certbot certificates
```

If Certbot is not installed:

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
```

Then:

```bash
sudo certbot certificates
```

Test Nginx:

```bash
sudo nginx -t
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

> **Important:** Do not immediately run `certbot --nginx` again if the existing certificates were successfully restored. First verify the existing certificates and Nginx configuration.

---

## 4. Restore PostgreSQL

Check PostgreSQL:

```bash
sudo systemctl status postgresql
```

If PostgreSQL is not installed:

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
```

Start and enable PostgreSQL:

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

### Restore Database Dump

The SQL dump is:

```text
/home/ubuntu/postgres_all.sql
```

Because the `postgres` user may not have permission to read files inside `/home/ubuntu`, copy the dump to `/tmp`:

```bash
sudo cp /home/ubuntu/postgres_all.sql /tmp/postgres_all.sql
```

Change ownership:

```bash
sudo chown postgres:postgres /tmp/postgres_all.sql
```

Set secure permissions:

```bash
sudo chmod 600 /tmp/postgres_all.sql
```

Restore:

```bash
sudo -u postgres psql -f /tmp/postgres_all.sql
```

### Verify Databases

```bash
sudo -u postgres psql -l
```

You should see all databases from the EC2 server.

---

## 5. Application Backup

The main application backup is:

```text
/home/ubuntu/home-ubuntu-backup.tar.gz
```

Before extracting it, inspect the contents.

```bash
tar -tzf /home/ubuntu/home-ubuntu-backup.tar.gz | head -100
```

Check for application files:

```bash
tar -tzf /home/ubuntu/home-ubuntu-backup.tar.gz | grep -E '(^|/)\.env$|docker-compose|Dockerfile|package.json|manage.py' | head -100
```

If the backup contains the expected `/home/ubuntu` applications, restore it:

```bash
sudo tar -xzf /home/ubuntu/home-ubuntu-backup.tar.gz -C /
```

Verify:

```bash
ls -la /home/ubuntu
```

---

## 6. Application Directories

Current applications/files include:

```text
/home/ubuntu/brokerage-client
/home/ubuntu/brokerage-client2
/home/ubuntu/shubham-jewelry
```

After restoring, check:

```bash
ls -la /home/ubuntu/
```

For each application, check its configuration:

```bash
cd /home/ubuntu/brokerage-client
ls -la
```

Look for:

```text
.env
Dockerfile
docker-compose.yml
package.json
requirements.txt
manage.py
```

depending on the application.

---

## 7. Fix Application Ownership

Make sure the Ubuntu user owns the application files:

```bash
sudo chown -R ubuntu:ubuntu /home/ubuntu
```

Verify:

```bash
ls -la /home/ubuntu
```

> If some application intentionally requires another owner, do not blindly change its ownership. Check its service configuration first.

---

## 8. Docker Installation

Check whether Docker is installed:

```bash
docker --version
```

Check Docker Compose:

```bash
docker compose version
```

If Docker is not installed:

```bash
sudo apt update
sudo apt install docker.io docker-compose-plugin -y
```

Enable Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Add Ubuntu user to Docker group:

```bash
sudo usermod -aG docker ubuntu
```

Log out and log back in for the group change to take effect.

Verify:

```bash
docker ps
```

---

## 9. Start Docker Applications

Go to the application directory:

```bash
cd /home/ubuntu/<application-directory>
```

Check files:

```bash
ls -la
```

If it contains `docker-compose.yml` or `compose.yml`:

```bash
docker compose up -d
```

Check containers:

```bash
docker ps
```

Check logs:

```bash
docker compose logs --tail=100
```

Follow logs:

```bash
docker compose logs -f
```

---

## 10. Check Environment Files

Check whether `.env` files were restored:

```bash
find /home/ubuntu -name ".env" -type f
```

For a specific application:

```bash
cd /home/ubuntu/<application-directory>
ls -la .env
```

Check database configuration carefully:

```bash
cat .env
```

Typical PostgreSQL settings:

```text
DB_HOST=localhost
DB_PORT=5432
DB_NAME=<database-name>
DB_USER=<database-user>
DB_PASSWORD=<database-password>
```

If the application runs inside Docker, `DB_HOST` may need to be the PostgreSQL container/service name instead of `localhost`.

---

## 11. Check PostgreSQL Users

List PostgreSQL users:

```bash
sudo -u postgres psql -c "\du"
```

List databases:

```bash
sudo -u postgres psql -c "\l"
```

Check a specific database:

```bash
sudo -u postgres psql -d <database-name>
```

---

## 12. Test PostgreSQL Connection

Test locally:

```bash
sudo -u postgres psql -c "SELECT version();"
```

Test a specific user:

```bash
psql -h localhost -U <database-user> -d <database-name>
```

If the application is connecting remotely, verify PostgreSQL configuration:

```bash
sudo nano /etc/postgresql/*/main/postgresql.conf
```

Check:

```text
listen_addresses = '*'
```

Then:

```bash
sudo nano /etc/postgresql/*/main/pg_hba.conf
```

Add an appropriate rule for your required network.

Restart PostgreSQL:

```bash
sudo systemctl restart postgresql
```

> For production, avoid allowing PostgreSQL from `0.0.0.0/0` unless there is a specific reason. Prefer restricting access to trusted IPs or private networks.

---

## 13. Nginx Configuration

Check available sites:

```bash
sudo ls -la /etc/nginx/sites-available/
```

Check enabled sites:

```bash
sudo ls -la /etc/nginx/sites-enabled/
```

Test configuration:

```bash
sudo nginx -t
```

View complete configuration:

```bash
sudo nginx -T
```

Restart:

```bash
sudo systemctl restart nginx
```

---

## 14. Check Nginx Listening Ports

```bash
sudo ss -lntp | grep nginx
```

Also check:

```bash
sudo ss -lntp
```

Typical configuration:

```text
80    HTTP
443   HTTPS
```

---

## 15. Check SSL Certificates

```bash
sudo certbot certificates
```

Check certificate files:

```bash
sudo ls -la /etc/letsencrypt/live/
```

Check certificate expiration:

```bash
sudo openssl x509 \
-in /etc/letsencrypt/live/<domain>/fullchain.pem \
-noout \
-dates
```

---

## 16. Test Domains

After DNS points to the Hostinger VPS, test:

```bash
curl -I http://your-domain.com
```

HTTPS:

```bash
curl -I https://your-domain.com
```

For backend health endpoint:

```bash
curl -i http://localhost/health
```

or:

```bash
curl -i https://your-backend-domain.com/health
```

---

## 17. Check Firewall

Check UFW:

```bash
sudo ufw status
```

If required:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Then:

```bash
sudo ufw status
```

Do **not** expose PostgreSQL publicly unless required.

---

## 18. Check Running Services

List services:

```bash
systemctl list-units --type=service --state=running
```

Check common services:

```bash
sudo systemctl status nginx
sudo systemctl status postgresql
sudo systemctl status docker
```

---

## 19. PM2 Applications

Check PM2:

```bash
pm2 list
```

If PM2 is installed:

```bash
pm2 status
```

Check logs:

```bash
pm2 logs
```

If the old server used PM2, make sure the applications are started again:

```bash
pm2 start <application>
```

Save the PM2 process list:

```bash
pm2 save
```

Enable startup:

```bash
pm2 startup
```

Run the command generated by `pm2 startup`.

---

## 20. Cron Jobs

Check Ubuntu user's cron:

```bash
crontab -l
```

Check root cron:

```bash
sudo crontab -l
```

Check system cron:

```bash
ls -la /etc/cron.d/
```

If the old EC2 server had important scheduled jobs, migrate them as well.

---

## 21. Check Disk Space

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Check large directories:

```bash
sudo du -sh /home/ubuntu/*
```

---

## 22. Check Memory and CPU

```bash
free -h
```

```bash
nproc
```

```bash
top
```

or:

```bash
htop
```

---

## 23. Check All Docker Containers

```bash
docker ps -a
```

Check Docker images:

```bash
docker images
```

Check volumes:

```bash
docker volume ls
```

Check Docker networks:

```bash
docker network ls
```

---

## 24. Important: Docker Volumes

If the old EC2 applications used Docker volumes for databases, uploads, or application data, copying only the application source code is **not enough**.

Check the old backup contents and Docker configuration for:

```text
volumes:
    postgres_data:
    uploads:
    logs:
```

If important Docker volumes were used, migrate their data separately.

---

## 25. DNS Migration

After everything works on the Hostinger VPS, update DNS records.

For example:

```text
app.example.com       → Hostinger VPS IP
api.example.com       → Hostinger VPS IP
www.example.com       → Hostinger VPS IP
```

Check DNS:

```bash
dig +short app.example.com
```

or:

```bash
nslookup app.example.com
```

The result should point to the Hostinger VPS IP.

---

## 26. Final Nginx Test

Run:

```bash
sudo nginx -t
```

Expected:

```text
syntax is ok
test is successful
```

Then:

```bash
sudo systemctl reload nginx
```

---

## 27. Final PostgreSQL Test

```bash
sudo systemctl status postgresql
```

Then:

```bash
sudo -u postgres psql -c "\l"
```

Verify all required databases exist.

---

## 28. Final Application Test

Check containers:

```bash
docker ps
```

Check PM2:

```bash
pm2 status
```

Check ports:

```bash
sudo ss -lntp
```

Test applications:

```bash
curl -I http://localhost
```

Test HTTPS:

```bash
curl -I https://your-domain.com
```

---

# Migration File Summary

You currently have:

```text
/home/ubuntu/
├── nginx-backup.tar.gz
├── letsencrypt-backup.tar.gz
├── postgres_all.sql
├── home-ubuntu-backup.tar.gz
├── brokerage-client/
├── brokerage-client2/
├── shubham-jewelry/
├── script.sh
└── user.sh
```

Their purpose:

| File                        | Purpose                                            |
| --------------------------- | -------------------------------------------------- |
| `nginx-backup.tar.gz`       | Nginx configuration                                |
| `letsencrypt-backup.tar.gz` | SSL certificates and Let's Encrypt configuration   |
| `postgres_all.sql`          | PostgreSQL databases, users, roles and related SQL |
| `home-ubuntu-backup.tar.gz` | `/home/ubuntu` application/data backup             |
| `script.sh`                 | Migration/server script                            |
| `user.sh`                   | User/server setup script                           |

---

# Recommended Migration Order

```text
1. Install required packages
        ↓
2. Restore PostgreSQL
        ↓
3. Restore application files
        ↓
4. Restore Docker / Docker volumes
        ↓
5. Restore .env/configuration
        ↓
6. Restore Nginx
        ↓
7. Restore Let's Encrypt
        ↓
8. Start applications
        ↓
9. Configure PM2/systemd/cron
        ↓
10. Test applications locally
        ↓
11. Update DNS
        ↓
12. Test HTTPS
        ↓
13. Monitor logs and applications
```

---

# Important Safety Checks

Do **not** run:

```bash
chmod -R 777 /home/ubuntu
```

Do **not** expose PostgreSQL publicly unless necessary.

Do **not** delete the EC2 server immediately after migration.

Keep the EC2 server available until you have verified:

```text
✓ Applications working
✓ PostgreSQL data verified
✓ Nginx working
✓ HTTPS working
✓ All domains working
✓ Docker containers working
✓ Uploaded files present
✓ Cron jobs working
✓ PM2/systemd services working
✓ Application logs working
```

Only after all of these are verified should the old EC2 resources be decommissioned.
