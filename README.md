# eBoto Web Voting System

A browser-based voting system that runs entirely in the browser using localStorage.

## How to Run

Open `index.html` in your browser — or use VS Code's **Live Server** extension.

## Project Structure

```
voting/
├── index.html        ← Login & registration page
├── admin.html        ← Admin dashboard
├── voter.html        ← Voter ballot
├── css/
│   ├── common.css    ← Shared base styles
│   ├── login.css     ← Login page styles
│   ├── admin.css     ← Admin dashboard styles
│   └── voter.css     ← Voter ballot styles
└── js/
    ├── state.js      ← LocalStorage persistence & app state
    ├── helpers.js    ← Utilities, toasts, modals
    ├── login.js      ← Authentication logic
    ├── admin.js      ← Admin panel rendering
    ├── voter.js      ← Ballot rendering
    └── main.js       ← Bootstrap, routing & event wiring
```

## Default Credentials

- **Admin** — Username: `admin` / Password: `admin123`
- **Officer** — Username: `officer` / Password: `officer123`

## Notes

- All data is stored in the browser's localStorage — no backend server required.
- To reset all data, clear your browser's localStorage for this site.
