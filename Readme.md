# FindIt — Fr. CRCE Campus Lost & Found Tracker

A web app for reporting and recovering lost belongings on the Fr. Conceicao Rodrigues College of Engineering (Fr. CRCE) campus. Students report lost or found items, get instant search and automatic matches, and claim items through a staff-verified process. Urgent belongings such as phones, wallets, IDs and keys are surfaced first.

**Live demo:** https://findit-tracker.vercel.app/

The project doubles as a showcase of core data structures. Each major feature is backed by a specific structure, and the app includes a "behind the scenes" view for reviewers.

---

## Features

### For students
- **Report an item** as lost or found, with category, campus location, and description.
- **Automatic urgency.** Priority (High / Medium / Low) is set from the item type, so keys and wallets rank above stationery.
- **Instant search** with filters for type (lost / found), category, and priority, plus sorting (most urgent, newest, oldest).
- **Matches.** Reports with matching categories and locations are linked automatically.
- **Claim an item** by explaining how you know it is yours and adding private identifying details that only staff can see.
- **My claims.** Track review updates and pickup status.
- **Mark as found / delete** your own reports once resolved.

### For staff / reviewers
- **Claim review queue** processed strictly in the order received.
- **Approve or reject** claims with a note or required reason, then **confirm the handover** once the student collects the item.
- **Undo staff actions** such as approvals, rejections and handovers.
- **Action history** of recent staff decisions.
- **Urgent items panel** showing the top-priority item and the queue order.

### Categories
Electronics · IDs & Wallets · Books · Keys · Accessories · Other

---

## Data structures behind the features

| Feature | Data structure | Why it is used |
|---|---|---|
| Instant search | **Hash Table** | Keywords and categories are indexed directly, so lookup is O(1) on average without scanning every report. Hash function: `Σ(char × 31ⁱ) % 53` (prime 31, capacity 53). |
| Urgent items first | **Binary Max-Heap** | High-priority items rise to the top in O(log n), so wallets, IDs and keys are never buried. |
| Nearby locations | **Graph + BFS** | Campus rooms and floors (55 spots) are nodes, and BFS finds nearby locations, for example *Gate 1 → Canteen → Lab 302 (2 stops away)*. |
| Claim review | **FIFO Queue** | Claims are reviewed in the order received, which keeps the process fair. |
| Undo | **LIFO Stack** | A 20-action history stack lets staff roll back recent decisions. |

### Default priority levels (as shown in the app)
- **High:** phone, wallet, keys
- **Medium:** calculator, earbuds, charger, glasses
- **Low:** notebook, umbrella, water bottle, stationery

---

## How it works

1. **Post what's lost or found.** Enter the item and where you saw it. Urgency is calculated automatically.
2. **Check instant matches.** The system links reports with matching categories and locations.
3. **Confirm and collect.** Share a private detail only the real owner would know. Once staff verify it, pick up your item.

---

## Roles and demo accounts

| Role | Can do |
|---|---|
| **Student** | Report items, search, claim items, track own claims, mark own reports as found or delete them. |
| **Reviewer (staff)** | Everything above, plus review claims, approve or reject, confirm handovers, undo actions, view action history. |

The login screen has one-click demo accounts:
- **Student:** Siddhraj · 23CS101
- **Reviewer:** Dr. Aris Thorne · Staff

Sign-up uses full name, roll number and password.

---

## Tech stack

> Fill this in with your actual stack. The deployed site is hosted on **Vercel**.

- Frontend: `TODO`
- Backend / storage: `TODO`
- Deployment: Vercel

---

## Getting started

> Adjust the commands to match your project.

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd findit-tracker

# 2. Install dependencies
npm install

# 3. Run locally
npm run dev
```

Then open http://localhost:3000 (or the port shown in your terminal).

---

## Project structure

> Replace with your real folder layout.

```
findit-tracker/
├── index.html / app          # UI
├── src/
│   ├── structures/           # HashTable, MaxHeap, Graph (BFS), Queue, Stack
│   ├── ...
└── README.md
```

---

## Roadmap ideas

- Image upload for found items
- Email or push notifications when a match is found
- Admin analytics (items returned, average time to return)
- Persistent backend storage across sessions

---

## Author

**Siddhraj Nimje** · Roll No. 23CS101
Fr. CRCE Campus Lost & Found

---

## License

`TODO` — add a license (for example MIT) or remove this section.
