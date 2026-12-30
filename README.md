# Nebula

**English** | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | [Español](README.es.md)

A password vault that runs entirely in your browser. There is no account and no server: entries are saved in your browser's `localStorage` on your own device.

**Live demo:** https://nebuula.vercel.app/

> **Entries are not encrypted.** Anyone who can open your browser profile can read them. Treat Nebula as a small local tool, not as a replacement for an audited password manager.

## Features

- Save a site, login and password together
- Generate a 16 character password using the browser's secure random numbers
- A strength meter that runs from Weak to Maximum as you type
- Show, hide and copy individual entries
- Search by site or login
- Edit entries, and confirm before deleting one or wiping the vault
- Import a CSV exported from Chrome, Brave or Google Password Manager, or export the vault in the same format (`name,url,username,password,note`)

## Built with

React 18, Vite, Tailwind CSS 3, react-toastify and uuid.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # production build
```

## Good to know

- The vault is stored under the `localStorage` key `nebula-v1`.
- Clearing your browser data erases every entry. Export first if you want a backup.
- The exported CSV contains your passwords in plain text. Delete it once you are done with it.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md) before opening a pull request. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## License

All rights reserved. The code is public so you can read it, but you may not copy, change, redistribute or sell it without written permission. See [LICENSE](LICENSE).
