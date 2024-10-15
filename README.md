# stock-check-shopify

## Use it when

You run a site for editors and buyers of stock imagery and want a face search or detector right on the page: A quick pre-purchase check for AI-generated or recycled stock images.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Quick start

- [ ] Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- [ ] Create a page and pick the `face-check` template.
- [ ] Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

Related Space on Hugging Face: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/. Handy for checking your expectations before you build anything.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT licensed. A working starting point rather than a finished product.
