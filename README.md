# claude-approve (Claude Report)

Home-screen web app on my phone, called Claude Report. It has two pages: **Approvals**, for approving claude-allow permission requests and seeing "Claude needs you" alerts, and **Board**, the /s status of every Claude project from the Claude Status Mac app, four projects across.

Static files only, no secrets: config.js holds a public push key, a relay address and a message topic. Every approval is signed by a key that never leaves the phone and is checked on the Mac. The board is end-to-end encrypted: the relay only stores ciphertext, and the key reaches the phone inside an encrypted Web Push.
