# Taggies pages

Static pages, served by GitHub Pages at https://taggies.melbry.co. A change on `main` goes live by itself after a minute or two.

| Address | File | What it is |
|---|---|---|
| `/`, `/design` | `index.html`, `design/index.html` | Send visitors to the Taggies page at melbry.co/taggies |
| `/shop-test` | `shop-test/index.html` | The Taggies page itself. melbry.co/taggies shows it in a frame, so keep this address |
| `/shop-test/hitpay-embed-code.txt` | same | The code in the Embed Code section of melbry.co/taggies |
| `/nfc` | `nfc/index.html` | NFC tag page: the owner's form, and the page a finder sees |
| `/nfc/setup` | `nfc/setup.html` | Setup guide, opened by the QR code on the Taggies card |

`CNAME` is the web address GitHub Pages serves from. Keep it.

## Design page

Drawings, colours and options are all inside the page. Don't rename an existing colour `id` once customers have design codes, because the codes store those ids.

## NFC page

The colours, text and inputs are in the `tag-config` block. The layout and lettering are in the `<style>` block at the top.

Two things would break tags already written, so never change them once tags are sold:

- **The address.** Tags hold the full web address, so the page has to stay at taggies.melbry.co/nfc.
- **Slots.** Each input has a permanent `slot` number. Adding, removing or reordering inputs is safe, but never renumber a slot or give an old number to a new input. Slots 4, 7 and 8 belonged to the removed vet clinic inputs and stay reserved. Slot 9 is blood type. New inputs start from `nextSlot`.
