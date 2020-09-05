# Dbab Slim -- Dbab without DHCP and squid

Dbab not just has to to be a SOHO server, it can slim down to just do ads filtering for you box as well. I.e., for your laptop that you'd use anywhere, or your VMs in Azure or other cloud hosting environments. 

## Case 1, for VM in Azure

The Ubuntu VM provided in Azure already has `DNSMasq` installed, so to use `dbab`'s ads filtering, it is just a matter of installing and configuring `dbab`, which as we can see from the following, quite simple. 

