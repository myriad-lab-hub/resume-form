# Handoff: resume-making side gig

Last updated: 2027-01-01. This repository is public, so keep personal details, customer data and private links out of this file.

## Goal
Earn an extra ₱500–2,000 a week by making resumes at ₱125 each (PDF + Word). This is an estimate of what a few orders could bring, not a guaranteed income.

## What exists
| Item | Where | Notes |
|---|---|---|
| Shop page | `shop/index.html`, https://myriad-lab-hub.github.io/resume-form/shop/ | Barong style, fits one screen, swipeable strip of 13 designs |
| Order form | `index.html`, https://myriad-lab-hub.github.io/resume-form/ | No login, saves nothing, watermarked preview, no downloads |
| Resume maker | Private "Resume maker" page on claude.ai | 13 designs, PDF and Word downloads, saved customers, writing check |
| QR poster and QR code | Sent in the chat | Both point to the shop page; not stored in this repository |
| Shop design options | Private "Shop page options" page on claude.ai | 7 designs that were compared |

## How an order works
1. Customer fills the form and taps **Copy my details** (text starts with `RESUME1:`).
2. Customer pastes it in chat and sends a photo separately.
3. Check that the GCash payment arrived.
4. In the maker, open **Paste a customer's details**, tap **Fill the form**, add the photo, proofread.
5. Download PDF and Word, send them, then delete the saved customer when no longer needed.

## Decisions
- The seller is the paywall: payment is checked by hand. A browser-only paywall can be skipped.
- The maker stays private. Only the shop page and order form are public.
- The order form saves nothing. The maker still saves customers in the seller's browser.
- Shop design: Barong (white and navy), with a yellow price and a red order button.
- The strip glides, can be swiped or dragged, and restarts 0.15 seconds after release.
- Order form restyled to match, in Taglish. The **Copy my details** wording was kept because the shop page names it.
- The maker's **Standard** design follows the resume-builder skill (no photo, address or references). Use another design if an employer asks for those.
- The Word file always uses the Standard layout.

## Next steps
- [ ] Do one pretend order on a real phone, from the shop link to opening both downloaded files.
- [ ] Open a downloaded Word file in Microsoft Word.
- [ ] Add a shop name and Facebook/Messenger link to the shop page and QR poster. Neither has one yet.
- [ ] Back up the maker's source in a **private** repository. It is not in this one.
- [ ] Scan the QR code with a phone before printing.
- [ ] Post the shop link in Facebook or barangay groups, following each group's rules.
- [ ] After a few orders, review the price and which designs people pick.

## Notes for whoever edits this next
- `index.html` (order form) is generated from the maker's source with `build-customer.py` and `restyle.py`. Those are **not** in this repository, and were only in a temporary cloud session. Without them, edit `index.html` directly.
- `shop/index.html` is edited directly. The shop page's font license is in `shop/OFL.txt`.
- Testing was done in a simulated browser only: no real phone, Messenger in-app browser or Microsoft Word.
- GitHub Pages deploys from `main`. Renaming the repository would break the links and the QR codes.
