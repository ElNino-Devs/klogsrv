# klogsrv
This is a simple socket server that redirects the output from /dev/klog on
jailbroken Playstation 4 and 5 consoles to sockets connected on port 3232.

## Building for the PS4
Assuming you have the [ps4-payload-sdk][sdk-ps4] installed on a POSIX machine,
klogsrv can be compiled using the following two commands:
```console
john@localhost:klogsrv$ export PS4_PAYLOAD_SDK=/opt/ps4-payload-sdk
john@localhost:klogsrv$ make -f Makefile.ps4
```

## Building for the PS5
Assuming you have the [ps5-payload-sdk][sdk-ps5] installed on a POSIX machine,
klogsrv can be compiled using the following two commands:
```console
john@localhost:klogsrv$ export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
john@localhost:klogsrv$ make -f Makefile.ps5
```

### PS5 firmware 14.00 - 14.42
The PS5 payload SDK runtime carries the kernel offsets used by the payload CRT
to initialise kernel read/write. `Makefile.ps5` runs
`tools/patch_fw_1423.py` after linking: on SDK v0.50 it rewrites the CRT
firmware switch so 14.00, 14.10, 14.20, 14.22, 14.23, 14.40 and 14.42 share the
14.xx kernel address set; on newer SDK revisions that natively know those
firmwares it leaves the ELF unchanged. The PS5 workflow pins the SDK to
[`dfcd88c`](https://github.com/ps5-payload-dev/sdk/commit/dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0)
which carries the same offsets natively. The klogsrv source and the klog
protocol are the same on every firmware.

## Usage
To view the output of /dev/klog from your Playstation, connect to klogsrv
using netcat:
```console
john@localhost:klogsrv$ nc $HOSTNAME_OR_IP 3232
```

## Reporting Bugs
If you encounter problems with klogsrv, please [file a github issue][issues].
If you plan on sending pull requests which affect more than a few lines of code,
please file an issue before you start to work on you changes. This will allow us
to discuss the solution properly before you commit time and effort.

## License
klogsrv is licensed under the GPLv3+.

[sdk-ps4]: https://github.com/ps4-payload-dev/sdk
[sdk-ps5]: https://github.com/ps5-payload-dev/sdk
[issues]: https://github.com/ps5-payload-dev/klogsrv/issues/new

