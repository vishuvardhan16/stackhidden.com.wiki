# stackhidden.com

The personal site of Vishnuvardhan Reddy Kaithapuram, a Software Development Engineer at Amazon Advertising in New York. Live at [stackhidden.com](https://stackhidden.com).

This wiki is the working manual for the site. It covers how the site is built, how each piece works, and the rules the content follows. If you are here to understand a decision, the answer is probably on one of these pages.

## Pages

- [[How the Site Works]] — the build in plain terms: files, themes, layout, and the pieces a visitor can touch.
- [[The Lineage Core]] — the animated artwork in the hero panel, and why it moves the way it does.
- [[The Cursor Bot]] — the small bot in the corner that watches the visitor's cursor.
- [[Content Rules]] — what may and may not appear on the page. Read this before editing copy.
- [[Deployment]] — GitHub Pages, the Hostinger DNS records, HTTPS, and how a change goes live.
- [[Testing]] — the checks run before and after every push.

## The short version

Three files run the whole site: `index.html`, `style.css`, and `app.js`. No framework, no build step, no trackers. GitHub Pages serves the files as they are. Every change lands as its own commit with a message that says what changed and why, because six months from now the commit log is the only honest record of what we were thinking.

The site tells two stories and keeps them apart. The first is the engineering record at Amazon: the role, the experience in points, and four case files. The second is the independent record, published and spoken in his own name: research, trade articles, a conference talk, and expert quotes. [[Content Rules]] explains the split and the rest of the house rules.