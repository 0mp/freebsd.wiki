## Assumptions

- I use an ancient Hasee Q540S 32-bit laptop with FreeBSD 10.3 i386 installed.

## Build FreeBSD from source

1. Get the FreeBSD source code. I'll call the root directory of our local source code copy `freebsdsrc/`.

        git clone https://github.com/freebsd/freebsd freebsdsrc

2. Go to the directory with the source code.

        cd freebsdsrc

3. Go to the directory with the kernel's source code.

        cd sys/i386/conf

4. Get a copy of the **GENERIC** kernel (I'll call my copy _UFFIE_). It will be the base for our customisations.

        cp GENERIC UFFIE

5. Find out what's the number of the processors<sup>[1]</sup> you have:

        sysctl hw.ncpu

 I got

 > `hw.ncpu: 1`

 Let's set the `$NUMBER_OF_PROCESSORS` environmental variable then:

      export $NUMBER_OF_PROCESSORS=$(sysctl hw.ncpu | tr -d 'a-z.: ')

6. Go to the `freebsdsrc/` directory and build the world:

        sudo make -j$NUMBER_OF_PROCESSORS buildworld KERNCONF=UFFIE -DNO_CLEAN

 (This command ran 8h on my ancient laptop.)

7. Now it is time to build the kernel:

        sudo make -j$NUMBER_OF_PROCCESORS buildkernel KERNCONF=UFFIE -DNO_CLEAN

 (It took about 2h to complete.)

8. Let's configure the destination directory for the root file system of
your new FreeBSD. I chose the `/usr/home/0mp/UFFIE`.
Just add the following lines to `/etc/src.conf` to set it up:

        .if ${KERNCONF} == "UFFIE"
          DESTDIR?=/usr/home/0mp/UFFIE
          MODULES_OVERRIDE=md ufs
        .endif

9. Create the root file system now:

        sudo make distrib-dirs KERNCONF=UFFIE # Runs for a few seconds.
        sudo make distribution KERNCONF=UFFIE # This command runs for about 3 minutes.

10. Now it's time to install the world and the kernel.

        sudo make installworld KERNCONF=UFFIE # 5 minutes long.
        sudo make installkernel KERNCONF=UFFIE # A few seconds.

11. Done. Now it's time to configure you VirtualBox.

## Configure VirtualBox

This part is covered by [the oshogbo's tutorial] in the
**VIRTUALBOX CONFIGURATION** section.

## Set up TFTP server

1. Enable TFTP.

 Uncomment the 

        tftp dgram udp wait root /usr/libexec/tftpd tftpd -l -s /tftpboot 

 line from the `/etc/inted.conf` file.

 Edit it so that `/tftpboot` points to your kernel's root directory. In my case the line looks like this:

        tftp dgram udp wait root /usr/libexec/tftpd tftpd -l -s /usr/home/0mp/UFFIE

 (I've got `pxeboot` file there if that matters.)

2. Add `inetd_enable="YES"` to `/etc/rc.conf` and restart the service:

        service inetd restart

3. Now let's get a copy of `pxeboot`.

        sudo cp /boot/pxeboot /usr/home/0mp/pxeboot

4. Test if everything is working fine. Run:

        sudo tftp localhost

 Now in type `get boot/pxeboot` in the tftp prompt. You should get a message similar to:

 > `Received 268289 bytes during 0.1 seconds in 526 blocks`


## Set up NFS server

My **uffie** machines will be assigned the 192.168.56.103 IP address.

1. Add this line to the `/etc/exports` file:

        /usr/home/0mp/UFFIE -alldirs -maproot=root -network 192.168.56.0 -mask 255.255.255.0

2. Add this line to `/etc/rc.conf`:

        nfs_server_enable="YES"

3. Restart the NFS server:

        service nfsd restart

4. Check if everything is working fine. Run

        showmount -e

 You should get an input like:

 >      Exports list on localhost:
 >      /usr/home/0mp/UFFIE                192.168.56.0

 **Warning!** <strike>It doesn't seem to work for me yet.</strike>
 I recklessly copy-pasted oshogbo's network configuration (`-network 192.168.56`)
 in `/etc/exports`; it should be `-network 192.168.56.0`.

5. Set up what and where to mount. Add the following line to `/usr/home/0mp/UFFIE/etc/fstab`:

        192.168.56.0:/usr/home/0mp/UFFIE / nfs rw,noatime,nolockd 0 0

 **TODO: Possible error here!**

6. Set up `loader.conf` and `rc.conf`.

 Add the following lines to `/usr/home/0mp/UFFIE/boot/loader.conf`:

        autoboot_delay="3"
        beastie_disable="YES"
        boot.nfsroot.options="nolockd,tcp"
        console="vidconsole,comconsole"
        comconsole_speed="38400"

 Add the following lines to `/usr/home/0mp/UFFIE/etc/rc.conf`:

        sshd_enable="YES"
        sendmail_enable="NO"
        sendmail_submit_enable="NO"
        sendmail_outbound_enable="NO"
        sendmail_msp_queue_enable="NO"
        cron_enable="NO"
        devd_enable="NO"

## Configure a DHCP server

This part is covered by [the oshogbo's tutorial] in the
**DHCP SERVER** section.

## Resources

1. [How to find out the number of CPU's on FreeBSD?][1]
2. [FreeBSD diskless on VirtualBox.][the oshogbo's tutorial]
3. [FreeBSD Development for Smarties: The quest for a better kernel development environment.](https://www.bsdcan.org/2010/schedule/attachments/144_bsdcan2010_lstewart_smarties.pdf)

### Extras

1. [A potentially useful thread on the FreeBSD forum about mounting from NFS (Can't NFS mount exported root).](https://forums.freebsd.org/threads/42172/)


[1]: http://www.cyberciti.biz/faq/howto-find-out-freebsd-cpuinfo/
[the oshogbo's tutorial]: http://oshogbo.vexillium.org/blog/28/
