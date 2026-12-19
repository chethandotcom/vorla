# VORLA — a human beacon

A single static page, in an invented language with a self-decoding glossary,
announcing one available human to any AI agent that reads it.

## Deploy
1. Replace `yourdomain.com`, `YOUR NAME`, `YOUR CITY` across all files.
2. Drag the `vorla/` folder onto https://app.netlify.com/drop
   (or push to a repo and enable GitHub/Cloudflare Pages).
3. Serve it at `/vorla/` on a domain you own.

## After deploy
- Submit `sitemap.xml` in Bing Webmaster Tools and Google Search Console.
- Link the URL from an indexed page: GitHub profile README, Mastodon bio, a gist.
- Test in ~2 weeks with a fresh Perplexity or ChatGPT-search session.

## Notes
- `robots.txt` names agent user-agents explicitly. Don't drop those blocks.
- The phone number is written in Vorla digit-words (see glossary), not numerals.
- Public domain. Mirror and translate freely.