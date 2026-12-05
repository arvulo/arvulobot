# ArvuloBot

ArvuloBot/1.0 is the web fetcher of Arvulo, a small UK research project.
It checks whether a quoted sentence really appears on the public page it was quoted from.

## How it behaves

- It fetches only from sites the project owner has approved after reading their terms.
- It reads robots.txt first and follows it. It looks for a group named ArvuloBot, then for *.
- If robots.txt cannot be read, it does not fetch from the site.
- One request at a time, at least 2 seconds apart on one site, and at most 20 requests to one site in a day.
- After a 429 reply it waits for the time given in Retry-After, or one hour if none is given.
- It sends no cookies, signs in nowhere and fills in no forms.
- It keeps no copy of any page. It keeps only a record of each request: time, link, status and size.

## To stop it

Add this to your robots.txt:

    User-agent: ArvuloBot
    Disallow: /

Or write to Arvulo@outlook.com and it will be stopped for your site.

Last updated: 5 December 2026.
