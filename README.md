# Ledger Taproot exposure checker

A free, open-source page that checks whether a Bitcoin Taproot (`bc1p…`) address fits the risk profile of the December 2026 Ledger Bitcoin app nonce flaw.

**▶ Use it:** `https://<your-github-username>.github.io/ledger-taproot-checker/`
**Or offline:** download [`index.html`](index.html) and open it in your browser.

> [!WARNING]
> **This tool never asks for your recovery phrase, private keys, or a signature.** It reads only public addresses. Anyone, any site, or any "support agent" asking for your 24 words is a scammer. Ledger will never call, DM, or ask for your recovery phrase.

## The flaw in short

On 11 December 2026 Ledger warned that Taproot accounts may be at risk if they **sent** bitcoin using the **Ledger Bitcoin app older than 2.6.0**.

- Versions before 2.6.0 drew Schnorr signing nonces straight from the device's random-number generator instead of the BIP-340 recommended method. With enough signatures from one Taproot address, an attacker can work out its private key.
- Galaxy Research counted about **52,000 Taproot addresses holding ~1,211 BTC** that had each signed **~55 or more** inputs, the approximate exposure line. That is an upper bound: the chain does not show which wallet signed.
- **22 addresses were drained** between 1 and 10 December 2026 (~1.1–1.19 BTC). Each had signed at least 61 times.
- Version **2.6.0** (released 12 November 2026) fixes it.

**Not affected:** your recovery phrase; native SegWit (`bc1q`), nested SegWit (`3…`) and legacy (`1…`) addresses; Taproot accounts that have only received.

Ledger says to treat the **whole Taproot account** as at risk if any of its addresses sent with an old app. Moving to the next address in the same account is not enough.

## What the checker does

For each address you paste, it reads the public transaction history from an [Esplora](https://github.com/Blockstream/esplora) API (default: mempool.space) and:

| Check | Why |
|---|---|
| Counts key-path Schnorr signatures (inputs spent from the address) | The attack needs many signatures from one key |
| Splits them into before and after 12 Nov 2026 | Signatures before 2.6.0 shipped can only have come from an old app |
| Looks for repeated nonce values (R) | A repeat means anyone can compute the key right now |
| Shows the current balance | What is at stake |

Verdicts: **Key exposed · High risk · Check app version · Move if Ledger · Not at risk · Not affected**.

## Limits, read these

- **It cannot tell which wallet signed.** Nothing on chain records the device or app version. A high count matches the risk profile; it does not prove you used a Ledger. Only you know if you signed with a Ledger on an app older than 2.6.0.
- **It checks addresses, not accounts.** Paste every address of your Taproot account you have used. A low count on one address does not clear the account.
- **The ~55 threshold is an estimate** from reporting on Galaxy Research's analysis, not an official Ledger figure. You can change it under *Settings*.
- **Privacy:** the block explorer sees your IP address and the addresses you check, and can link them. For privacy, set your own mempool or Esplora server under *Settings*, or use Tor.
- Very busy addresses are scanned up to 2,000 transactions.

## If you are at risk

1. Update the Bitcoin app to **2.6.0 or later** in Ledger Wallet (update the device OS first if asked). Update only through Ledger Wallet.
2. **Move your Taproot funds today.** Ledger recommends a **new recovery phrase** made on a device running 2.6.0. At least, use a different account or a native SegWit (`bc1q`) address.
3. **Original Nano S** does not get 2.6.0: send Taproot funds to a native SegWit (`bc1q`) account now, with a fee high enough to confirm fast, and do not use Taproot on that account again.
4. Always check the destination address on the device screen.

## Run it yourself

No build step and no dependencies. It is one HTML file.

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk should also work.

## Deploy your own copy

1. Fork or push this repo to GitHub.
2. Go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/pages.yml` publishes the page.

## Sources

- Ledger on X, 11 Dec 2026: https://x.com/Ledger/status/2131323321278943706
- Galaxy Research figures via crypto.news: https://crypto.news/ledger-bitcoin-wallet-flaw-could-expose-over-1200-btc-galaxy-warns/
- Decrypt: https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw
- Crypto Briefing via TradingView: https://www.tradingview.com/news/cryptobriefing:09cbae322094b:0-ledger-ties-about-one-bitcoin-to-potential-exploit-of-taproot-security-flaw/

## Disclaimer

Not affiliated with Ledger. Not financial advice. Provided as is, with no warranty. Follow Ledger's official guidance.

## Licence

[MIT](LICENSE)
