# Compiling under Linux for windows

Take a look at : https://github.com/net-snmp/net-snmp/blob/master/README.win32

## Prerequisits 

To build net-snmp with MinGW64 cross compiler, you need (and dependencies) : 
* mingw32-nsis
* mingw64-openssl
* mingw64-zlib-static

## Configuring

* use --disable-shared to disable building of shared library
* --enable-static is the default, but I prefer when it's explicit

<pre>
$ git clone https://github.com/net-snmp/net-snmp.git --branch v5.9.1 --single-branch
Cloning into 'net-snmp'...
remote: Enumerating objects: 182470, done.
remote: Counting objects: 100% (2213/2213), done.
remote: Compressing objects: 100% (790/790), done.
remote: Total 182470 (delta 1719), reused 1726 (delta 1423), pack-reused 180257
Receiving objects: 100% (182470/182470), 44.75 MiB | 10.48 MiB/s, done.
Resolving deltas: 100% (149418/149418), done.
Note: switching to '08d35a362f9e83c3ab5b6d430f2a892f3ec9bda2'.
(...)
</pre>

<pre>
$ make clean # to be sure and may be longer
(...)
</pre>

<pre>
$ CC=x86_64-w64-mingw32-gcc ./configure --host x86_64-w64-mingw32 --prefix="c:/net-snmp-5.9" --with-mibdirs="c:/net-snmp-5.9/share/snmp/mibs" --disable-embedded-perl --without-perl-modules --enable-static --disable-shared --with-defaults
(...)
---------------------------------------------------------
            Net-SNMP configuration summary:
---------------------------------------------------------

  SNMP Versions Supported:    1 2c 3
  Building for:               mingw32
  Net-SNMP Version:           5.9.1
  Network transport support:  Callback Alias TCP UDP TCPIPv6 UDPIPv6 IPv4Base SocketBase TCPBase UDPIPv4Base UDPBase IPBase IPv6Base
  SNMPv3 Security Modules:     usm
  Agent MIB code:            default_modules =>  snmpv3mibs mibII ucd_snmp notification notification-log-mib target agent_mibs agentx disman/event disman/schedule utilities
  MYSQL Trap Logging:         unavailable
  Embedded Perl support:      disabled
  SNMP Perl modules:          disabled
  SNMP Python modules:        disabled
  Crypto support from:        crypto
  Authentication support:     MD5 SHA1 SHA224 SHA256 SHA384 SHA512
  Encryption support:         DES AES AES128 AES192 AES192C AES256 AES256C
  Local DNSSEC validation:    disabled

---------------------------------------------------------
</pre>

## Building

<pre>
$ make -j 4
(...)
make[1]: Leaving directory '/tmp/net-snmp/local'
making all in /tmp/net-snmp/mibs
make[1]: Entering directory '/tmp/net-snmp/mibs'
make[1]: Leaving directory '/tmp/net-snmp/mibs'
$ 
</pre>

# Easy packaging building for Windows under Linux

<pre>
$ cd /tmp
$ git clone https://github.com/zenetys/net-snmp.git
$ cd net-snmp
$ ./win32/dist/build-mingw32
(...)
# docker build from fedora
(...)
# (@docker) configure
(...)
# (@docker) make
(...)
# (@docker) makensis
(...)
Output: "net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe"
Install: 7 pages (448 bytes), 9 sections (2 required) (295128 bytes), 1610 instructions (45080 bytes), 4137 strings (75958 bytes), 1 language table (374 bytes).
Uninstall: 1 page (128 bytes), 1 section (32792 bytes), 640 instructions (17920 bytes), 3618 strings (38058 bytes), 1 language table (226 bytes).
Datablock optimizer saved 152198 bytes (~0.5%).

Using lzma (compress whole) compression.

EXE header size:              109056 / 93696 bytes
Install code:                          (269996 bytes)
Install data:                          (29011013 bytes)
Uninstall code+data:                   (87104 bytes)
Compressed data:             3721223 / 29368113 bytes
CRC (0x35159FAB):                  4 / 4 bytes

Total size:                  3830283 / 29461813 bytes (13.0%)
+ echo

+ echo 'To enter in build docker, type:'
To enter in build docker, type:
+ echo '  docker run -v /tmp/tmp.pj3ntoBXq1:/tmp -w /tmp -ti net-snmp-pj3ntobxq1 /bin/bash'
  docker run -v /tmp/tmp.pj3ntoBXq1:/tmp -w /tmp -ti net-snmp-pj3ntobxq1 /bin/bash
+ echo

+ [[ -e /tmp/tmp.pj3ntoBXq1/win32-install/net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe ]]
+ cp -v /tmp/tmp.pj3ntoBXq1/win32-install/net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe /home/ben/devel/net-snmp/
'/tmp/tmp.pj3ntoBXq1/win32-install/net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe' -> '/home/ben/devel/net-snmp/net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe'
+ echo 'Result: net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe'
Result: net-snmp-5.9.1-1z.x86_64-w64-mingw32.exe


</pre>
