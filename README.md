# BookFlow — Live Slot Booking Website Template

Thank you for purchasing **BookFlow**! This is a zero-dependency, single-file HTML5 booking system with real-time double-booking protection, WhatsApp confirmations, optional Telegram alerts, and a built-in Owner Admin Panel.

Works for gaming lounges, sports turfs, studios, salons, clinics, and any appointment-based business.

---

## What's Included
* `index.html` — Complete customer booking site + PIN-protected Owner Panel.
* `README.md` — This 5-minute setup guide.

---

## Step 1: Customize Your Business (2 Minutes)
1. Open `index.html` in any text editor (VS Code, Notepad, or GitHub's built-in mobile editor).
2. Scroll to the `const CONFIG = { ... }` block inside the `<script>` tag.
3. Update your:
   * `brand` details (name, tagline, hours, address, Google Maps link, currency symbol).
   * `theme` hex colors (`accent`, `bg`, `surface`).
   * `booking` window (`daysAhead`, `startHour`, `endHour`, and `whatsappNumber` with country code, no `+` sign).
   * `resources` list (add, remove, or rename rooms, stations, turfs, or services with your own hourly prices).
   * `admin.pin` (change the default `"1234"` to your private PIN).

> **Tip:** If you open `index.html` right now without setting up Firebase, it automatically runs in **Demo Mode** using your browser's local storage so you can test the full booking flow immediately.

---

## Step 2: Connect Free Firebase Realtime Database (2 Minutes)
Firebase gives you real-time slot locking across all customer phones for free (Spark Plan).

1. Go to [console.firebase.google.com](https://console.firebase.google.com) and click **Create a project**.
2. In the left sidebar, go to **Build → Realtime Database** and click **Create Database**.
3. Choose your nearest region and start in **Test Mode** (or paste the rules below).
4. Copy your Database URL at the top of the Data tab (it looks like `https://your-project-default-rtdb.firebaseio.com`).
5. Paste that URL into `CONFIG.firebase.databaseURL` inside `index.html`.

### Recommended Firebase Security Rules
Go to **Realtime Database → Rules** and publish:
```json
{
  "rules": {
    "bookings": {
      ".read": true,
      "$date": {
        "$slotId": {
          ".write": "!data.exists() || newData.val() == null"
        }
      }
    }
  }
}
