# NxT CTF 2026 — Write-Ups

- **Event:** NxT CTF 2026, my team NxT's own internal CTF
- **Date played:** 13 November 2026
- **Categories:** Crypto · Web · OSINT · Boss

Quick intro — these are my write-ups for everything I cleared at NxT CTF. I’ve written them the way I’d actually explain each challenge to a mate: what they handed us, how I figured it out, and the exact steps I took. Every flag is marked as *Flag found* instead of pasting the real ones.

## Crypto

### All I See Is `*******` — 100 pts

**The setup:** A leaked database row — user `cthon98` with an unsalted MD5 hash `2ab96390c7dbe3439de74d0c9b0b1767`. The story was about an ancient chatroom where someone swore their password shows up as stars to everyone else.

**How I cracked it:** The hash is 32 hex characters, which is the dead giveaway for MD5. Because it was unsalted, I didn’t have to brute-force anything myself — common passwords are already sitting in online lookup databases. I pasted the hash into CrackStation and it came back instantly.

The description basically handed it to me once it clicked: an ancient chatroom plus a password that shows as `*******` (7 stars) is the old IRC joke where a guy swore his password appeared as stars to everyone else. The answer is 7 letters long. Classic.

**Flag:** Flag found

## Web

### Ctrl+U Moment — 50 pts

**The setup:** A dev left a note in the HTML and said nobody reads the source anyway.

**How I solved it:** The challenge name IS the hint — Ctrl+U opens View Page Source. I opened the page, hit Ctrl+U, then Ctrl+F for `NxT{`. The flag was sitting in an HTML comment that never shows up on the actual page.

**Flag:** Flag found

### You Shall Not Pass — 75 pts

**The setup:** Gandalf guarding a vault. There’s an Open vault button, but it’s disabled — ‘disabled for mere mortals, so it’s totally secure. Right?’

**How I solved it:** `disabled` is only a client-side thing — the server doesn’t actually enforce it. I opened DevTools (F12) → Elements, found `<button class="btn" id="vault" disabled>`, right-clicked → Edit as HTML, and deleted the `disabled` word. Looking at the page’s `<script>`, clicking the button fires a POST to `button/open` and prints whatever the server replies into a box on the page. Once the button was live, I clicked it and the server handed over the flag.

**Takeaway:** never let the client enforce your security. `disabled` is just makeup.

**Flag:** Flag found

### It’s Over 9000 — 100 pts

**The setup:** The page said it saved my game progress in my browser (9,001 gold and a secret item) and told me to find the save file.

**How I solved it:** ‘Saved in your browser’ means localStorage. DevTools → Application tab → Local Storage → clicked the site, and the save data with the flag in it was right there. If you want it faster you can just run `JSON.stringify(localStorage)` in the Console.

**Flag:** Flag found

### Bobby Tables’ Revenge — 100 pts

**The setup:** The name is the xkcd Little Bobby Tables joke. The login glues whatever you type straight into a SQL query that runs on a real SQLite database. Goal: log in as `admin` without the password. It even showed the query building live as I typed.

**How I solved it:** The normal query looks like `SELECT * FROM users WHERE username = 'admin' AND password = '...'`. I typed `admin'--` into the username box. The `'` closes the username string and `--` comments out the rest of the line (the whole password check), so the database stops caring about the password. One thing that got me — I had a sneaky leading space, so it read `' admin'` and didn’t match. Cleared the box, typed `admin'--` tight against the start, and it logged me straight in as admin.

**Flag:** Flag found

## OSINT

### Pin Drop — 50 pts

**The setup:** Coordinates `48.8584, 2.2945` — what landmark is there?

**How I solved it:** Pasted the coords into Google Maps. The pin dropped on the Eiffel Tower in Paris. Formatted it lowercase with underscores like they asked.

**Flag:** Flag found

### Pics or It Didn’t Happen — 75 pts

**The setup:** Influencer Kyle posted `kyle_vacation.jpg` captioned ‘guess where I am’. The hint: photos hide data inside them called EXIF metadata. Which country is he in?

**How I solved it:** I downloaded the actual image file (a screenshot won’t work — it strips the metadata) and ran it through an EXIF viewer. I used Aperisolve, which runs ExifTool on it. It showed GPS data:

- Latitude: 1°17'0.24" N
- Longitude: 103°51'38.52" E

That converts to about `1.2834, 103.8607` — which is Singapore. Had a laugh since that’s literally home.

**Flag:** Flag found

### Git Never Forgets — 75 pts

**The setup:** A dev pushed their bot to a public repo and ‘deleted’ an API key — but git keeps every change in its history. Download `weather-bot.zip`, unzip, dig through the history.

**How I solved it:** Unzipped it, opened a terminal inside the `weather-bot` folder (the one containing the `.git` folder), and ran `git log --all -p`. That prints every commit with its diffs, and the ‘deleted’ key was still sitting there in an older commit as a removed line. Faster trick on Windows PowerShell: `git log --all -p | Select-String "NxT{"` jumps straight to it.

**Takeaway:** deleting a secret in a new commit doesn’t remove it from history. Once it’s pushed, treat it as burned and rotate it.

**Flag:** Flag found

## Boss

### I Am Inevitable — 250 pts

**The setup:** The final boss — one challenge, six stages, one from every category, chained in order: crypto → web → rev → pwn → forensics → osint. Each stage hands you the way into the next.

**Stage 1 — crypto:** An intercepted Thanos message that had been through two layers — one that turns text into letters and numbers, and one that shifts the alphabet. That’s Base64 plus a ROT/Caesar shift. I dropped the blob into CyberChef and used **From Base64 → ROT13**, and a readable instruction popped out pointing at the next stage. Heads up — it’s ‘From Base64’, the decode one. I wasted time with ‘To Base64’ and ‘From Base’ first, which both spat out garbage.

**Forensics:** The trail led to a `screenshot.jpg` that had source code and files baked into it. Digging through, there was a `password_remember.md` that said: **PASSWORD IS MOCHI + MOCHI BIRTHDAY + MY BIRTHDAY.** So the final portal password was a cat’s name plus two birthdays.

**OSINT:** To get the birthdays I went through `omar_from_it`’s posts on the postr social page. His cake post said he turned 28 on 14 March, and his cat Mochi turned 2 on 3 June. The password rules: lowercase, no spaces or symbols, dates written as DDMMYYYY.

**Final web stage:** The **NxT Corp IT Portal** login wanted username `omar` and the assembled password — `mochi` glued to Mochi’s date of birth and Omar’s date of birth in DDMMYYYY. Signed in, and that closed out the boss.

**Flag:** Flag found

---

*That’s the full board. Favourite was probably Bobby Tables — first time SQL injection properly clicked for me.*
