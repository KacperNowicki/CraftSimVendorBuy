# Changelog

## 1.5.1 - 2026-12-02

- A CraftSim queue redraw that failed could leave the button stuck on "CraftSim is updating its queue" until the queue redrew successfully.
- The tooltip's missing count now covers only reagents this merchant sells; the rest are listed as "sold elsewhere". After buying everything a vendor sells, the reason no longer reads like a failure.
- An empty Craft Queue no longer shows the green "all reagents acquired" check.
- A batch only counts as delivered once its gold has been spent, so the same reagent arriving from loot, trade or a manual buy can't start the next batch early and overbuy. Gold coming in during a batch (selling junk) doesn't hold it up.
- A click meant to cancel or recover no longer starts a new order when the old one ended a moment before it landed.
- The recovery action becomes clickable again after a late partial delivery.
- After a failed purchase, reagents later taken from the bank, mail or the auction house are no longer counted as vendor deliveries or subtracted from CraftSim's Auctionator list.
- Duplicate CraftSim entries for one vendor item are summed instead of taking the largest, which could underbuy.
- Low merchant stock is no longer reported as "Not enough gold".

## 1.5.0 - 2026-12-01

- Supports WoW 12.1.7 (interface 120107) and loads cleanly on WoW Forever (interface 16001). CraftSim doesn't run on Forever yet, so there the button stays inactive and explains why.
- Events a client doesn't know are skipped instead of stopping the addon from loading.
- Gold amounts use `C_CurrencyInfo.GetCoinTextureString` when available.
- The release package now contains only the files the game loads.

## 1.4.0 - 2026-11-03

- Batches return to 10,000 items by default (1.3.0 capped them at 5,000 items / 5 requests). Configure with `/csvb batch <n>`.
- One batch now spans several reagents, so small mixed orders finish in one round trip. A hard cap of 50 requests per batch remains.
- Items sold in bundles round up to a whole bundle so the queue can complete; `/csvb roundup off` restores the old round-down behaviour. The cost estimate counts whole bundles.
- Duplicate CraftSim entries for one purchasable item (CraftSim's soulbound-alternative mapping) are merged conservatively instead of skipped.
- The Auctionator warning clears when a new order starts.
- Item-info events only trigger a CraftSim recalculation when they name a reagent being shown, avoiding repeated queue scans while a merchant's items load.
- Completed purchase receipts are dropped instead of re-read on every bag update.
- Supports WoW 12.1.5 (interface 120105).

## 1.3.0 - 2026-10-28

- Request groups of up to five calls / 5,000 items per batch with a 0.05-second pause.
- Progress refreshes reuse the running order instead of recalculating the CraftSim queue.

## 1.2.0 - 2026-10-20

- One click buys the whole order in confirmed, spaced batches; click again to cancel.
- Orders stop on merchant close, tab change, queue refresh, purchase errors or stalled delivery.

## 1.1.0 - 2026-10-20

- Optional Auctionator sync: CraftSim's shopping-list entries decrease as vendor items arrive.
- Receipt tracking from bag counts, shopping-character support and a refreshed icon.

## 1.0.0 - 2026-09-11

First public release.

- Buy missing CraftSim Craft Queue vendor reagents with a real button click.
- Compact merchant title-bar button with an original shopping-bag icon.
- Exact itemID matching, fresh CraftSim queries and gold-only purchases.
- Respect vendor stock, bundles, maximum purchase sizes and available gold.
- Optional debug output through `/csvb debug on` and `/csvb status`.
