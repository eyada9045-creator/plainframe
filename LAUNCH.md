# Plainframe launch checklist

Five short steps, in order. Each step says what to look for.

## 1. Make a Cloudflare account

Cloudflare is free hosting. It copies the site from GitHub and serves it.

1. Open `https://dash.cloudflare.com/sign-up`. Type your email and a password.
2. Open the email from Cloudflare and click the link inside.

## 2. Connect GitHub and go live

A deploy is one copy of the site online.

1. In the left menu, click **Workers & Pages**.
2. Click **Create**, choose the **Pages** tab, click **Connect to Git**, then **Connect GitHub**.
3. In the GitHub window: sign in, choose **Only select repositories**, pick `plainframe`, click **Install & Authorize**.
4. In Cloudflare, click the repo `plainframe`. Click **Begin setup**.
5. Fill the boxes like this:

   | Box | What to type |
   |---|---|
   | Project name | `plainframe` |
   | Production branch | `main` |
   | Framework preset | None |
   | Build command | leave empty |
   | Build output directory | `/` |

   The site needs no build. That is why two boxes stay empty.

6. Click **Save and Deploy**. Wait about one minute.
7. You see **Success** and an address such as `https://plainframe.pages.dev`.

**If your address is different:** send it to me first. The sitemap, `robots.txt` and the share tags hold the old address.

## 3. Look at the live site

1. The four tools in the top menu open.
2. A photo dropped on Compress comes back smaller.
3. **العربية** turns the text right to left. **English** turns it back.
4. A wrong address such as `/nope/` shows the Plainframe "not found" page.
5. Your computer in dark mode turns the site dark.

## 4. Check the headers

Headers are short notes the site sends. The file `_headers` sets them.

Paste this in a terminal. Change the address if yours is different.

```
curl -s -o /dev/null -D - https://plainframe.pages.dev/ | grep -iE 'cache-control|content-security-policy|x-frame-options'
```

Three lines means the headers work. No terminal? Press **F12**, open **Network**, reload, click the page name, look in **Response Headers**.

No lines? Tell me. The usual cause: `_headers` is not at the top of the repo.

## 5. Tell Google, last of all

1. Open `https://search.google.com/search-console`. Sign in.
2. Click **Add property**, choose **URL prefix**, type `https://plainframe.pages.dev/`.
3. Google asks for a small file on the site. Tell me and I will add it.
4. Click **Verify**.
5. Open **Sitemaps**, type `sitemap.xml`, click **Submit**.
6. Open **URL Inspection**, paste `https://plainframe.pages.dev/`, click **Request indexing**.

Google needs a few days to list the site.

## Before you share the site

- The Contact pages show a fake address, `hello@plainframe.example`. Give me a real one.
- If you buy a domain name, tell me first. The address sits in every page and in `sitemap.xml`.
