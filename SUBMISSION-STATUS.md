# HSK Chain Horizon Hackathon — Submission Status

Track 1 — AI Agent Trading. Solo entry by Sandi ("jepee", DoraHacks).
Deadline: **3 Dec 2026, 11:00 WIB**. Prize: 12,000 USDT ($6,000/track; 1st $3,000).
Hackathon: https://dorahacks.io/hackathon/hskchainseoul/detail

## Step status (updated 1 Dec 2026 ~08:30 WIB)

| # | Step | Status |
|---|------|--------|
| 1 | Re-verify state (tests + on-chain) | ✅ DONE 1 Dec 08:21 WIB |
| 2 | Telegram bot | ⏸️ BLOCKED — needs Sandi via BotFather (see below). Does NOT block submit. |
| 3 | Demo video (58s, English) | ✅ BUILT 1 Dec — `video/hsk-agent-demo.mp4`. YouTube upload PENDING (browser step). |
| 4 | GitHub repo public | ✅ DONE — https://github.com/sandi215/hsk-chain-agent (created 23 Nov). 1 Dec updates uploaded via Contents API (README, LICENSE, SUBMISSION-STATUS.md, agent/state.json). |
| 5 | Submit Build on DoraHacks | ⏳ PENDING — browser step (needs DoraHacks OTP from Gmail). |

## Verified state (1 Dec 2026, 08:21 WIB)

- `forge test`: **11/11 pass**. Agent `vitest`: **12/12 pass**.
- HSK testnet (chain 133), RPC https://testnet.hsk.xyz, explorer https://testnet-explorer.hskchain.net
- Vault `0xedf7072f329ae9f095c7b49ce5af1011c787f56b`: **tradeCount = 6**, **NAV = 1,689**, pool price **$0.088797**, paused = false
- Pair `0x2e28906B86A0d1857f08ebe84C733DF3D112f654`: WHSK 0.0657 / mUSDC 5,968
- Agent wallet `0x83291a838d361a2cB73869EB26ED9Fa140F0256D` (testnet only): **0.00495 tHSK** left
- Live trades (all receipts status 1):
  - 23 Nov: 4 sells — `0xd7e5d756…`, `0x4c718a33…`, `0x2d75bd96…`, `0x007781f3…`
  - 1 Dec 08:21 WIB: sell 0.000374 WHSK `0x31dd0558bcb290c2b07b65a08709b8a7cdbef6993e9ec0526b830312efa5d086` (block 36450718, pool +1361bps)
  - 1 Dec 08:22 WIB: sell 0.000368 WHSK `0xa92fc549065b87287b938633b958b0789467b1a30f17ebdf7fa86b3a70fe1ed9` (block 36450753, pool +1233bps)
  - Pool pushed $0.0949 → ~$0.0888 toward the $0.08 peg (ref CoinGecko $0.079909)
- Reference price live: CoinGecko $0.079909, MEXC $0.07776 (1 Dec 08:21 WIB)
- `agent/state.json` holds all 6 trades. No secrets in repo (`.env` gitignored; repo tree verified clean 1 Dec).

## Demo video

- File: `video/hsk-agent-demo.mp4` (58s, 1280×720, English narration via Piper en_US-lessac-medium)
- Scenes: title → strategy (pool $0.090788 vs ref $0.079909, +1361bps → SELL) → 2 live trades with tx hashes → on-chain risk limits + tests → end card with repo link
- YouTube link: **TBD — upload pending (browser step, cloud Env 1 + file attach, proven pattern)**
- Suggested title: "HSK Agent — AI Agent Trading on HSK Chain | HSK Chain Horizon Hackathon"
- Suggested description: "Autonomous AI trading agent for Track 1 of the HSK Chain Horizon Hackathon. Reference-peg mean reversion on a WHSK–mUSDC pool, with on-chain risk limits in HskAgentVault. 6 live trades on HSK testnet. Code: https://github.com/sandi215/hsk-chain-agent"

## Telegram bot — steps for Sandi (HP, ~3 menit)

The agent CANNOT create a Telegram bot itself (BotFather needs a user account).
`agent/src/bot.ts` is ready; once the token exists, set it in `agent/.env` as
`TELEGRAM_BOT_TOKEN=<token>` and restart with `npm start`.

1. Open Telegram, search **@BotFather**, tap Start.
2. Send `/newbot`, follow the prompts (name e.g. "HSK Agent", username must end in `bot`, e.g. `hsk_agent_trader_bot`).
3. BotFather replies with an HTTP API token like `123456:ABC-DEF...` — copy it.
4. Send the token to Yua (chat). Agent sets it in `.env` and verifies `/status`, `/pnl`, `/trades`.
5. (Optional) In BotFather: `/setcommands` → paste: `status - NAV, positions, pool/ref/deviation`, `pnl - profit and loss`, `trades - recent trades`, `pause - pause trading`, `resume - resume trading`, `set - set a risk parameter`.

## ⚠️ Mainnet caveat (keputusan Sandi, BUKAN bagian submit ini)

The hackathon rules say: **projects without a smart-contract deployment on HSK
Chain MAINNET automatically lose demo eligibility.** This entry is testnet-only
by design (no money spent). If Sandi wants demo eligibility, the separate step
is: buy HSK on a CEX + bridge to HSK mainnet, then deploy the vault + venue
(gas ~$0.01–0.08). That needs his explicit go + funding — do NOT do it silently.

## Remaining browser steps (for parent agent)

1. **YouTube upload** (cloud Env 1, file attach `video/hsk-agent-demo.mp4`):
   channel Sandi Xhunter, Public, title + description above. Record the URL here.
2. **Update README video link**: edit `README.md` line "YouTube link: TBD" to the
   real URL, re-run `python3 upload-hsk-agent.py upload --repo hsk-chain-agent`.
3. **DoraHacks Submit Build** (cloud Env 1): https://dorahacks.io/hackathon/hskchainseoul/detail
   → Submit Build. Login = email sandixhunter@gmail.com + OTP code from Gmail
   (parent fetches via verification_code flow). Form fields: build name "HSK Agent",
   Track 1, repo https://github.com/sandi215/hsk-chain-agent, demo video = YouTube URL,
   description from README/DESIGN.md. Verify status shows "Under Review" / submitted
   and record the build link here.
4. **Do NOT create a team** (Create Team modal fails silently — known DoraHacks quirk;
   team name + track are set at Submit Build).

## Links

- Repo: https://github.com/sandi215/hsk-chain-agent
- Vault: https://testnet-explorer.hskchain.net/address/0xedf7072f329ae9f095c7b49ce5af1011c787f56b
- Pair: https://testnet-explorer.hskchain.net/address/0x2e28906B86A0d1857f08ebe84C733DF3D112f654
- Tx 5: https://testnet-explorer.hskchain.net/tx/0x31dd0558bcb290c2b07b65a08709b8a7cdbef6993e9ec0526b830312efa5d086
- Tx 6: https://testnet-explorer.hskchain.net/tx/0xa92fc549065b87287b938633b958b0789467b1a30f17ebdf7fa86b3a70fe1ed9
- DoraHacks build: **TBD**
