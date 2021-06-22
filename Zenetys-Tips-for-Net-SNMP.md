# Compiling under Linux for windows

Take a look at : https://github.com/net-snmp/net-snmp/blob/master/README.win32

## Prerequisits 

To build net-snmp with MinGW64 cross compiler, you need (and dependencies) : 
* mingw32-nsis
* mingw64-gettext
* mingw-binutils-generic
* mingw64-binutils
* mingw64-cpp
* mingw64-gcc
* mingw64-gcc-c++
* mingw64-headers
* mingw64-termcap
* mingw64-win-iconv
* mingw64-winpthreads
* mingw64-libgnurx
* mingw64-openssl-static
* mingw-filesystem-base
* mingw64-crt
* mingw64-filesystem
* mingw64-openssl
* mingw64-pkg-config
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

## Packaging

