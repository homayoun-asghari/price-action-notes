# Price Action Notes (2022)

One page, made on **12 January 2022**: an annotated XAUUSD chart titled *"Support zone breakout
and pullback"*, with a written walkthrough of what four different groups of traders are doing at
each of four marked points.

That is the whole document. This repository is small on purpose.

---

## Provenance

> Reconstructed in 2026 from a filesystem archive. This work was never under version
> control at the time. **The commit date is the real modification time of the original
> file**, recovered with `stat`: `2022-01-12 08:22:46 +0330` (Iran local time). The commit
> dated 2026 is the README and the extracted text, and is labelled as such.

No date here was inferred. The embedded screenshot carries its own independent timestamp in the
macOS menu bar — *Wed Jan 5, 1:39 PM* — and its filename is `Screen Shot 2022-01-05 at 1.39.30 PM`,
one week before the Pages document was saved.

## The document

The chart is Gold Spot / U.S. Dollar, 1-hour, OANDA, captured from TradingView. A support zone is
drawn as a purple band across roughly 1849–1852. Price sits on it for two days, breaks down through
it on 22–23 November 2021, pulls back into the underside of the zone, and then falls hard.

The text below the chart reads, verbatim:

> **A:** 1. traders enter short to catch the breakout
> 2. Point B trader's stop triggered
>
> **B:** enter long based on support zone
>
> **C:** 1. some traders decide to take profit
> 2. Some enter to catch breakout failure
>
> **D:** 1. some traders who missed the original breakout enter in short side
> 2. Some enter who catch the original breakout add to their positions
> 3. The point B buyer suffered and exit from their position
> 4. The trader who enter in long side in point C take their profit

## Why this one page is worth keeping

It never says what *to do*. There is no entry rule, no stop, no target, no "buy here". Every one
of the nine numbered items describes **somebody else's** position and what is happening to it. The
level is not treated as a line that price respects; it is treated as a place where four groups of
people have committed money and where their exits are stacked on top of each other.

Point D is the payload. Four different actors do four different things at the same price at the
same moment — two of them buying pressure being removed, two of them selling pressure being added
— and that is offered as the explanation for why the move accelerates there. That is order-flow
reasoning written out longhand, by someone reading a chart and asking who is trapped.

## Layout

```
pages/    price action 1.pages          the original Apple Pages document
text/     price-action-1.md             machine-extracted text
chart/    support-zone-breakout-and-pullback.png
          preview-page-1.jpg
```

`chart/support-zone-breakout-and-pullback.png` is the raw screenshot embedded in the document,
extracted byte-for-byte. **The A/B/C/D letters are not in it.** They are Pages shapes drawn on top
of the image, so they exist only in the `.pages` file. The PNG is a full-desktop capture, not a
cropped chart — the browser chrome, tab bar, and dock are all in frame.

`chart/preview-page-1.jpg` is Apple's own render of page 1, stored inside the Pages file. It shows
the composed layout with the title in place.

## What is wrong with it

- **The screenshot is a whole-desktop capture**, dock and menu bar included, dropped into a
  document meant to be read by someone else. It was never cropped.
- **The annotation letters live only in the Pages layer.** Anyone reading the extracted text or
  the raw PNG gets the commentary and the chart but no way to tell which point is which. The
  document does not survive being converted to any other format.
- **The zone is drawn, not defined.** Nothing in the page says how the support band was chosen or
  how wide it should be.
- **Spelling and grammar are unedited** — *"The point B buyer suffered"*, *"Some enter who catch
  the original breakout"*.
- **No date on the chart itself and no instrument label in the text.** The document says "support
  zone breakout and pullback"; you have to read the pixels to learn it is gold in November 2021.

## Attribution

The chart data and the charting interface are **TradingView** (OANDA XAUUSD feed); the screenshot
is of their product and their UI is visible throughout it.

The way of reading the chart is not original. It is the multiple-timeframe, who-is-trapped-here
approach taught in **Lance Beggs' *YTC Price Action Trader*** (all six volumes were on the same
archive drive), and the framing of a level as a place where other participants' orders are stacked
comes from that series. The psychological framing behind it is **Mark Douglas** — visible in the
screenshot itself, where two of the six open browser tabs are Mark Douglas lectures on YouTube, and
a third is Forex Factory.

What is mine is the specific reading of this specific chart.

## Reading it

The `.pages` file opens in Apple Pages (macOS/iOS) or Pages on iCloud, and that is the only way to
see the annotations in place. Everything else is in `text/` and `chart/`.


## Previews

**GitHub cannot display `.pages` files.** Every source file here has a rendered image under `previews/`, extracted in 2026 from the Pages bundle's own stored preview render. These are renders of the committed originals, not new work, and they are added in a clearly dated 2026 commit.

- `previews/pages/price action 1-2.jpg`
- `previews/pages/price action 1-3.jpg`
- `previews/pages/price action 1.jpg`
