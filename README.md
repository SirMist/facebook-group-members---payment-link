[Facebook Group Members   Payment Link](https://apify.com/scraper-mind/facebook-group-members---payment-link?fpr=data)

# 🚀 Facebook Group Members Scraper

**Easily extract full member data** from Facebook groups (public or private) — including names, profile URLs, pictures, bios, and join status.

✅ Just **$100** — 50% cheaper than others
✅ **Multiple groups** in one run
✅ **High accuracy & reliability**

---

## ✨ Features

- Extract from **public & private** groups
- Get **full member profiles**: Name, ID, Bio, Picture, Join Time
- Smart support for **large groups** (limit optional)
- Secure: Uses your **Facebook session cookies**
- Works with **Apify or custom proxies**
- Clean **Apify dataset output**

---

## 🛠️ Input Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `groupUrl` | Array of strings | ✅ Yes | Facebook group links |
| `maxMembers` | Integer | ❌ No | Max members per group (0 = unlimited) |
| `cookies` | String (JSON) | ✅ Yes | Your Facebook session cookies |
| `proxyConfiguration` | Object | ❌ No | Apify or custom proxy settings |

### Sample Input:

```
{
  "cookies": "[your_facebook_cookies]",
  "groupUrl": ["https://www.facebook.com/groups/xyz"],
  "maxMembers": 50,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

---

## 📤 Output Example

Each member includes:

- `name`, `id`, `url`, `profile_picture`
- `bio_text`, `join_status_text`, `group_url`
- `is_verified`

```
{
  "name": "Jane Doe",
  "id": "123456789",
  "url": "https://www.facebook.com/janedoe",
  ...
}
```

---

## 💼 Use Cases

- Lead generation
- Market or academic research
- Competitor/member analysis
- Community management

---

Get the insights you need — **affordably and fast** — with **Facebook Group Members Scraper**.