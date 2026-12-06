# Notes — Funniest Screenshot On Your Phone

- Bounty: https://make.fun/bounty/u-mfnakmal-funniest-screenshot-on-your-phone-69321c41
- Prize: $2 in USDC, 5 places. Deadline: 6 Dec 2026, 23:25 WIB.
- Entry: a fake iMessage screenshot (PNG, 583×1024, 216,126 bytes; gate is whole PNG/JPEG, ≤1 MiB, ≤1024×1024). The chat:
  - Mum: "who is NETFLIX and why does he take $15.99 from your father every month"
  - Me: "mum please"
  - Mum: "I have blocked him. he seemed nice in the emails"
  - Me: "MUM"
  - Mum: "tell NETFLIX I said hello"
- `main.ts` embeds the PNG as base64, decodes it, checks the PNG signature, the 1 MiB cap and the 1024×1024 cap, and writes `/output/entry.png` (`$MAKEFUN_OUTPUT_DIR` if set). Fully deterministic, no network at run time.
- `entry.png` in this repo is the same image, kept as a visible preview of what the program writes.
- Run: `MAKEFUN_OUTPUT_DIR=/output node main.ts`
