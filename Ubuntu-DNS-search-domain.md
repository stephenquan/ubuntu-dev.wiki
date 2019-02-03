The following example shows how to set [contoso.com](https://en.wikipedia.org/wiki/Contoso) as a your Ubuntu DNS Domain.

```bash
sudo vim /etc/systemd/resolved.conf
```

```diff
[Resolve]
#DNS=
#FallbackDNS=
-#Domains=
+Domains=contoso.com
#LLMNR=no
#MulticastDNS=no
#DNSSEC=no
#Cache=yes
#DNSStubListener=yes
```

```
sudo systemd-resolved restart
```

References:
 - [Ask Ubuntu: How do I configure the search domain correctly?](http://askubuntu.com/a/1086099/327700)