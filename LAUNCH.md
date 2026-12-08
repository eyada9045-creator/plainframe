# Plainframe launch checklist

## 1. Send the latest files to GitHub

The newest About and Contact titles are saved on this machine only.

```
git add -A
git commit -m "Make About and Contact titles more descriptive"
git push origin main
```

Wait until GitHub shows the new commit on `main`.

## 2. Put the site on Cloudflare Pages

1. Open the Cloudflare dashboard. Go to **Workers & Pages**.
2. Click **Create** → **Pages** → **Connect to Git**.
3. Pick the repo `eyada9045-creator/plainframe`.
4. Use these settings:
   - Project name: `plainframe`
   - Branch: `main`
   - Framework preset: **None**
   - Build command: leave empty
   - Output directory: `/`
5. Click **Save and Deploy**. Wait for the build to say **Success**.

The address should be `https://plainframe.pages.dev`.
If Cloudflare gives a different address, change the domain in all pages, `sitemap.xml` and `robots.txt` before you tell Google about the site.

## 3. Test the live site

Test the live address, not the local copy.

- **Pages open:** `/`, `/compress/`, `/resize/`, `/crop/`, `/convert/`, `/privacy/`, `/terms/`, `/about/`, `/contact/`, and the same nine under `/ar/`. No 404 errors.
- **Each tool works:** compress, resize, crop and convert one real photo. Check the result preview and the download.
- **Drag and drop works:** drop a photo on the drop zone in each tool.
- **Errors are clear:** try a `.txt` file and a file over 25 MB.
- **Arabic is right to left:** `/ar/` pages read right to left, and the language link switches between English and Arabic.
- **Dark mode:** switch your system theme and check the colours.
- **These files load:** `/robots.txt`, `/sitemap.xml`, `/site.webmanifest`, `/favicon.ico`.
- **Headers are on:** in the browser developer tools, check that `content-security-policy` and `x-frame-options` appear in the response headers.
- **Not found page:** open a wrong address, such as `/nope/`, and check the 404 page.
- **No console errors:** open the developer console on each tool page.
- **Mobile:** open one tool on a phone.

## 4. Send the site to Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console).
2. Add a **Domain** property for `plainframe.pages.dev`. Add the DNS record that Google shows, in Cloudflare DNS.
   - If you cannot change DNS, add a **URL prefix** property instead and use the HTML tag method.
3. Click **Verify**.
4. Open **Sitemaps**. Type `sitemap.xml` and click **Submit**.
   The full address is `https://plainframe.pages.dev/sitemap.xml`.
5. Open **URL Inspection**. Paste `https://plainframe.pages.dev/` and click **Request indexing**.
6. Do the same for the four tool pages:
   - `https://plainframe.pages.dev/compress/`
   - `https://plainframe.pages.dev/resize/`
   - `https://plainframe.pages.dev/crop/`
   - `https://plainframe.pages.dev/convert/`
7. Wait. Indexing can take a few days. Check **Pages** after one week to find problems.

## 5. Before you call it done

- Change the placeholder email `hello@plainframe.example` to a real address on both Contact pages.
- Keep the site cleaning up later: add a custom domain if you buy one, then update the domain in all pages, `sitemap.xml` and `robots.txt`, and add the new property in Search Console.
