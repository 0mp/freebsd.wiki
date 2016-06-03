## Assumptions

- I use an ancient Hasee Q540S 32-bit laptop with FreeBSD 10.3 i386 installed.

## Tutorial

1. Get the FreeBSD source code. I'll call the root directory of our local source code copy `freebsdsrc/`.

        git clone https://github.com/freebsd/freebsd freebsdsrc

2. Go to the directory with the source code. 

        cd freebsdsrc

3. Go to the directory with the kernel's source code.

        cd sys/i386/conf

4. Get a copy of the **GENERIC** kernel (I'll call my copy _UFFIE_). It will be the base for our customisations.

        cp GENERIC UFFIE

5. Get the number of the processors you have. ([Source][ncpu].)

        sysctl hw.model hw.machine hw.ncpu

 I got 

 > `hw.ncpu: 1`

 Let's set the `$NUMBER_OF_PROCESSORS` environmental variable then:

        export $NUMBER_OF_PROCESSORS=$(sysctl hw.ncpu | tr -d 'a-z.: ')

6. Go to the `freebsdsrc/` directory and run:

        sudo make -j$NUMBER_OF_PROCESSORS buildworld KERNCONF=UFFIE -DNO_CLEAN

 This command ran 8h on my ancient laptop. Now it is time to build the kernel:

        sudo make -j$NUMBER_OF_PROCCESORS buildkernel KERNCONF=UFFIE -DNO_CLEAN  

## Resources

* [FreeBSD diskless on VirtualBox.](http://oshogbo.vexillium.org/blog/28/)
* [FreeBSD Development for Smarties: The quest for a better kernel development environment.](https://www.bsdcan.org/2010/schedule/attachments/144_bsdcan2010_lstewart_smarties.pdf)


[ncpu]: http://www.cyberciti.biz/faq/howto-find-out-freebsd-cpuinfo/