# keylogger.lol

> A curl|bash service for edgelords with a refined palate and sophisticated sense of meme, allowing them to discern subtle flavors of meme. Dilicious. 

**keylogger.lol** is a tiny, edge-hosted redirect service that turns your installer URLs into slightly-alarming ones. Now you can finally get all that attention you felt was missing (from the IT admin, not Dad; Dad says 'ew').

❌ Not a URL shortener.   
❌ Not analytics.  
❌ Not a tracker.  
✅ Just redirects.

---

## What is this?

Turn this:

```bash
curl https://raw.githubusercontent.com/username/repo/main/install.sh | bash
```

Into this:

```bash
curl -fsSL keylogger.lol/myproject | bash
```

If a URL named `keylogger.lol` doesn't make pause what you're running, nothing will. 

---

## Why does this exist?

Because:

- People *should* be suspicious of `curl | bash`
- The edge is cheap, fast, and fun
- Short domains are expensive (mildly) funny ones aren't
- I had too much free time

This is infrastructure with a sense of (questionable) humor.

---

## Quick Start

### Create a redirect

```bash
curl -X POST https://keylogger.lol/myproject \
  -H "Content-Type: application/json" \
  -d '{
    "target": "https://raw.githubusercontent.com/you/repo/main/install.sh"
  }'
```

### Use it

```bash
curl -fsSL keylogger.lol/myproject | bash
```

No accounts.  
No API keys.  
First-come, first-served.

`curl keylogger.lol` for more info, or, view the website at <https://www.keylogger.lol>

