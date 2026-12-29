# On Page SEO Tool

A free Chrome extension that checks the page you have open, gives it an on-page SEO score from 0 to 100 and shows what to fix first.

**[Add to Chrome](https://chromewebstore.google.com/detail/ljodcigdmdeeljmfpfajjkimpnifkgik?hl=en)** · [Report a bug](../../issues) · [Privacy policy](https://docs.google.com/document/d/1UX53hDZPtDouuVuFACqUhe0Dgpk2QvvQCXy-q6p1CEQ/view?hl=en)

![The panel shows a score of 75 and four problems: no main heading, no description for search results, no main address, four images without a text description](images/score.png)

## How to use it

1. Install the extension from the Chrome Web Store.
2. Open any website and click the icon. The report opens in a side panel.
3. Press **Fix all problems with your AI** and paste the copied task into ChatGPT, Claude or another AI. Or start with the first problem in the list yourself.
4. Change the page, reload it and see the new score.

There is no sign-up. It works in Chrome 123 or newer, and we also test it in Brave. The panel is in English, German, French, Spanish, Italian, Dutch, Swedish, Danish, Norwegian, Finnish and Russian.

## What it checks

- **Google visibility:** robots.txt, noindex, canonical, server response, HTTPS, sitemap, hreflang
- **Content:** title, meta description, the tree of headings, amount of text, language, alt text, heavy and broken images
- **Links:** internal, external and nofollow links. One button tests up to 100 internal links and lists the ones that no longer open
- **Structured data:** JSON-LD mistakes and missing required fields for common types such as Product, Recipe and Event
- **Social posts:** Open Graph tags and the preview picture
- **AI search:** whether robots.txt lets in the search bots of ChatGPT, Perplexity and Claude, how much text is visible without JavaScript, and llms.txt
- **Target keyword:** whether your phrase is in the title, the main heading and four other places
- **Speed:** how fast the main content appears and whether the layout jumps

![A picture without alt text is outlined in red on the page, next to it are the score and the button that copies the fixes for an AI](images/highlight.png)

Press **Show on page** to see the visible problems on the page. Press **Report for a developer** if a person will fix them.

## How the score works

The score is our own, Google does not publish one. It adds up 14 checks, and three more decide whether Google can show the page at all:

| Check | Points |
|---|---:|
| The page has a title | 15 |
| The page fits a phone screen (`viewport`) | 12 |
| There is enough text to understand the page | 12 |
| There is a visible H1 with text | 11 |
| HTTPS | 10 |
| The canonical address is right | 8 |
| There is a meta description | 8 |
| The title says more than "Home" or the domain name | 6 |
| Images have an `alt` attribute | 6 |
| A long text has subheadings | 4 |
| Links have an address and a name | 3 |
| JSON-LD has no syntax errors | 2 |
| Four Open Graph tags are set | 2 |
| The page language is set | 1 |

- If a check does not apply, it is left out and does not lower the score. An example is alt text on a page without images.
- Some checks can lose only a part of their points. If one image of ten has no `alt`, you lose a tenth.
- robots.txt, `noindex` and the answer of the server give no points. If one of them keeps the page out of Google, the score is never above 30.
- 90 and more is Good, 70 to 89 is Needs work, below 70 is Poor.
- Speed, the target keyword and the AI search section never change the score.

A score of 100 will not put you first in Google. It means the basics are in order.

## Why it asks for access to all websites

You choose which page to check, so the extension has to be able to read any page you open. This is what it does with that access:

- It reads nothing until you agree on the first screen, and after that only while the panel is open.
- The checks run in your browser. We have no server, so the pages, their addresses and your results never reach us.
- There is no analytics, no ads and no account.
- It asks the website you check for a few files: the page code, robots.txt, llms.txt and the sitemap. The page code is requested with your cookies for that website, the same way as when you reload the page. The extension can't see the cookies.

You can limit the extension to chosen websites in the Chrome settings. The [privacy policy](https://docs.google.com/document/d/1UX53hDZPtDouuVuFACqUhe0Dgpk2QvvQCXy-q6p1CEQ/view?hl=en) has the full list of what is read and what is saved on your computer.

## What it does not do

- It checks one page at a time and does not crawl a whole website.
- It can't read Chrome settings, the Chrome Web Store or PDF files. Chrome does not allow it.
- It does not write texts for you.

## Found a bug or disagree with a check?

[Open an issue](../../issues) and say which check it was. The address of the page helps a lot if it is public. Issues are visible to everyone, so for a private page use this [form](https://docs.google.com/forms/d/e/1FAIpQLSfV9PdxppntMm8En9F9i80PgCPcgdyR-3jStXR147a1p2yuOw/viewform?hl=en) or write to clearseoapps@gmail.com.

This repository is for the description and bug reports. The source code is not published here.
