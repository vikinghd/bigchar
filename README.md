# BigChar Privacy Policy

GitHub Pages site for the BigChar (大字查查) iOS app privacy policy.

## URLs

- **Home**: https://privacy.vikinghd.me/
- **Privacy Policy (中文)**: https://privacy.vikinghd.me/privacy/
- **Privacy Policy (English)**: https://privacy.vikinghd.me/privacy/en/

## DNS Configuration (Cloudflare)

| Type | Name | Target | Proxy |
|---|---|---|---|
| CNAME | `privacy` | `vikinghd.github.io` | **DNS only** (orange cloud OFF) |

## Deployment

Push to `main` branch. GitHub Pages serves automatically.

## Local Preview

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

## Updating Content

1. Edit `privacy/index.html` (Chinese, default)
2. Edit `privacy/en/index.html` (English)
3. Edit `styles.css` for visual changes
4. Update "Last updated" date in both files
5. Commit & push

---

© 2026 BigChar Team. Privacy policy text licensed under CC BY-SA 4.0.