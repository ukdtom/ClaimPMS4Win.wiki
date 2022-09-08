**Note: The ClaimIt project currently supports IPv4 addresses only!**

## IP Address

In order to claim a Plex Media Server (PMS), both the server itself, as well as the workstation or NAS trying to claim it, must be on the same subnet and using a Private Network IP Address.

This means, that both your Plex Media Server (PMS) as well as the workstation or NAS it is running on, must have an IP Address within the following ranges.

**RFC1918 specification for local LAN (Private) Addresses**

|Subnet Size|IP Address Range|Number Of Addresses|
|---|---|---|
|24-bit block|**10.0.0.0** -  to - **10.255.255.255**|16,777,216|
|20-bit block|**172.16.0.0** - to - **172.31.255.255**|1,048,576|
|16-bit block|**192.168.0.0** - to - **192.168.255.255**|65,536|



If your IP Address does not fall within the above address ranges, or you are running IPv6, then you **MUST** run ClaimIt on the PMS server itself and use **127.0.0.1** as the IP Address, when prompted.

### **Subnet**

In general, if you access your router settings using EG: `192.168.0.1`, then all devices in your network must have an IP Address that starts with `192.168.0.x`, where x is a different number for each device.

If all of your devices start with the same IP address, then it means that all of your devices are on the same subnet.

If for example, you had one device with an IP address of `192.168.1.22` and all other devices in your network had an IP address of `192.168.0.x`, then that one device is NOT on the same subnet.

## General Networking

If your network is unable to properly communicate with the WWW then you cannot expect PMS to function correctly. There are many facets to networking and having a working connection on one device is NOT an indicator of a fully working network connection.

You need to make sure that your workstation or NAS can communicate on all IP addresses and ports and not just some of them. This is not an easy task and unfortunately, there are few tests available to verify that all connections are indeed functioning.

At best, the most you can do is to reboot your modem/router and all devices connected to it, including any wireless devices. This ensures that your DNS cache is refreshed and hopefully, free from errors.

And remember, the authors of **ClaimIt** and **Plex**, are **NOT** responsible for the health and configuration of your network.

## Additional Error Messages

If you receive an error message that is not listed here, then please visit [ClaimIt Issues](https://github.com/ukdtom/ClaimIt/issues) and submit an issue, thanks.