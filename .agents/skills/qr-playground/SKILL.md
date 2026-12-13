---
name: qr-playground
description: Run the QR code builder locally or share it through ngrok for testing on another device.
---

From the repo root with Node.js 22+, run `npm ci` on a fresh checkout, then:

```sh
npm run build:playground && npm start -w @pga/qr-codes-playground
```

Open http://localhost:3100/builder. Use the production build above for ngrok: Next.js can block dev resources over the tunnel. Rebuild and restart after code changes.

If the user wants a public link, run `ngrok http 3100` in a second terminal with `NGROK_AUTHTOKEN` set or ngrok already configured. Keep both processes running and share the HTTPS forwarding URL with `/builder` appended.

Verify in the browser: enter `https://pga.com`, then `https://example.com`. Confirm the QR preview appears and changes. A 200 response alone doesn't verify generation.
