# Skysailing Garage

A free, phone-first repair-shop site for Ryan "Fox" Loosveldt. The shop fixes vehicles, tractors, aircraft, appliances and small engines around Warner Springs, CA.

Plain HTML/CSS/JS with no build step, no paid services and no API keys. GitHub Pages hosts it for free.

> **Everything in this repo is PUBLIC.** Never put a VIN, license plate, N-number, serial number, phone, email, home address or other private customer detail in normal fields.
> Sensitive details go in each profile's encrypted **Vault** (below). Show customers publicly by first name or nickname only. Painted N-numbers in photos are OK.

## Turn it on (one time)
1. Push these files to `skyking211/garage` (branch `main`, repo root).
2. On GitHub, go to **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`**, then Save.
3. After about a minute the site is live at https://skyking211.github.io/garage/

## The house
The home page is the **Front Porch**. Each room is a category:

| Room | Route | What lives there |
| --- | --- | --- |
| Porch | `#/` | Shop home and the Request service doorbell |
| Garage | `#/garage` | Cars, trucks, the 2022 Buick Enclave |
| Barn | `#/tractors` | Tractors and equipment: Ford 445C, Satoh S-650G, Lil Red |
| Hangar | `#/sky` | Aircraft: Schweizer SGS 1-26E "Owl", Aero Commander A9B "Eagle" |
| Kitchen | `#/kitchen` | Appliances: The Snelsons' LG WM5500HVA washer and LG dryer (model TBD), Fox's Whirlpool WRMF3636RZ00 fridge |
| Shed | `#/shed` | Small engines and other machines |
| Customers | `#/customers` | Skysailing (Owl and Eagle) and The Snelsons (washer and dryer) |

Old routes still work: `#/sky`, `#/tractors`, `#/v/<id>`, `#/request/<id>`, `#/settings`, `#/search/<q>`. `#/garage` is the old Garage tab. `#/guestbook` still opens Customers.

## Editing from your phone (no code)
- Open a machine and use **+ Log service**, **+ Add part**, **Update mileage / hours**, the to-do checkboxes, **Change photo**, or **Add …** in that room.
- A service log can hold the date, work done, parts, fluids, and what is next.
- **Without a token**, edits save on that phone only. The pill at the top reads **Not synced**. Use **Settings → Export JSON** to back up and **Import JSON** to restore.
- **With a token**, every edit is committed to `data/garage.json` in this repo. Photos are shrunk on the phone to 1280 px and committed to `images/`. The public site updates after GitHub Pages rebuilds, usually within 1–2 minutes.

### Make the token (about 2 minutes)
1. Go to GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token** (https://github.com/settings/personal-access-tokens/new).
2. Name it `garage site` and pick an expiration.
3. **Repository access:** *Only select repositories* → `skyking211/garage`.
4. **Repository permissions → Contents:** *Read and write*. Leave everything else as is.
5. Generate the token, copy it (`github_pat_…`), open the site's **⚙ Settings**, paste it, tap **Save**, then tap **Test**.

The token lives **only in that browser's localStorage**. It is never committed. Repeat the steps on each device you edit from. To revoke it, delete the token on GitHub.

If two devices edit at once, the site detects the conflict and asks you to **Merge both** (recommended), **Keep mine**, **Use GitHub's**, or **Not now**.

## Adding a customer or machine without coding
Edit `data/garage.json`. Keep a backup first (**Settings → Export JSON**).

1. Add a customer with a public nickname only:

```json
{
  "id": "snelsons",
  "name": "The Snelsons",
  "role": "customer",
  "room": "kitchen",
  "photo": "images/snelsons/family-960.webp",
  "photoSm": "images/snelsons/family-480.webp",
  "photoAlt": "The Snelsons"
}
```

2. Add a machine in `vehicles` and point it at that customer:

```json
{
  "id": "lg-wm5500hva",
  "category": "appliance",
  "customerId": "snelsons",
  "name": "LG washer",
  "make": "LG",
  "model": "WM5500HVA",
  "photo": "images/lg-washer/washer-960.webp",
  "photoStyle": "photo",
  "specs": [],
  "schedule": [],
  "parts": [],
  "log": [],
  "todos": []
}
```

Categories: `vehicle`, `tractor`, `aircraft`, `appliance`, `other`.

3. Log a job on that machine:

```json
{
  "id": "l-example",
  "date": "2026-12-23",
  "service": "Washer drain check",
  "parts": "drain pump",
  "fluids": "",
  "next": "Tub Clean next month",
  "notes": "",
  "tags": []
}
```

Do **not** put a phone, email, address, VIN, plate, serial or N-number in these public fields. Put those in the Vault from the profile page.

The Snelsons' washer serial stays out of this file. Fox can type it into that washer's Vault.

## Rooms that already have machines
- **Garage:** 2022 Buick Enclave and other vehicles.
- **Barn:** Ford 445C with its hours-based maintenance chart, Satoh S-650G, Lil Red.
- **Hangar:** Owl and Eagle, linked to customer Skysailing. N-numbers and serials stay in each aircraft Vault.
- **Kitchen:** The Snelsons' washer and dryer, plus Fox's Whirlpool fridge. The fridge is Fox's own machine and is not a customer page.
- **Customers:** only Skysailing and The Snelsons. Fox's own items stay in their rooms and are not listed as a customer.

## Vault (encrypted details)
Each vehicle, aircraft, tractor, appliance and customer profile has a **Vault** card.

**How it works**
- The first time, you set a vault password. By default one password covers the whole site; you can switch to one password per vault in Settings.
- When you tap Save, your phone encrypts the details before anything is stored. It uses the browser's built-in WebCrypto:
  - PBKDF2-SHA256 with 600,000 iterations and a random 16-byte salt per vault turns the password into a key.
  - AES-GCM-256 encrypts with a fresh random 12-byte IV on every save.
- Only the scrambled result goes into `data/garage.json`, as `vault: {v, kdf, iter, salt, iv, ct}`.
- The password is never stored. The decrypted details exist only in the page's memory while the vault is unlocked.
- The vault locks when you tap **Lock**, after 5 minutes idle, or when you switch away from the page.

**Honest limits**
- The encrypted data is **public**. Use a long password (12+ characters, or a passphrase of 4+ random words).
- **Nobody can recover a lost password.**
- Encryption protects data at rest. It can't protect an unlocked vault on a phone someone else is holding.

## Request form
Requests go through FormSubmit (free, no account) to the shop Gmail. Name, email, and the "what do you need" note are required; phone and preferred date are optional. After a request is sent, the customer sees a thank-you page and gets an auto-reply saying the request is in the system and on hold.
The porch doorbell uses `#/request`. Each machine still has its own Request button.
**The first request sends a one-time activation email to that inbox.** Click "Activate Form" in it; until you do, requests don't arrive.
Note: the destination email is visible in the page source.

## Files
- `index.html`: the whole app
- `data/garage.json`: all data, including `customers` and each machine's `customerId`
- `js/store.js`: load/save and GitHub sync · `js/vault.js`: encrypted Vault · `js/schedule.js`: due/overdue math · `js/turntable.js`: drag-to-spin viewer · `js/app.js`: UI
- `thanks.html`: page shown after a request is sent

## Credits
- Enclave photos: "2022 Buick Enclave Premium AWD in Quicksilver Metallic" (front left and rear right) by **Elise240SX**, **CC BY-SA 4.0**, via Wikimedia Commons.
- Owl, Eagle, Ford 445C, Keith's Tractor, Lil Red and the LG washer photos: the owner's own photos. Resized, with metadata removed.
- The Snelsons family photo: provided for their customer profile. Resized for the web, with metadata removed.
- Fonts: Big Shoulders Display, Inter, JetBrains Mono (SIL Open Font License) via Google Fonts.
