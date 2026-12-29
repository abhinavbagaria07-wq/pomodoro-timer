# Pomodoro Timer & Soundscapes

A clean, responsive Pomodoro focus timer and ambient audio web app built with HTML, Tailwind CSS, and vanilla JavaScript.

## Highlights
- **Flexible Session Cycles:** Customize Focus, Short Break, and Long Break durations along with how many focus sessions lead into a long break.
- **Live Progress & Alerts:** Circular progress ring, linear progress bar, session counter, soft completion chime, and optional browser notifications.
- **Streaming Links & Soundscapes:** Load Spotify, YouTube, YouTube Music, or SoundCloud links into a local saved queue, or play offline Web Audio soundscapes (**Brown Noise**, **Soft Rain**, **Warm Drone**).
- **Responsive & Keyboard-Friendly:** Works across mobile, tablet, laptop, desktop, and standalone browser windows (`Space` to start/pause, `R` to reset, `N` for next session).

## Local Usage
Open `index.html` in any modern web browser. All preferences, session notes, and saved links are stored locally via `localStorage`.

## Publishing with GitHub Pages
1. Push `index.html`, `README.md`, and `.gitignore` to your GitHub repository (`main` branch).
2. Navigate to **Settings** -> **Pages**.
3. Under **Build and deployment** -> **Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and save.


## Search engine setup

The repository includes `robots.txt` and `sitemap.xml` for crawlers. After the site is published:

1. Open the live site and confirm the homepage loads over HTTPS.
2. Add the exact live URL as a **URL-prefix property** in [Google Search Console](https://search.google.com/search-console).
3. Complete Google's ownership verification. For a GitHub Pages URL, use one of the verification methods offered by Search Console.
4. In Search Console, open **Sitemaps** and submit `sitemap.xml`.
5. Use **URL Inspection** on the homepage and select **Request indexing**.
6. Recheck indexing and search performance over the following weeks. Indexing and rankings are not guaranteed.

The homepage should use a descriptive page title and meta description, explain the timer in visible text, and link to the sitemap. Avoid keyword stuffing. Share the live page from relevant study/productivity communities where promotion is allowed, and seek genuine links from useful resources rather than buying links.

## License
Released under the MIT License.
