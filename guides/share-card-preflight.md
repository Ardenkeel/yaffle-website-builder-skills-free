# Share card preflight

## When to use

Before launching or handing off any page that will be pasted into chat or social posts: a landing page, an offer page, an invite link.

## Inputs you supply

- The page address you will share and what the page is about.
- The image you plan to use (an address that works without logging in).
- A private chat or preview tool where you can paste the link.

## Steps

1. Write down the expected destination and the page's subject. Write a title and a short description that describe exactly that page.
2. View the page's source and find the document title, the description and the "Open Graph" tags (the og:title, og:description, og:image and og:url entries). Make sure the page and image addresses are complete, starting with `https://`. Confirm the image belongs to the offer and survives being cropped to a wide card.
3. Request the image address on its own, in a clean window with no login. Then paste the page link into a private preview and compare its text, crop and destination to your brief.
4. Record each mismatch, fix, and retest. Some platforms keep an old preview for a while; if so, note the cached result and check the raw tags independently.

## The check

The card describes the linked page. The image loads. Important text or art is still legible at card size. The link lands on the expected page.

## What to save

A screenshot of the card as shown, the tag values you set, and the image address.

## Short example (invented)

*Bakery "Order a celebration cake" page.* The preview showed the home-page title and a cropped logo. Fix: set og:title "Order a celebration cake", a 120-character description, and a 1200 by 630 photo with the cake centred. Retest in a private chat: title, picture and the link to the order page are all correct.
