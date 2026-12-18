# FiberMeter — Fiber Network Product Hackathon submission

Track: Merchant & Retail (Track 1)

## One-liner
Pay-as-you-go micropayments for Indonesian warung, cafés, Wi-Fi, printing, and digital goods on Fiber Network.

## Links
- Live demo: https://ilhamzjr.github.io/fibermeter/
- Pitch / demo video page: https://ilhamzjr.github.io/fibermeter/pitch.html
- Repository: https://github.com/Ilhamzjr/fibermeter

## Problem
Tiny sales (coffee, one hour of Wi-Fi, printing, a song request) are uneconomical with card/e-wallet minimums and slow settlement. Small merchants need instant, near-free payments for 1–8 CKB sales.

## Product
1. Merchant picks an item and CKB amount and creates a Fiber invoice.
2. Customer pays over a Fiber payment channel using the invoice code.
3. Merchant dashboard records settled sales instantly.

## Honest scope
The hosted demo runs in demo mode: channel settlement is simulated in-browser so judges can test with zero capital and no node setup. The interface includes an optional merchant Fiber node RPC field; production deployment connects that endpoint for real invoice creation and payment verification on Fiber, with channels settling to CKB.

## Why Fiber
Payment channels give instant, low-fee micropayments without waiting for on-chain confirmation on every sale — exactly what merchant retail micropayments need.
