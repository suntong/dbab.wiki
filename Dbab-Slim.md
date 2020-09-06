# Dbab Slim -- Dbab without DHCP and Squid

Dbab not just has to be a [SOHO server](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish), it can slim down to just do merely ads filtering for you box as well. I.e., for your laptop that you'd use anywhere, or your VMs in Azure or other cloud hosting environments, to enjoy an Ads-Free-Browsing experience. 

## Case 1, for VM in Azure

The Ubuntu VM provided in Azure already has `DNSMasq` installed, so to use `dbab`'s ads filtering, it is just a matter of installing and configuring `dbab`. The whole steps, which as we can see from the following sections, are quite simple and straightforward. 

Here is my Ubuntu VM:

```sh
$ lsb_release -a 
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 18.04.1 LTS
Release:        18.04
Codename:       bionic
```

and here are part of the DNS related packages installed:

```
ii dns-root-data  all DNS root data including root zone and DNSSEC key
ii dnsmasq  all Small caching DNS proxy and DHCP/TFTP server
ii dnsmasq-base  amd64 Small caching DNS proxy and DHCP/TFTP server
ii dnsutils  amd64 Clients provided with BIND
```

Let's start from here. 

All the following assumed done as `root`, after `sudo su -`.

Debian has the [latest version of `dbab`](https://tracker.debian.org/pkg/dbab), if you are using Ubuntu but it's version is not the latest, us the following PPA for the installation repo instead:

`add-apt-repository -y ppa:suntong001/ppa`

## Installing `dbab`

<details>
<summary>
apt-get install -y dbab
</summary>

```shell
$ apt-get install -y dbab
The following NEW packages will be installed:
  dbab
0 upgraded, 1 newly installed, 0 to remove.
Need to get 21.8 kB of archives.
After this operation, 68.6 kB of additional disk space will be used.
Get:1 http://ppa.launchpad.net/suntong001/ppa/ubuntu bionic/main amd64 dbab all 1.5.01-2 [21.8 kB]
Fetched 21.8 kB in 0s (94.3 kB/s)
Selecting previously unselected package dbab.
(Reading database ... 150082 files and directories currently installed.)
Preparing to unpack .../archives/dbab_1.5.01-2_all.deb ...
Unpacking dbab (1.5.01-2) ...
Processing triggers for ureadahead (0.100.0-20) ...
Setting up dbab (1.5.01-2) ...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  121k    0  121k    0     0   191k      0 --:--:-- --:--:-- --:--:--  191k
File /etc/dnsmasq.d/dbab-map.adblock.conf updated.
File /etc/dnsmasq.d/dbab-map.trashsites.conf updated.
Created symlink /etc/systemd/system/multi-user.target.wants/dbab.service -> /lib/systemd/system/dbab.service.
Processing triggers for systemd (237-3ubuntu10.38) ...
Processing triggers for man-db (2.8.3-2) ...
Processing triggers for ureadahead (0.100.0-20) ...
```

</details>


## Configuring `dbab`

<details>
<summary>(Click to expand)
<ul>
  <li>Set some custom variables</li>
  <li>Do the configuration</li>
</ul>
</summary>

```shell
# - Set some custom variables

# my FQDN
server_domain=eastus.cloudapp.azure.com

server_hostname_r=`hostname`

server_ip_r=`hostname -i`
server_ip_v=127.0.0.1

# - Do the configuration

cp -v /usr/share/doc/dbab/dbab-dnsmasq.DNS.conf /etc/dnsmasq.d
echo $server_ip_r $server_hostname_r.$server_domain $server_hostname_r | tee /etc/dnsmasq.hosts
echo $server_ip_v | tee /etc/dbab/dbab.addr
ln -vs /usr/sbin/dbab-get-list /etc/cron.monthly/

mv -v /etc/resolv.conf /tmp
printf 'nameserver 127.0.0.1\ndomain '$server_domain'\nsearch '$server_domain'\n' > /etc/resolv.conf.good; cat /etc/resolv.conf.good > /etc/resolv.conf

# restart dnsmasq
systemctl restart dnsmasq.service

```

</details>

Note, `server_ip_r` and `server_ip_v` are inherited from the [dual-IP configuration](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish), and represent the real and virtual IP of the host.

That should be it, about `dbab` configuration. 

### Disable systemd-resolve

If you have systemd-resolve running, like in Azure VM, you need to disable it for `dnsmasq` to work.

<details>
<summary>
Disable systemd-resolve
</summary>

```sh
$ lsof -i :53
COMMAND   PID            USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
systemd-r 862 systemd-resolve   12u  IPv4  26019      0t0  UDP localhost:domain 
systemd-r 862 systemd-resolve   13u  IPv4  26020      0t0  TCP localhost:domain (LISTEN)

systemctl status systemd-resolved.service
systemctl stop systemd-resolved.service
systemctl disable systemd-resolved.service
systemctl status systemd-resolved.service


systemctl restart dnsmasq.service

$ lsof -i :53
COMMAND    PID    USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
dnsmasq 108208 dnsmasq    4u  IPv4 4825156      0t0  UDP 172.17.0.1:domain 
dnsmasq 108208 dnsmasq    5u  IPv4 4825157      0t0  TCP 172.17.0.1:domain (LISTEN)
dnsmasq 108208 dnsmasq    6u  IPv4 4825158      0t0  UDP 172.20.0.1:domain 
dnsmasq 108208 dnsmasq    7u  IPv4 4825159      0t0  TCP 172.20.0.1:domain (LISTEN)
. . .
```

</details>

### Disable web server

If you have a web server, like in Azure VM, you need to disable it for `dbab` to work (if you do need to keep the web server, you need to use the [dual-IP configuration](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish)). Here is how, using Azure's `lighttpd` as an example:

```sh
$ lsof -i :80
COMMAND   PID     USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
lighttpd 1442 www-data    4u  IPv4  32220      0t0  TCP *:http (LISTEN)

systemctl status lighttpd.service
systemctl stop lighttpd.service
systemctl disable lighttpd.service
systemctl status lighttpd.service
```


## Run and test `dbab`

Run `dbab`:

```sh
systemctl restart dbab.service
systemctl status dbab.service
```

Test `dbab`

```sh
dig +short $server_hostname_r

head /etc/dnsmasq.d/dbab-map.adblock.conf

dig 101com.com
dig +short 101com.com doubleclick.net ads.yahoo.com

curl -s --dump-header - $server_ip_v
curl -s --dump-header - 101com.com
curl -s --dump-header - 101order.com/any/path/to/order/item

```

<details>
<summary>
Sample Execution Output
</summary>

```shell
$ dig +short $server_hostname_r
10.0.0.4

$ head /etc/dnsmasq.d/dbab-map.adblock.conf
# generated by dbab-get-list -- DO NOT EDIT
address=/1-1ads.com/127.0.0.1
address=/101com.com/127.0.0.1
address=/101order.com/127.0.0.1
. . . 

$ dig 101com.com
. . . 
;; ANSWER SECTION:
101com.com.             0       IN      A       127.0.0.1
. . . 
;; Query time: 5 msec
;; SERVER: 127.0.0.1#53(127.0.0.1)
. . . 

$ dig +short 101com.com doubleclick.net ads.yahoo.com
127.0.0.1
127.0.0.1
127.0.0.1

$ curl -s --dump-header - $server_ip_v
HTTP/1.0 200 OK
Server: dbab/v1.5
Connection: close
Cache-Control: public, max-age=31536000
Content-type: image/gif
Content-length: 43

$ curl -s --dump-header - 101com.com
HTTP/1.0 200 OK
Server: dbab/v1.5
Connection: close
Cache-Control: public, max-age=31536000
Content-type: image/gif
Content-length: 43

$ curl -s --dump-header - 101order.com/any/path/to/order/item
HTTP/1.0 200 OK
Server: dbab/v1.5
Connection: close
Cache-Control: public, max-age=31536000
Content-type: image/gif
Content-length: 43
```

</details>


## Reason I'm doing for my Azure VM

I'm using the headless chrome [`puppeteer`](https://github.com/puppeteer/puppeteer) to screenshot web pages periodically. It was working pretty well until [stockcharts.com](https://stockcharts.com/h-sc/ui?s=$TRAN) decided to put in ads a few weeks ago.

If you take a look at the [source code of the ads](https://stockcharts.com/h-sc/ui?s=$TRAN), you might agree with me that trying to get rid of the ads with [`puppeteer`](https://github.com/puppeteer/puppeteer) itself would be an arduous job, something that would take me for days for its difficulties. Then I thought of my `dbab`, and after just several minutes --

Voila!, no ads any more!!

<details>
<summary>
<span style="font-size:160%;color:green">Enjoy Ads Free Browsing</span>
</summary>

**Before:**

![](https://img.vim-cn.com/1f/70b80cf2fd172eecf5f8aa0693393209ca9472.png)

**After:**

![](https://img.vim-cn.com/91/2c4ebdd73c6c4eb063fcf462a4d485fa6b5d2b.png)

</details>
