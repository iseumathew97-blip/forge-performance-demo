# Forge Performance demo site

Demo build by H.A.N.D. Collective for review with Cameron. One file: `index.html`.

## What's in it
- Public pages: Home, Adults, Youth, Teams, Book, About (hash links like `#adults`)
- Plan finder quiz, ember animations, review carousel, contact and lead forms
- "Ask Forge" AI chat assistant (demo answers)
- Client hub demo (`#login` > Client view): today, program, progress charts, check-in with AI summary, video library, messages, nutrition, billing
- Coach view demo (`#login` > Coach view): leads with AI-drafted replies, client health, check-in summaries, content approvals

All client and coach data is sample data.

## Before going live
1. Set `CALENDLY` near the top of the script to Cameron's Calendly link.
2. Connect forms to Formspree.
3. Real chat assistant and AI summaries need a small backend (for example a Cloudflare Worker calling the Claude API). Never put an API key in this file.
4. Real client log-in: Memberstack, Outseta or Supabase Auth. Videos: private Vimeo embeds.

## Publish on GitHub Pages
1. Create a new repository and upload `index.html` (and this README).
2. Settings > Pages > Source: Deploy from a branch > `main` / root > Save.
3. The site appears at `https://<username>.github.io/<repo>/` in a minute or two.
