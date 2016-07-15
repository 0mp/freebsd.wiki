# No Internet connection:

* https://geekflare.com/no-internet-connection-from-vmware-with-centos-7/

# Static IP for Host-only VM network

* http://bingobo.info/blog/recipes/how-to-set-up-static-ip-for-centos-in-virtualbox.jsp
* https://www.centos.org/docs/5/html/5.1/Deployment_Guide/s1-networkscripts-files.html

# Build audit-userspace (in progress)

## Get the source code

### Git
```
git clone https://github.com/linux-audit/audit-userspace
```

### Release
```
curl -O http://people.redhat.com/sgrubb/audit/audit-2.6.5.tar.gz
```

## Install
```
yum install autoconf automake libtool tcp_wrappers-devel
```

### Reference to install fixes
* https://workonlinux.wordpress.com/2012/09/12/checking-for-libwrap-configure-error-libwrap-missing/


