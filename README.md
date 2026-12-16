# sent-decoder-support

The SENT Decoder website: home page, support page with the message form, and
the privacy policy. Plain HTML, no build step.

| File | What it is |
|---|---|
| `index.html` | Home page |
| `support.html` | Common questions and the message form |
| `privacy.html` | Privacy policy (the app and this website) |
| `functions/api/contact.js` | Cloudflare Pages Function: sends the form to support@evdiag.net through Resend |
| `site.css`, `404.html`, `_headers` | Styles, not-found page, Cloudflare header rules |

## Hosting

Served by Cloudflare Pages at https://sent.evdiag.net (project connected to this
repo, production branch `main`, no build command, output directory `.`, as
stub.evdiag.net is set up). It must be a **Pages** project: the newer "Create
application" flow makes a Worker by default, whose `npx wrangler deploy` fails here.
GitHub Pages still serves this repo at `evdiag.github.io/sent-decoder-support/`;
every page there forwards to the same page on sent.evdiag.net, so old links keep
working. The form only works on Cloudflare (GitHub Pages cannot run functions).

## Form settings (Cloudflare -> this Pages project -> Settings -> Variables and Secrets)

- `RESEND_API_KEY` - required, type Secret. Until it is set, the form answers
  "not configured" and the page shows the email address instead.
- `CONTACT_TO` - optional, default `support@evdiag.net` (comma-separated list allowed).
- `CONTACT_FROM` - optional, default `SENT Decoder <noreply@evdiag.net>`; must be on
  a domain verified in Resend.

A variable change takes effect on the next deployment (Deployments -> Retry deployment).

Preview deployments (one per branch / PR) read the **Preview** variables, which
are separate from Production: set `RESEND_API_KEY` there too to test the form on
a preview address.
