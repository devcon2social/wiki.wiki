## Roaming 

If you have a data subscription in Europe or US, this is the easiest and censorship-free, but terribly expensive.  Keep it as an option for cases of emergency.

## Local sim-cards

At the airport, the author saw several stands where they sold data SIM cards.  Do not jump onto the first one you encounter, that will probably be the most expensive option ;-).

A China Unicom simcard for either 2 Gigabyte or 1 GigaByte + 100 minutes calling, will set you back only 150 RMB.  Note: passport registration is required.  Additionally, the local number will help you to get access to the many free wifi hotspots that require a local phone number to sign up.

Simcards issued in Hong Kong are rumored to work in mainland China as well, and to give you censorship-free internet access. You need to pass by Hong Kong first however, or have someone get the card for you.

## Connectivity/Great Firewall

Several services are not accessible via local wifi or 3G/4G provided by mainland telcos.  You can get access still via a VPN, often however on a lower bandwidth.  Prepare by setting up several alternatives on your devices:
* Freedome VPN by F-secure has a 5-day trial period (sign up for that)
* ExpressVPN works great, even if you install it when already in Shanghai. About 12$/month. Accept BTC

An other option is to install shadowsocks on your own server (but make sure that server is reachable in the first place!)

Another option is `ssh -D 8765 me@somemachine.com` which starts a SOCKS5 server, on `localhost:8765`, you can then setup your system to use this proxy. On Mac, go to network settings, advanced, select the proxy. Be sure to add the machine to the proxy exceptions. Then also change the DNS server to, say `8.8.8.8` (Google's). Instead of the hostname, you might want to use IP's (to avoid the DNS lookup and related issues).

That being said, shadowsocks works much better and is easy to setup if you have some reachable VM somewhere.