# TUCTF 2026 – My Write-ups

- **Comp:** TUCTF 2026
- **Date I played:** 5 December 2026
- **Team:** NxT_Juniors (me as sanjeev_li)
- **Where we ended up:** 17th in the High School bracket, 151st overall

I solved two challenges this comp, both worth 50 points. Here's how I did them.

*Note: these two write-ups describe the general approach, not my exact commands and output.*

## 1. Print Bait Ooh Ha Ha! (Misc, Easy, 50 pts)

**Solved at:** 12:42 PM

### What the challenge said

Someone at a big company kept going to the 3D printing lounge, and security thought they might be leaking company secrets to a competitor. We had to work out what they were doing on one of the printers. All we got was a netcat connection: `nc chal.tuctf.com 30003`

### What I did

First I connected to it to see what came up.

```
nc chal.tuctf.com 30003
```

It gave me a raw connection to a 3D printer.

I poked around for a bit, and then pulling the G-code off the printer showed me what the employee had been sending to it. G-code is the list of instructions a 3D printer follows, so it tells you what was being printed. The flag was in there.

**Flag:** Flag found ✅

### What I took from it

Printers are basically small computers on the network. If nobody locks them down, anyone can see what's been printed or sent to them, so they're an easy way for an insider to sneak data out.

## 2. Faulty Archive (Forensics, Medium, 50 pts)

**Solved at:** 2:20 PM

### What the challenge said

Some old systems were shut down, and supposedly all the sensitive data was wiped before everything got archived. We had to check whether anything was missed in the cleanup. We were given `archive.zip`.

### What I did

I downloaded `archive.zip` and opened it. At first it looked clean, like the description said.

Then I thought, "ok, if they 'removed' stuff, maybe it's still there somewhere." So the way to go is to list everything in the archive, including hidden files and older versions, and check for data that was left behind instead of trusting what you see when you first open it. The leftover data is where the flag was.

**Flag:** Flag found ✅

### What I took from it

Deleting a file doesn't mean it's actually gone. Old versions, backups or leftover data can still sit in an archive if the cleanup isn't done properly.
