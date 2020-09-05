# Dbab Slim -- Dbab without DHCP and Squid

Dbab not just has to be a SOHO server, it can slim down to just do ads filtering for you box as well. I.e., for your laptop that you'd use anywhere, or your VMs in Azure or other cloud hosting environments. 

## Case 1, for VM in Azure

The Ubuntu VM provided in Azure already has `DNSMasq` installed, so to use `dbab`'s ads filtering, it is just a matter of installing and configuring `dbab`, which as we can see from the following, quite simple. 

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

## Installing `dbab`

