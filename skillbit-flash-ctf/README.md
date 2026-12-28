# SkillBit Flash CTF — My Writeups

**Date:** 20 November 2026

## Socket Malfunction (Forensics / Networking — 50 pts)

We were given a `.pcap` file and the brief said it was a WebSocket session between a door controller and its operator app, captured right after the handshake. The controller's replies showed up as normal readable text, but everything the client sent looked like random junk. The goal was to recover the credential the client sent to release the lock.

So I opened the capture and followed the TCP stream. One direction (the controller) was plain readable JSON. The other direction (the client) was all garbage, and that's the whole trick of this challenge.

The reason is just how WebSocket works. Every frame a client sends to a server has to be masked. There's a random 4-byte key sitting in the frame header, and the payload is XORed byte by byte with that key, repeating every 4 bytes. A lot of people see that and assume the data is encrypted, but it isn't. The key is literally right there in the same frame, and the whole point of masking is just to stop old proxies from caching things, not to hide anything. The flag basically spells that lesson out for you.

Since no proper WebSocket parser was installed, I wrote a small Python script that:

1. Parsed the pcap and reassembled the TCP stream for the client direction.
2. Walked through it frame by frame, reading each frame's length and its 4-byte masking key from the header.
3. XORed the payload back with that key to unmask it.

Once I unmasked the client frames they turned into clean JSON. There were three messages: a `subscribe`, then an `auth` message with a `key` field, then a `release`. The `auth` message was the one holding the credential to open the lock, so that was the answer.

**Takeaway:** masking is not encryption. If you can see the key, you can undo it.

**Flag:** `Flag found` ✅

## fsiiiul (Binary Exploitation / Pwn — 250 pts)

This one gave us a remote service plus the source (`main.c`), the binary, a `libc.so`, and the Docker setup. The service prints one line, reads whatever you send, and the brief jokes that the dev still can't get rid of a segfault. So straight away I knew the crash was the vuln.

Reading `main.c`, the program uses `fopencookie`, which makes a custom `FILE` stream backed by your own read/write functions. The important part was this call:

```c
size_t initial = read_chunk(fp, 0xe0);
```

It looks innocent, but the destination here is `fp`, the `FILE` pointer itself, not the `buffer` variable. So whatever you send gets written straight into the FILE struct, 0xe0 bytes of it. That means you control the internals of the stream.

The next thing I checked was the libc. The binary's interpreter was musl, and the Dockerfile patches the interpreter to the shipped `libc.so`, so this is musl, not glibc. That matters a lot, because in musl the `FILE` struct stores the read/write/seek/close function pointers directly inside it, there's no vtable indirection like glibc. So overwriting the struct directly overwrites those function pointers.

There was also a free leak. The program prints:

```c
printf("stream write handler: %p\n", ((void **)fp)[9]);
```

Index 9 is offset 0x48 in the struct, which is the `write` pointer, and for a cookie stream that points at musl's internal `cookiewrite` function. So that line literally hands you a libc address, which kills ASLR. From that I could work out the musl base and then the address of `system`.

My plan for the overwrite:

- The program does two `read_chunk(fp, 0xe0)` calls with a `fread` in between. The first write just needed to keep that middle `fread` from crashing, so I set the stream flags to "no reads allowed" (`F_NORD`) and that call bails out cleanly instead of blowing up.
- The second write is the kill shot. I set: the first 8 bytes of the struct to "/bin/sh", `wpos != wbase` so the stream thinks it has pending output to flush, and the `write` pointer to `system`.
- At the end the program calls `fflush(fp)`. Because it thinks there's output to flush, it calls `f->write(f, 0, 0)`, and since I replaced `write` with `system` and the first argument passed is the `FILE` pointer itself (which now points at "/bin/sh"), it runs `system("/bin/sh")`.

I tested the whole thing locally first by running the binary through the musl loader, and it popped a shell and read my test flag, so I knew the logic was solid.

The last hurdle was the remote connection. When I pointed my script at the given host and port, it connected but the server just sat there silent, no banner at all. That silence was the clue: the host was a shared `*.live.sbhost.io` endpoint doing SNI-based routing, meaning the service is behind TLS and the proxy waits for a TLS ClientHello (with the subdomain as the SNI) before it forwards you to your container. So I wrapped the socket in TLS with the subdomain set as the server name. After that the banner came through, the leak resolved, and `system("/bin/sh")` gave me a shell as the `app` user. From there I just `cat /app/flag.txt`.

**Takeaway:** when the input gets written into the `FILE` object itself and you're on musl, you own the function pointers directly, no vtable needed. And always check if the remote is wrapped in TLS when it goes dead quiet on connect.

**Flag:** `Flag found` ✅
