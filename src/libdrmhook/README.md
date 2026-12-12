# libdrmhook

`libdrmhook.so`, as shipped in every regmsg archive at `/usr/lib/libdrmhook.so`,
is built from [`drmhook.c`](drmhook.c) (MIT, see the file header).

It is an `LD_PRELOAD` shim: it wraps libdrm's `drmModeGetConnector` and marks
the mode named in `/var/run/drmMode` (`WIDTHxHEIGHT@REFRESH`, e.g.
`1920x1080@60`) as the connector's preferred mode.

Build it with:

```sh
cc -shared -fPIC drmhook.c -o libdrmhook.so $(pkg-config --cflags libdrm) -ldrm -ldl
```
