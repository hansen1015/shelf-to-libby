# Shelf → Libby

Check which books on your Goodreads **Want to read** shelf your library has on **Libby**, and how long the wait is.

**Use it:** http://gh.xingxingkho.com/shelf-to-libby/

## How to use

1. **Export your Goodreads shelf.** Sign in at [goodreads.com/review/import](https://www.goodreads.com/review/import), click **Export Library**, wait a moment, and download `goodreads_library_export.csv`.
2. **Upload the CSV** on the page. Only books on your `to-read` shelf are used.
3. **Add your library (or libraries).** Search by name, for example "Los Angeles Public" or "Toronto", and click the result. Add every library you have a card for. Your choices are remembered in your browser.
4. **Click "Check my to-read list".** For each book you'll see:
   - **Available now**: you can borrow it today.
   - **N on hold · ~X d**: number of people waiting and the estimated wait in days.
   - **Not found**: that library doesn't have it.

   Click a result to open the title on your library's site, where you can borrow it or place a hold in Libby.

Filters let you show only books available now, hide books no library has, and sort by availability or title.

## Why a CSV and no login?

- **Goodreads** retired its public API, so there is no way for a web page to read your shelf directly. The CSV export is the supported route.
- **Libby/OverDrive** publishes its catalogue and availability publicly. Checking availability doesn't need your library card or any login.

## Privacy

Everything runs in your browser. Your CSV is never uploaded. The page sends only book titles/authors to OverDrive's public catalogue API (`thunder.api.overdrive.com`) to look up availability. The only thing stored is your chosen library list, in your browser's `localStorage`.

## Limitations

- Books are matched by ISBN, or by title plus author surname. Unusual editions, translated titles or box sets may be missed or matched wrongly, so double-check surprises.
- Availability can lag the live Libby app by a few minutes.
- Only OverDrive/Libby libraries are searched, not Hoopla, cloudLibrary or others.
- It uses an undocumented public API, which OverDrive could change.
- It doesn't place holds or read your loans. That would need your Libby account.

## Run or host your own copy

It's a single static file, `index.html`, with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **GitHub Pages:** fork this repo, then Settings → Pages → deploy from the `main` branch, `/ (root)`.

## Not affiliated

This is an independent project, not affiliated with or endorsed by Goodreads, Libby or OverDrive.

## License

MIT, see [LICENSE](LICENSE).
