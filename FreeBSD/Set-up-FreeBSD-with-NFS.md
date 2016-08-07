# Assumptions

- I use an ancient Hasee Q540S 32-bit laptop with FreeBSD 10.3 i386 installed.

# Steps

## Build FreeBSD from source

1. Get the FreeBSD source code. I'll call the root directory of our local source code copy `freebsdsrc/`.

 ```sh
 git clone https://github.com/freebsd/freebsd freebsdsrca
 ```

2. Go to the directory with the source code.

 ```sh
 cd freebsdsrc
 ```

3. Go to the directory with the kernel's configuration code.

 ```sh
 cd sys/i386/conf
 ```

4. Get a copy of the **GENERIC** kernel (I'll call my copy _UFFIE_). It will be the base for our customisations.

 ```sh
 cp GENERIC UFFIE
 ```

5. Find out what's the number of the processors<sup>[1]</sup> you have:

 ```sh
 sysctl hw.ncpu
 ```

 I got

 >  ```
 >  hw.ncpu: 1
 >  ```

 Let's set the `$NUMBER_OF_PROCESSORS` environmental variable then:

 ```sh
 export $NUMBER_OF_PROCESSORS=$(sysctl hw.ncpu | tr -d 'a-z.: ')
 ```

6. Go to the `freebsdsrc/` directory and build the world:

 ```sh
 sudo make -j$NUMBER_OF_PROCESSORS buildworld KERNCONF=UFFIE -DNO_CLEAN
 ```

 _Estimated time: 8 hours._

7. Now it is time to build the kernel:

 ```sh
 sudo make -j$NUMBER_OF_PROCCESORS buildkernel KERNCONF=UFFIE -DNO_CLEAN
 ```

 _Estimated time: 2 hours._

8. Let's configure the destination directory for the root file system of
your new FreeBSD. I chose the `/usr/home/0mp/UFFIE`.
Just add the following lines to `/etc/src.conf` to set it up:

 ```
 .if ${KERNCONF} == "UFFIE"
     DESTDIR?=/usr/home/0mp/UFFIE
     MODULES_OVERRIDE=md ufs
 .endif
 ```

 _Remember to use spaces not tabs if you wish to indent the code._

9. Create the root file system now:

 ```sh
 sudo make distrib-dirs KERNCONF=UFFIE
 ```

 _Estimated time: a few secods._

 ```sh
 sudo make distribution KERNCONF=UFFIE
 ```

 _Estimated time: 3 minutes._

10. Now it's time to install the world and the kernel.

 ```sh
 sudo make installworld KERNCONF=UFFIE
 ```

 _Estimated time: 5 minutes._

 ```sh
 sudo make installkernel KERNCONF=UFFIE
 ```

 _Estimated time: a few secods._


11. Done. Now it's time to configure you VirtualBox.


## Configure VirtualBox

This part is covered by [the oshogbo's tutorial] in the
**VIRTUALBOX CONFIGURATION** section.

The only important information for the sake of this tutorial are:

- I use only one network adapter.
 - It is attached to a **Host-only Adapter** named _vboxnet0_.
 - The **Adapter Type** is _PCnet-FAST III (Am79C973)_.
 - The **Promiscous Mode** is set to _Allow All_.
 - The **MAC Address** is _08002722A964_.
 - The **Cabel Connected** option is checked.
- When it comes to the **System** > **Motherboard** settings:
 - **Chipset** is set to _ICH9_.


## Set up TFTP server

1. Enable TFTP.

 Uncomment the

 ```
 tftp dgram udp wait root /usr/libexec/tftpd tftpd -l -s /tftpboot
 ```

 line from the `/etc/inted.conf` file.

 Edit it so that `/tftpboot` points to your kernel's root directory. In my case the line looks like this:

 ```
 tftp    dgram   udp     wait    root    /usr/libexec/tftpd      tftpd -l -s /usr/home/0mp/UFFIE
 ```

2. Add `inetd_enable="YES"` to `/etc/rc.conf` and restart the service:

 ```sh
 service inetd restart
 ```

3. Now let's get a copy of `pxeboot`.

 ```sh
 sudo cp /boot/pxeboot /usr/home/0mp/UFFIE/boot/pxeboot
 ```

4. Test if everything is working fine. Run:

 ```sh
 tftp localhost
 ```

 Now in type `get boot/pxeboot` in the tftp prompt. You should get a message similar to:

 > `Received 268289 bytes during 0.1 seconds in 526 blocks`

 See FAQ if you've got `pxeboot` files scattered around the system.


## Set up NFS server

My **uffie** machines will be assigned the 192.168.56.103 IP address.

1. Add this line to the `/etc/exports` file:

 ```sh
 /usr/home/0mp/UFFIE -alldirs -maproot=0 -network 192.168.56.0 -mask 255.255.255.0
 ```

2. Add this line to `/etc/rc.conf`:

 ```
 nfs_server_enable="YES"
 nfs_client_enable="YES"
 ```

 _Disclaimer: The second line might be redundant. I do not know yet._

3. Restart the NFS server:

 ```sh
 service nfsd restart
 ```

4. Check if everything is working fine. Run

 ```sh
 showmount -e
 ```

 You should get an input like:

 > ```
 >  Exports list on localhost:
 >  /usr/home/0mp/UFFIE                192.168.56.0
 >  ```

 **Warning!** <strike>It doesn't seem to work for me yet.</strike>
 I recklessly copy-pasted oshogbo's network configuration (`-network 192.168.56`)
 in `/etc/exports`; it should be `-network 192.168.56.0`.

5. Set up what and where to mount. Add the following line to `/usr/home/0mp/UFFIE/etc/fstab`:

 ```
 192.168.56.1:/usr/home/0mp/UFFIE / nfs rw 0 0
 ```

6. Set up `loader.conf` and `rc.conf`.

 Add the following lines to `/usr/home/0mp/UFFIE/boot/loader.conf`:

 ```
 autoboot_delay="3"
 beastie_disable="YES"
 ```

 Add the following lines to `/usr/home/0mp/UFFIE/etc/rc.conf`:

 ```
 sshd_enable="YES"
 sendmail_enable="NO"
 sendmail_submit_enable="NO"
 sendmail_outbound_enable="NO"
 sendmail_msp_queue_enable="NO"
 cron_enable="NO"
 devd_enable="NO"
 ```

7. Add the following line to `/etc/hosts.allow`. Change it to fit your
configuration.

 ```
 ALL : 192.168.56.0/255.255.255.0 : allow
 ```

 I am not sure if it is necessary though.

## Configure a DHCP server

This part is covered in detail by [the oshogbo's tutorial] in the
**DHCP SERVER** section.

Here's a quick summary:

1. Install `isc-dhcpd`. For example: `pkg install isc-dhcp43-server`.
2. Modify `/usr/local/etc/dhcpd.conf` to suit your needs. Here's mine
configuration:

 ```
 default-lease-time 600;
 max-lease-time 7200;

 ddns-update-style none;

 # You set the subnet and mask the same as in /etc/exports.
 subnet 192.168.56.0 netmask 255.255.255.0 {
   authoritative;
   use-host-decl-names on;
   option subnet-mask 255.255.255.0;
   option broadcast-address 192.168.56.255;

   host uffie {
     hardware ethernet 08:00:27:22:A9:64;

     # The fixed IP address assigned to the virtual machine.
     fixed-address 192.168.56.103;

     # The path to the boot loader relative to the option root-path below.
     filename "boot/pxeboot";

     # The IP address that provides the NFS.
     next-server 192.168.56.1;

     # The path to the root directory over the NFS.
     option root-path "/usr/home/0mp/UFFIE/";
   }
 }
 ```

3. Add these lines to `/etc/rc.conf`:

 ```
 dhcpd_enable="YES"
 dhcpd_ifaces="vboxnet0"
 ```

4. Start the DHCP deamon:

 ```sh
 service isc-dhcpd restart
 ```


## Start the virtual machine!

Start your machine in VirtualBox.

From my experience:

* The boot process might freeze when you see something similar to

 > ```
 > NFS ROOT: 192.168.56.1:/usr/home/0mp/UFFIE/
 > ```

 In my case I had to leave it for 3 hours (_sic!_) to be able to login.

# FAQ

1. Why do I have so many `pxeboot` files scattered around?

 Whenever you do this to test whether your NFS is bootable:

 1. Run `tftp localhost`.
 2. Enter `get boot/pxeboot` when prompted by `tftp`.
 3. You should get a message like this:

   > ```
   > Received 333825 bytes during 0.0 seconds in 655 blocks
   > ```

 You actually save a copy of the `pxeboot` file in the current
 working director when you do this. Hence the presence of those
 `pxeboot` files all over your system.

2. Here's my NFS related section in `/etc/rc.conf`:

 ```
 inetd_enable="YES"
 rpcbind_enable="YES"
 nfs_server_enable="YES"
 nfs_client_enable="YES"
 mountd_enable="YES"
 mountd_flags="-r"
 dhcpd_enable="YES"
 dhcpd_ifaces="vboxnet0"
 ```

# Resources

1. [How to find out the number of CPU's on FreeBSD?][1]
2. [FreeBSD diskless on VirtualBox.][the oshogbo's tutorial]
3. [FreeBSD Development for Smarties: The quest for a better kernel development environment.](https://www.bsdcan.org/2010/schedule/attachments/144_bsdcan2010_lstewart_smarties.pdf)

## Extras

1. [A potentially useful thread on the FreeBSD forum about mounting from NFS (Can't NFS mount exported root).](https://forums.freebsd.org/threads/42172/)


[1]: http://www.cyberciti.biz/faq/howto-find-out-freebsd-cpuinfo/
[the oshogbo's tutorial]: http://oshogbo.vexillium.org/blog/28/
