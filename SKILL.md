---
name: scrape-do
description: Scrape web pages using scrape.do API and convert to Markdown. Use when user needs to extract content from websites that block regular requests, bypass anti-bot systems, or need JavaScript-rendered content. Supports proxy rotation, geo-targeting, headless browser rendering, and Markdown output.
---

# Scrape.do Web Scraping

Use scrape.do API to fetch web pages with anti-bot bypass, proxy rotation, and optional JavaScript rendering.

## Prerequisites

Requires `SCRAPE_DO_TOKEN` environment variable or token parameter.

Get token from: https://dashboard.scrape.do

## Basic Usage

### Simple GET request
```bash
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=https://example.com"
```

### Markdown output
```bash
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=https://example.com&output=markdown"
```

### JavaScript rendering
```bash
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=https://example.com&render=true&output=markdown"
```

## Key Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `token` | string | required | API authentication token |
| `url` | string | required | Target URL (URL-encoded) |
| `output` | string | `raw` | `raw` or `markdown` |
| `render` | bool | `false` | Use headless browser for JS content |
| `super` | bool | `false` | Use residential/mobile proxies |
| `geoCode` | string | - | Country code (e.g., `us`, `gb`, `de`) |
| `timeout` | int | 60000 | Request timeout in ms |
| `waitUntil` | string | `domcontentloaded` | When to consider page loaded |
| `customWait` | int | 0 | Additional wait time after load (ms) |
| `waitSelector` | string | - | Wait for CSS selector before returning |
| `blockResources` | bool | `true` | Block CSS/images/fonts |

## Common Patterns

### Fetch with JavaScript rendering + Markdown
```bash
URL="https://example.com"
ENCODED_URL=$(python3 -c "import urllib.parse; print(urllib.parse.quote('$URL'))")
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=$ENCODED_URL&render=true&output=markdown"
```

### Use residential proxy for blocked sites
```bash
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=$ENCODED_URL&super=true&render=true"
```

### Specific geo-location
```bash
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=$ENCODED_URL&geoCode=us&render=true"
```

### Wait for specific element
```bash
curl "https://api.scrape.do?token=$SCRAPE_DO_TOKEN&url=$ENCODED_URL&render=true&waitSelector=.content-loaded"
```

## Proxy Mode (Alternative)

Instead of API mode, use as HTTP proxy:
```bash
curl -x "http://$SCRAPE_DO_TOKEN@proxy.scrape.do:8080" "https://example.com"
```

With parameters:
```bash
curl -x "http://$SCRAPE_DO_TOKEN@proxy.scrape.do:8080" \
  "http://httpbin.org/anything?url=https://example.com&render=true"
```

## Response

- Success: Returns page content (HTML or Markdown based on `output` param)
- Rate limits: Automatic retry with different IPs
- Failed requests: Check status code and error message

## Cost

- Datacenter proxy: 1 credit per request
- Residential/mobile proxy (`super=true`): 10 credits per request
- JavaScript rendering (`render=true`): 5 credits per request
- Credits only consumed on successful (2xx) responses

## Check Remaining Credits

Query your current credit balance and usage statistics:

```bash
curl "https://api.scrape.do/stats?token=$SCRAPE_DO_TOKEN"
```

Example response:
```json
{
  "credits": {
    "total": 10000,
    "used": 1250,
    "remaining": 8750
  },
  "requests": {
    "total": 1250,
    "successful": 1200,
    "failed": 50
  }
}
```

### Usage Examples

**Check credits only:**
```bash
curl -s "https://api.scrape.do/stats?token=$SCRAPE_DO_TOKEN" | jq '.credits.remaining'
# Output: 8750
```

**Pretty print full stats:**
```bash
curl -s "https://api.scrape.do/stats?token=$SCRAPE_DO_TOKEN" | jq .
```

**Check if credits below threshold:**
```bash
REMAINING=$(curl -s "https://api.scrape.do/stats?token=$SCRAPE_DO_TOKEN" | jq '.credits.remaining')
if [ "$REMAINING" -lt 1000 ]; then
  echo "Warning: Only $REMAINING credits left!"
fi
```

## Troubleshooting

- `401 Unauthorized`: Check token is valid
- `url` parameter must be URL-encoded in API mode
- Use `render=true` for SPAs (React, Vue, Angular)
- Use `super=true` if site blocks datacenter IPs
- Use `customWait` or `waitSelector` for lazy-loaded content
