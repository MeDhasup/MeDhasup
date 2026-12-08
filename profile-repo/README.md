<img src="assets/keys.png" alt="MeDhasup, spelled on keyboard keys" width="100%">

I build web apps for people who actually use them. Right now that is **MEDHA**, an order and payment app for a student service shop, written in TypeScript with a Node server that has no runtime dependencies.

```text
~ $ ls ~/projects
MEDHA/      students book, owner runs the shop, UPI payments, installable
```

<a href="https://github.com/MeDhasup/MEDHA"><img src="assets/medha-3d.png" alt="MEDHA drawn as three layers: client, server, database" width="100%"></a>

### Why I like this project

It is small enough that I know every file, and real enough that a wrong rule costs somebody money. So the price maths, the cancel rules and the receipts are all in one shared folder and covered by 114 tests.

Things I had to work out myself on the way: a QR encoder and decoder from scratch, storing uploads in the database because I did not want to give a card to a file host, and a request limiter that bans abusive clients.

The full story, including what broke, is in the [dev log](https://github.com/MeDhasup/MEDHA/blob/main/docs/DEVLOG.md).

### Try it

<img src="assets/qr.svg" alt="QR code for medha-mgfk.onrender.com" width="150" align="left">

Scan the code or open **[medha-mgfk.onrender.com](https://medha-mgfk.onrender.com)**. On a phone, use "Add to Home screen" and it behaves like an app.

<br clear="left">

### Tools I reach for

TypeScript · React · Node.js · Firestore · esbuild · Git

### Reach me

Open an issue on [MEDHA](https://github.com/MeDhasup/MEDHA/issues). I read them.
