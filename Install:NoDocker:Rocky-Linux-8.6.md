**Installing Without Docker on Rocky Linux 8.6**

The process will be very similar on any RHEL variant.

**Steps (as root)**

```
dnf install -y redis

systemctl enable redis.service
systemctl start redis.service

useradd 12jtc
su - 12jtc

wget https://nodejs.org/dist/v20.4.0/node-v20.4.0-linux-x64.tar.gz
tar -zxvf node-v20.4.0-linux-x64.tar.gz

export PATH=~/node-v20.4.0-linux-x64/bin:$PATH

git clone https://github.com/12joan/twitter-client.git

cd twitter-client
npm install

exit

nano -w /etc/systemd/system/12jtc.service
## BEGIN
[Unit]
Description=12Joan Twitter-Client
After=syslog.target
After=network.target

[Service]
Type=simple

# set user and group
User=12jtc
Group=12jtc

# configure location
WorkingDirectory=/home/12jtc/twitter-client
ExecStart=/bin/bash -c "PATH=~/node-v20.4.0-linux-x64/bin:$PATH NODE_ENV=production exec ts-node /home/12jtc/twitter-client/src/server.ts"

Restart=always
RestartSec=15

[Install]
WantedBy=multi-user.target
## END

systemctl enable 12jtc.service
systemctl start 12jtc.service
```

