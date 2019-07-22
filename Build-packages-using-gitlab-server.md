# Local gitlab server

Grab a pre-configured [GitLab Community Edition VM](https://bitnami.com/stack/gitlab).

* Import the image to VirtualBox and start VM
```
vboxmanage import bitnami-gitlab-10.8.3-0-linux-debian-9-x86_64.ova
vboxmanage startvm bitnami-gitlab
```
* Login to console and enable SSH
```
rm -f /etc/ssh/renamed_sshd_not_to_be_run
systemctl enable ssh
systemctl start ssh
```
* Enable IP as CN in SSL certificate (x509)
```
vim /etc/ssl/openssl.cnf
 
[ v3_ca ]
subjectAltName=IP:10.1.12.4 <---- Add this line. 10.1.12.4 is your GitLab server IP.
```
* Create self-signed certificate for IP address
```
cd /etc/gitlab/ssl/
mkdir bak
mv server.* bak
openssl req -x509 -nodes -days 3650 -newkey rsa:4096 -keyout /etc/gitlab/ssl/server.key -out /etc/gitlab/ssl/server.crt
openssl dhparam -out /etc/gitlab/ssl/dhparam.pem 4096
gitlab-ctl restart
```
* Install gitlab runner on a build server (separate from gitlab server) 
[docs@gitlab.com](https://docs.gitlab.com/runner/install/index.html)
```
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | sudo bash
sudo yum update
sudo yum install gitlab-runner -y
```
* Register gitlab runner 
[docs@gitlab.com](https://docs.gitlab.com/runner/register/index.html)
```
gitlab-runner register
```