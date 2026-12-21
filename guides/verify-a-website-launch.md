# Verify a website launch

## When to use

At launch, migration or hand-over of any website, public or private: a small business site, a portfolio, a landing page. Run it after the build is finished and before you tell anyone the site is live.

## Inputs you supply

- The build or revision you intend to release (a version label, commit id or dated copy).
- The approved address (hostname) and who the site is for.
- The two or three actions a visitor must be able to complete (for example "send an enquiry", "find opening hours").
- A fake test identity and a test inbox or other destination you control.
- A name for each check's owner (it can be you).

## Steps

1. Write down the revision, the address, the audience and the critical visitor actions. List which checks below apply and who owns each.
2. Open the real address in a clean session (private window, no saved logins). Confirm it serves the expected build, the certificate is valid, the plain `http://` address redirects to `https://`, and every key page loads without errors. Keep draft and staging pages out of search results (no links to them, a "do not index" setting where your host offers one).
3. If the site should appear in search: confirm the sitemap file opens and lists the pages you want, with the final address. Record "submitted" and "indexed" as two separate facts; submitting does not mean indexed. If you use analytics, trigger one test visit and confirm it shows up in the right property.
4. Test every form that matters with unique dummy text (for example "test-0412-a"). Confirm the same text arrives at the real destination. Also try an invalid entry and confirm the error message helps. Record both the page result and the destination result.
5. Check the small public details: the browser tab icon, the link preview when the address is pasted into a private chat, and the page at phone width (about 375 px). Compare delivered image sizes with the budget you agreed and look at the compressed images to be sure they still read.

## The check

Each check has a result, a piece of evidence and an owner. **Hold the launch** if any of these is true: wrong build or address, broken certificate, a critical form that does not deliver, or a required check still open. If you allow an exception, name it and name who accepted it.

## What to save

A one-page launch record: revision, address, date, a table of checks (result, evidence, owner), exceptions, and the unique test strings you used. Do not save real customer data or passwords.

## Short example (invented)

*Larch Street Bakery site, revision "2024-spring-v3", address `www.larchstreetbakery.example`.*

| Check | Result | Evidence | Owner |
|---|---|---|---|
| Address serves the v3 build | Pass | Footer shows v3, clean window | You |
| Certificate and redirect | Pass | Padlock, http redirects | You |
| Order-enquiry form delivers | Pass | "test-0412-a" arrived in the shop inbox | Shop owner |
| Invalid email shows a clear error | Fail | Page reloads blank | You |
| Phone width, home page | Pass | 375 px screenshot | You |

Decision: HOLD. The invalid-email error is a required check. Fix, rerun that row, then release.
