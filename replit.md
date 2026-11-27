# Imported static HTML project

The user requested publishing with `index.html` kept unchanged.

## Preview

Use the **Start application** workflow. It copies `index.html` unchanged into
`dist/` and serves that directory on `0.0.0.0:5000` with Python's built-in
HTTP server. No application dependencies or secrets are required.

## Publishing

Static publishing serves only `dist/`. The build command copies `index.html`
there without changing it. The user must click **Publish** to go live.

## Known imported behavior

The HTML has no visible page content. It loads jQuery and Bootstrap from
external CDNs and attempts to navigate to the relative address
`www.google.com` followed by the URL fragment. This is not an external Google
redirect and can lead to a missing page. This behavior was deliberately
preserved at the user's request; publishing does not fix it.
