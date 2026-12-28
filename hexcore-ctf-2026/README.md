# HEXCORE CTF 2026 – My Writeups

- **Competition:** HEXCORE CTF (AgentHex Main CTF Competition, Hexcore Labs)
- **Date:** 6 November 2026
- **Venue:** ITE College East, Singapore (ITE Intro to CTF 2026)

This was a beginner-friendly CTF with crypto challenges plus a game-based part. In the game you walk around as an agent and use an in-game workstation called the "Hex Terminal" to run commands like `ifconfig`, `nmap`, `ssh`, `ls`, `cd` and `cat` against machines on a pretend network.

I solved eight challenges. These are the four most interesting ones.

## 1. Impasta Cipher (Crypto, 150 pts)

**The challenge:** To encrypt, you use Playfair first and then Caesar. The Playfair grid is missing some other letter instead of the usual J. The key is `amogus` and the ciphertext is:

```
qugmgroytmvrvm
```

**How I solved it:** This one had two unknowns: the Caesar shift and which letter was removed from the Playfair grid. Since encryption went Playfair then Caesar, I had to undo it backwards: Caesar first, then Playfair.

Doing that by hand would take forever, so I wrote a small Python script to try every combination:

- all 26 Caesar shifts
- all 26 possible missing letters
- for each combo, build the Playfair grid with key `amogus` and decrypt

Only one message was readable, with Caesar shift **17** and **Q** as the missing letter:

```
ye lx lo wi sx su sz
```

Playfair adds filler letters, so I had to clean it up. The x's are there because Playfair can't put two of the same letter in one pair, and the z at the end is padding. After removing those it says **"yellow is sus"**, which makes sense with the Among Us theme.

**Flag:** Flag found ✅

## 2. Suspicious Protocol (Network scanning, 100 pts)

**The challenge:** Find a machine running a suspicious protocol that looks like a flag.

**How I solved it:** First I ran `ifconfig` in the Hex Terminal to see where I was on the network:

```
inet 10.10.100.60  netmask 255.255.255.0
```

So my machine was `10.10.100.60` and the network was `10.10.100.0/24`. Scanning the whole `/24` range didn't work in the game, so I scanned machines one at a time. When I scanned `10.10.100.56` I found it:

```
$ nmap 10.10.100.56

PORT    STATE   PROTOCOL   VERSION
80      open    http       Rocky Web Server v.2.1
5678    open    flag       sus_s3rv3r_v1
```

Port 5678 was running a protocol literally called **flag**, and the version info was the answer.

**Flag:** Flag found ✅

## 3. Playfair Puzzle (Crypto, 100 pts)

**The challenge:** Crack `GENTGMTAONLGLGXI` using the Playfair cipher with the key `AGENTHEX`.

**How I solved it:** First I made the 5x5 Playfair grid. You write the key without repeated letters, then fill in the rest of the alphabet (I and J share one box):

```
A G E N T
H X B C D
F I K L M
O P Q R S
U V W Y Z
```

Then I split the ciphertext into pairs and decrypted each pair using the Playfair rules:

- Both letters in the same row → take the letter on the left of each
- Both letters in the same column → take the letter above each
- Otherwise they make a rectangle → swap to the other corners of the rectangle

```
GE NT GM TA ON LG LG XI
AG EN TI NT RA IN IN GX
```

That reads **AGENT IN TRAINING**. The X at the end is just padding, because Playfair needs an even number of letters.

**Flag:** Flag found ✅

## 4. Fumbling Folders (Linux, 100 pts)

**The challenge:** Agent Decimal is in `/home/decimal/tmp`. She runs a list of commands. Assuming all the folders and files exist, what folder does she end up in?

```
cd ../../u
cd p/r
ls /home/user
pwd
cat dog
cd ../s/u/../
ls ../../t
pwd
cat cat
cd cd
ls ls
```

**How I solved it:** The trick is that only `cd` actually moves you. `ls`, `pwd` and `cat` just show things, so I ignored them and followed only the `cd` lines:

| Command | Where she is after |
| --- | --- |
| start | `/home/decimal/tmp` |
| `cd ../../u` | `/home/u` |
| `cd p/r` | `/home/u/p/r` |
| `cd ../s/u/../` | `/home/u/p/s` |
| `cd cd` | `/home/u/p/s/cd` |

**Flag:** Flag found ✅

## What I learnt

- When a cipher has more than one unknown, a quick **Python script** that tries everything saves a lot of time.
- **nmap** shows the protocol and version of each service, and sometimes that's where the flag is hiding.
- For **Playfair**, write the grid out properly and remember the filler X's and padding letters aren't part of the real message.
- Flags are **case-sensitive** and spaces matter. Most of my wrong submissions were typos, not wrong answers.
