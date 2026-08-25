# Amazon Influencer Finder (Stack Influence free tool)

Searchable database of ~981 Amazon influencers. Users filter by product category,
promotion method, and keyword; results appear 5 at a time. After the first 5, a
HubSpot pop-up form captures the visitor's email; once submitted, "Get more" loads
further batches of 5.

## Type

Type B (has a Netlify serverless function) - but the function serves DATA, it does
NOT call the Anthropic API. There is NO ANTHROPIC_API_KEY for this tool.

Why a function at all: the influencer emails are held server-side in reveal.js and
returned only 5 at a time. This keeps the full email list out of the page source.
A pure client-side (Type A) build would ship all ~981 emails into the browser where
anyone could read them in view-source without ever filling out the form. See the note
at the top of reveal.js for the honest scope of this protection (it is not login-level
auth, but it is a real improvement).

## Files

  amazon-influencer-finder/
    index.html                     the tool UI (search index for names/niches/tags
                                    is inlined via data.js; NO emails here)
    data.js                        window.__SI_INDEX__ - searchable fields only,
                                    no email addresses
    netlify.toml                   Netlify config (publish + functions block)
    README.md                      this file
    netlify/
      functions/
        reveal.js                  serverless function; holds the email map,
                                    returns <=5 emails per request

Keep the two Webflow files OUT of the repo:
  webflow-embed-snippet.html
  webflow-cms-copy.md

## postMessage key

siAmzFindHeight  (unique to this tool; used by the embed snippet's resize listener)

## Deploy

1. Push index.html, data.js, netlify.toml, README.md, and the netlify/ folder to a
   GitHub repo. IMPORTANT: keep the netlify/functions/ folder structure intact - if
   reveal.js lands at repo root the function returns 404. Confirm the repo shows the
   breadcrumb netlify / functions / reveal.js.
2. Netlify -> Add new site -> Import an existing project -> pick the repo.
   Build command empty; publish dir "." (already in netlify.toml).
3. No environment variables needed for this tool.
4. Note the deployed URL.
5. Test: run a search, click "Get 5 more", confirm the HubSpot form appears and that
   after submitting, emails populate on the cards.

### If results show but emails never load

Open the browser console.
- 404 on /.netlify/functions/reveal = the function is not deployed where Netlify
  expects it. Almost always the flattened-folder trap: reveal.js is at repo root
  instead of netlify/functions/reveal.js. Fix: in GitHub, edit the file and retype its
  path as netlify/functions/reveal.js, commit, let Netlify redeploy.
- Confirm the function registered: Netlify -> Logs & metrics -> Functions. "reveal"
  should be listed.
- Direct-hit test: open https://YOUR-SITE.netlify.app/.netlify/functions/reveal in a
  browser. A deployed function returns 405 "Method not allowed" (it rejects the GET).
  A missing one returns 404. You want the 405.

## HubSpot form

Portal 396686, form 8082eacb-7a25-4cd9-94a1-580827f0b465, region na1. The form fires
once (first "Get more"); on submit the tool unlocks and subsequent batches load without
re-prompting. To re-gate every batch instead, remove the `unlocked` flag guard in
onMoreClick() in index.html.

## Updating the influencer data

Both data.js (search index) and netlify/functions/reveal.js (emails) are generated from
the source CSV, keyed by the same integer id. If you refresh the list, regenerate BOTH
together so the ids stay aligned, or an email will attach to the wrong creator.
