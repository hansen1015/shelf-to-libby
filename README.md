# Shelf → Libby

Check which books on your Goodreads **Want to read** shelf your library has on **Libby**, and how long the wait is.

**Use it:** http://gh.xingxingkho.com/shelf-to-libby/

## How to use

1. **Export your Goodreads shelf.** Sign in at [goodreads.com/review/import](https://www.goodreads.com/review/import), click **Export Library**, wait a moment, and download `goodreads_library_export.csv`.
2. **Upload the CSV** on the page. Only books on your `to-read` shelf are used.
3. **Add your library (or libraries).** Search by name, for example "Los Angeles Public" or "Toronto", and click the result. Add every library you have a card for. Your choices are remembered in your browser.
   Your book list and last results are remembered too, so next time you can skip steps 1 and 2.
4. **Click "Check my to-read list".** For each book you'll see:
   - **Available now**: you can borrow it today.
   - **N on hold · ~X d**: number of people waiting and the estimated wait in days.
   - **Not found**: that library doesn't have it.

   Click a result to open the title on your library's site, where you can borrow it or place a hold in Libby.

Each library shows eBook and Audiobook on separate lines. Filters let you show only books available now, hide books no library has, choose eBooks only, audiobooks only or both, and sort by availability or title.

## Buying books no library has

If every library you added is checked and none has a book available now, its row gets a **Buy a copy** section:

- **Store links:** one-click searches at Kobo, Google Play Books and eBooks.com, which commonly sell EPUBs with a downloadable `.acsm` (open it in Adobe Digital Editions) or plain `.epub`. Whether the download is offered depends on the publisher, so check the store page.
- **Prices (optional):** paste a free Google Books API key in step 4 and the page looks up the Google Play Books price in your chosen country, with a **Find prices** button to do every unavailable book at once. Google is the only store with a public price lookup, so Kobo and eBooks.com are links only. Without a key you still get the store links.

The API key and country are stored only in your browser. Restrict the key to the Books API and to this site's address in Google Cloud so it can't be used elsewhere.

## Why a CSV and no login?

- **Goodreads** retired its public API, so there is no way for a web page to read your shelf directly. The CSV export is the supported route.
- **Libby/OverDrive** publishes its catalogue and availability publicly. Checking availability doesn't need your library card or any login.

## Privacy

Everything runs in your browser. Your CSV is never uploaded. The page sends only book titles/authors to OverDrive's public catalogue API (`thunder.api.overdrive.com`) to look up availability. Your chosen libraries, store country, Google Books API key (if you add one), looked-up prices, filter, format and sort settings, your to-read list (titles and authors only) and the last results are saved in your browser's `localStorage`, so they're still there next visit. Nothing is refreshed until you upload a new CSV (to replace the list) or click **Check my to-read list** (to refresh availability). **Forget saved list** deletes it.

## Limitations

- Books are matched by ISBN, or by title plus author surname. Unusual editions, translated titles or box sets may be missed or matched wrongly, so double-check surprises.
- Availability can lag the live Libby app by a few minutes.
- Only OverDrive/Libby libraries are searched, not Hoopla, cloudLibrary or others.
- It uses an undocumented public API, which OverDrive could change.
- Store search links open the stores' own search pages; I could not test the Kobo and eBooks.com links automatically because those sites block scripts, so tell me if one is broken.
- It doesn't place holds or read your loans. That would need your Libby account.

## Run or host your own copy

It's a single static file, `index.html`, with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **GitHub Pages:** fork this repo, then Settings → Pages → deploy from the `main` branch, `/ (root)`.

## Not affiliated

This is an independent project, not affiliated with or endorsed by Goodreads, Libby or OverDrive.

## License

MIT, see [LICENSE](LICENSE).
