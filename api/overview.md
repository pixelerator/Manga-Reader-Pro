# API Documentation

For developers who want to connect to MangaReader Pro.

## What is the API?

The API lets developers get manga data and control your site with code.

For example:
- Get list of all manga
- Search for manga
- Get chapter details
- Create new manga (if authorized)

---

## How to Use

All API requests need to include your session authentication.

**Base URL:**
```
http://yourdomain.com/api/
```

**Example request:**
```javascript
fetch('http://yourdomain.com/api/mangas', {
  credentials: 'include'  // Important: include session cookies
})
```

---

## Response Format

All responses return JSON data:

```json
{
  "data": [
    {
      "id": 1,
      "title": "Manga Name",
      "author": "Author Name"
    }
  ],
  "total": 100
}
```

---

## Error Messages

If something goes wrong:

- **200** - Success! ✅
- **400** - Bad request
- **401** - Not logged in
- **403** - Not allowed (demo mode)
- **404** - Not found
- **500** - Server error

---

## Rate Limiting

To prevent abuse, you can make 100 requests per minute.

---

## Need More Details?

See [Full API Reference](endpoints.md)

[← Back to Documentation](../README.md)
