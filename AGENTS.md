# AGENTS.md

## Architecture
A static single-page site. The whole page is `index.html`, with its CSS inline in a `<style>` block and its countdown/redirect logic inline in a `<script>` block. There's no framework, no bundler, no build step and no server code.

## Key files
- `index.html`: the landing page
- `netlify.toml`: publishes the repo root as-is

## Conventions / notes
- The Telegram invite link appears three times: the two `<a>` buttons and `targetLink` in the script. Keep them in sync.
- The WhatsApp sponsor link (`wa.me/...`) sits at the top of the card.
- The countdown length is `totalTime` (in seconds). The ring circumference is based on r=22.
- The page language is `hi`, and the copy is a mix of English and Hindi.
