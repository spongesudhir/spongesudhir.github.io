# Personal website — setup and posting guide

A Jekyll site that GitHub Pages builds for free. Your only cost is the domain (about $10–15 a year for a .com).

## 1. Put the site on GitHub (about 10 minutes)

1. Create a free account at github.com.
2. Create a new **public** repository named `<your-username>.github.io`, for example `sanjay-x.github.io`.
3. On the repository page, choose **Add file → Upload files**. Drag in everything from this folder, keeping the folder structure, and click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**. Click Save.
5. After a minute or two, the site is live at `https://<your-username>.github.io`.

## 2. Connect your own domain

1. Buy the domain from a registrar such as Cloudflare Registrar, Porkbun or Namecheap.
2. In GitHub, go to **Settings → Pages → Custom domain**. Enter `www.yourname.com` and click Save. GitHub adds a `CNAME` file to the repository.
3. At your registrar, add these DNS records:
   - `CNAME` record: name `www` → `<your-username>.github.io`
   - Four `A` records: name `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
4. When GitHub shows the DNS check as passed (this can take up to a day), tick **Enforce HTTPS**.
5. In `_config.yml`, set `url: "https://www.yourname.com"`.

## 3. Edit your details

- `_config.yml`: your full name (`title`, `author`), role, email and LinkedIn. A blank contact shows as "to add".
- Photo: replace `assets/img/profile.jpg` with another square photo of the same name.
- `index.html`: your introduction paragraph near the top.
- `cv.md`: your CV. To also offer a PDF, upload one as `assets/cv.pdf` and add a link to it in `cv.md`. Use a version without your home address or phone number.
- `_includes/sidebar.html`: the menu links on the right.

You can edit any file in your browser: open it on GitHub and click the pencil icon. Each change goes live about a minute after you commit.

## 4. Publish a post

1. Open the `_posts` folder on GitHub and choose **Add file → Create new file**.
2. Name the file `YYYY-MM-DD-short-title.md`, for example `2027-01-15-why-housing-first.md`.
3. Start the file with:

   ```
   ---
   title: Why housing comes first
   subtitle: Optional one-line summary shown in lists
   ---
   ```

   Write the post below that in plain text. Use `##` for headings, `**bold**`, `*italics*` and `[link text](https://...)`.
4. Click **Commit changes**. The post appears under Writing on the home page and on the Writing page.

## Built in

- An RSS feed at `/feed.xml`, so readers can subscribe.
- Search-engine and link-preview tags, and a sitemap.
- Light and dark themes that follow the reader's device setting.
- On phones, the menu becomes a compact bar above the content.

## Later: adding a consulting page

Copy `cv.md` to `services.md`, then change its `title` to `Services` and its `permalink` to `/services/`. Add a link to it in `_includes/sidebar.html` and a section for it on the home page.
