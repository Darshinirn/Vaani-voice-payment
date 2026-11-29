# Vaani: voice payments for elderly and rural users (prototype)

Speak to check a balance, find a contact and send money, in **Malayalam, English or Manglish**. Built for elderly,
rural and low-vision people who find banking apps hard to use. **Test money only. No API keys, no real bank, no real SMS.**

- [Quick start](#quick-start)
- [Set up on your device](#set-up-on-your-device): Windows, macOS, Linux, phones
- [Which browser to use](#which-browser-to-use)
- [Troubleshooting](#troubleshooting)
- [Demo script](#demo-script-3-minutes) and [how a payment works](#how-a-payment-works-apppy)

## Quick start

You need **Python 3.10 or newer** (3.11+ recommended), **Chrome**, and a microphone. No accounts or keys.

```bash
cd vaani                                   # the folder with app.py
python -m venv .venv                       # macOS/Linux: python3 -m venv .venv
```
Then install and start (pick your system):

| | Install | Start |
|---|---|---|
| Windows | `.\.venv\Scripts\python -m pip install -r requirements.txt` | `.\.venv\Scripts\python -m uvicorn app:app --port 8000` |
| macOS / Linux | `.venv/bin/python -m pip install -r requirements.txt` | `.venv/bin/python -m uvicorn app:app --port 8000` |

Open **http://localhost:8000** in Chrome, tap **Begin**, and use mobile number `9000000001` with code `1234`.
Stop the server with `Ctrl+C`.

## Set up on your device

### Windows 10 / 11
1. **Install Python** from [python.org/downloads](https://www.python.org/downloads/). In the installer, tick
   **"Add python.exe to PATH"**. (Or in PowerShell: `winget install Python.Python.3.12`.) Check it with `python --version`.
   If `python` opens the Microsoft Store, use `py` instead of `python` in the commands below.
2. **Open PowerShell in the project folder** (the one with `app.py`) and run:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python -m pip install -r requirements.txt
   .\.venv\Scripts\python -m uvicorn app:app --port 8000
   ```
   Calling `.venv\Scripts\python` directly means you never need `Activate.ps1`, which PowerShell often blocks.
3. Open **http://localhost:8000** in Chrome and allow the microphone when asked.

### macOS
1. **Install Python 3.11+** from [python.org/downloads](https://www.python.org/downloads/) (or `brew install python`).
   Check it with `python3 --version`. The `python3` that comes with Xcode may be too old.
2. In Terminal, in the project folder:
   ```bash
   python3 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   .venv/bin/python -m uvicorn app:app --port 8000
   ```
3. Open **http://localhost:8000** in Chrome. If the microphone is refused, allow your browser in
   **System Settings → Privacy & Security → Microphone**.

### Linux (Ubuntu, Debian and similar)
```bash
sudo apt install python3 python3-venv        # venv is a separate package on Ubuntu/Debian
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m uvicorn app:app --port 8000
```
Open **http://localhost:8000** in Chrome or Chromium.

### On a phone (Android or iPhone)
The server runs on a laptop; the phone opens it in the browser. **Phones only allow the microphone on `https://`
links** (or `localhost`), so pick one of these:

**Option A: a secure tunnel (recommended for demos).** Start Vaani on the laptop as above, then in a second terminal:
```bash
cloudflared tunnel --url http://localhost:8000
```
It prints a link like `https://something.trycloudflare.com`. Open it in Chrome on the phone. No account needed.
Install cloudflared with `winget install --id Cloudflare.cloudflared` (Windows), `brew install cloudflared` (macOS),
or from [Cloudflare's downloads](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) (Linux).
ngrok works the same way (`ngrok http 8000`) after you create a free ngrok account and add its authtoken.

**Option B: same Wi-Fi, no extra tools.** Start the server so other devices can reach it:
```bash
python -m uvicorn app:app --host 0.0.0.0 --port 8000      # use the .venv python as above
```
Find the laptop's address (Windows: `ipconfig` → IPv4 Address; macOS: `ipconfig getifaddr en0`; Linux: `hostname -I`)
and open `http://<that-address>:8000` on the phone. Allow Python through the Windows firewall on **private** networks
if asked. The page works, but the **microphone stays blocked** because the link is not https. To allow it for testing,
on the phone open `chrome://flags`, find **"Insecure origins treated as secure"**, add `http://<that-address>:8000`,
set it to Enabled and relaunch Chrome.

**Option C: put it online.** See [Deploy online](#deploy-online-so-anyone-can-try-it).

### Deploy online (so anyone can try it)
Any host that runs Python works. On [Render](https://render.com) (free plan):
1. Push this folder to a GitHub repository.
2. In Render: **New → Web Service**, pick the repository, runtime **Python 3**.
3. **Build command:** `pip install -r requirements.txt`
   **Start command:** `uvicorn app:app --host 0.0.0.0 --port $PORT`
   If `app.py` is in a subfolder of the repository, set **Root Directory** to that folder.
4. Open the `https://….onrender.com` link on any device.

Things to know about a hosted demo:
- Run **one** server process (no `--workers`): logins and conversations are kept in memory.
- Free hosts usually sleep when idle. The first visit after that is slow, and the demo data starts fresh.
- Each demo number can be registered only once per server. When several people share one link, give each person a
  different number (9000000001 to 9000000004), or tell them the PIN you set.

## Which browser to use

Speech uses the browser's built-in speech recognition and voices, so it depends on the browser and device.

| Device and browser | Talking to Vaani | Vaani speaking Malayalam | Status |
|---|---|---|---|
| Android phone, **Chrome** | Yes, English and Malayalam | Yes (Google voice; may need a one-time voice download) | **Best choice** |
| Windows laptop, **Chrome** | Yes | Often no Malayalam voice; replies still show on screen | Tested |
| macOS / Linux laptop, Chrome | Yes | Often no Malayalam voice | Expected to work, not tested |
| Windows laptop, Microsoft Edge | Usually | Usually has Microsoft Malayalam voices | Not tested |
| iPhone / iPad, Safari | May work with Siri & Dictation turned on | Depends on iOS voices | Not tested |
| Firefox | No (no speech recognition) | English yes | Use the typing and buttons |

No microphone or no speech support? Everything also works without speaking: **"Pay without speaking"** (search,
amount, PIN keypad), **"Try phrases without a microphone"** (type what you would say), and the on-screen
**Yes / No** buttons.

To get the Malayalam voice on Android: **Settings → Accessibility (or System) → Text-to-speech output → Google →
Install voice data → Malayalam**.

## Settings

| Setting | How | Default |
|---|---|---|
| Port | `--port 8001` in the start command | 8000 |
| Database file | environment variable `VAANI_DB=path/to/file.db` | `vaani.db` in the folder you start the server from |
| Allow `POST /api/reset` (wipes all data) | environment variable `VAANI_ALLOW_RESET=1` | off |
| How long Vaani waits after you stop talking | on the home screen: Short / Normal / Long | Normal (2.5 s) |
| Speech speed | on the home screen: Slow / Normal / Fast | Normal |

Set an environment variable in PowerShell with `$env:VAANI_ALLOW_RESET="1"` before starting, or on macOS/Linux with
`VAANI_ALLOW_RESET=1 .venv/bin/python -m uvicorn app:app`.

**Start over with fresh demo data:** stop the server, delete `vaani.db`, start again. It is rebuilt in under a second.

**Run the tests:** `python -m pytest -q` (with the `.venv` python): 55 tests, including the 14 acceptance scenarios.

## Troubleshooting

| Problem | Fix |
|---|---|
| `python` not found, or it opens the Microsoft Store | Install Python from python.org with "Add python.exe to PATH" ticked, or use `py` (Windows) / `python3` (macOS, Linux). |
| `No module named venv` / `ensurepip is not available` (Linux) | `sudo apt install python3-venv`, then create `.venv` again. |
| `Activate.ps1 cannot be loaded` (Windows) | You don't need it: run `.\.venv\Scripts\python ...` directly as shown above. |
| `address already in use` / port 8000 busy | Another program uses the port. Start with `--port 8001` and open `http://localhost:8001`. |
| Microphone not working | Click the icon left of the address bar → Microphone → Allow. Windows: Settings → Privacy & security → Microphone. macOS: System Settings → Privacy & Security → Microphone. On a phone, use an `https://` link. |
| "No speech recognition in this browser" | Use Chrome (or the typing and button options). Firefox has no speech recognition. |
| Vaani is silent in Malayalam | The device has no Malayalam voice. Use an Android phone, install the voice (see above), or read the reply on screen. |
| It hears me wrong | Look at the **"You said: …"** line. Set the **Listening** button to the language you are speaking. Say the person's full name. Tap **Yes / No** on screen if needed. |
| It stops listening too early or waits too long | Change **"How long Vaani waits after you stop talking"** at the bottom of the home screen. You can also tap the big button when you finish. |
| "Please log in again" after restarting the server | Logins are kept in memory. Log in again (code `1234`). |
| Changes to the code don't show up | Restart the server and reload the page with `Ctrl+F5`. (Adding `--reload` restarts it on every save, but also logs everyone out.) |

## Demo identities (all fictional, OTP is always 1234)
| Mobile | Name | Accounts |
|---|---|---|
| 9000000001 | Lakshmi Nair | Savings 12,450 / Salary 30,500 / Pension 8,200 |
| 9000000002 | Joseph Mathew | Savings 18,000 / Current 42,000 / Joint 6,400 |
| 9000000003 | Meera Das | Savings 9,300 / Student 2,100 |
| 9000000004 | Anil Pillai | Savings 15,100 / Recurring 25,000 |

10 demo accounts and 1,000 fictional contacts (506 people, 494 shops, restaurants, small businesses and merchants) are generated on first run.

## Demo script (3 minutes)
1. Begin, enter 9000000001, keypad code 1234, pick Savings, pick Malayalam or English, add an emergency contact, create a PIN on the keypad.
2. Tap the big button and say "Ente balance ethra aanu?" then "Find Sreejith Nair".
3. Say "Send 412 rupees to Ashok Kumar", then "yes" (or tap **Yes**), then enter the PIN. Vaani announces success and the new balance.
4. Failure cases: "Priya-kku 412 roopa ayakkanam" (three Priyas, so Vaani asks), a wrong PIN, "Send 6000 to Ashok Kumar" (over the limit), "Simulate noise", "My KYC is blocked and police called".
5. No microphone? Use "Pay without speaking" on the home screen (search, amount, keypad).

## How a payment works (`app.py`)
1. Understand: speech becomes intent, recipient and amount (rule-based demo mode, labelled in the UI). Amounts can be digits, English words ("twelve hundred") or Malayalam/Manglish words ("ആയിരത്തി അഞ്ഞൂറ്", "aayirathi anjnooru"). If an amount is unclear, Vaani asks for it instead of guessing.
2. Verify recipient: "I found Ashok Kumar in Kochi. The mobile number ends in 2233." Similar names trigger a question. Unknown contacts are refused.
3. `prepare_transfer`: checks account ownership, active accounts, amount greater than zero, balance and limits, then creates a **pending** transfer. No balance changes.
4. Vaani reads the details and asks for the 4-digit PIN on a masked keypad. The PIN is never spoken and is stored only as a salted hash. Three wrong tries lock payments for 5 minutes.
5. `confirm_transfer`: checks PIN, expiry (5 minutes), ownership and balance again, then debits and credits in one atomic transaction with two ledger entries. A repeat call returns the earlier result and never debits twice.
6. Only after the backend reports success does Vaani announce it. After a network failure the app checks payment status before anything is retried.

Listening is built for slow speakers: Vaani keeps listening through short pauses, shows the words as they are heard,
starts listening only after it has finished speaking, and accepts many ways of saying yes and no.

## Database (mirrors the planned Supabase schema)
`profiles, accounts, beneficiaries, contacts, pending_transfers, transfers, ledger_entries, audit_logs` with foreign keys, constraints and indexes.
The language layer and the frontend never change balances. Every login is checked in the backend.

## What is real and what is simulated
| Real | Simulated or not built |
|---|---|
| Speech in and out (browser Web Speech API), Malayalam, English and Manglish understanding, voice-guided onboarding | OTP is the fixed code 1234 (no SMS) |
| PIN hashing, lockout, pending/confirm lifecycle, atomic double-entry ledger, idempotency, audit log | The bank: all accounts and contacts are fictional |
| Noise, silence, ambiguity, scam-phrase, cancel and correction handling | Emergency "call" (only announced, never placed) |
| Manual accessible fallback for search, amount and PIN | **Supabase, LLM agent and biometrics are not implemented** |

## Honest limits
- Database is SQLite, not Supabase (Supabase needs your own project and keys). Row-level security is replaced by backend ownership checks.
- Understanding is rule-based demo mode, not an LLM. Hard or unusual Malayalam phrasing may be missed, and Malayalam surnames (കുമാർ, നായർ) are not yet matched to contacts. Accuracy on real Kerala accents has not been measured.
- Malayalam speech recognition and voices depend on the browser and phone. Test on an Android phone with Chrome.
- Malayalam wording in the prompts should be reviewed by a native speaker.
- Logins and conversations live in server memory: restarting the server needs a fresh login, and only one server process can run. This is not production-grade security.

## Files
`app.py` backend, dialog and ledger · `static/index.html` voice interface · `test_flow.py` acceptance tests · `requirements.txt` Python packages
