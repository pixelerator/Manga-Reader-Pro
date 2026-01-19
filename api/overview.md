# API Overview

Complete guide to MangaReader Pro REST API.

## Authentication

All API endpoints require session authentication.

```javascript
// Example: Fetch with credentials
fetch('/api/mangas', {
  credentials: 'include'  // Include session cookies
})
```

---

## Base URL

```
http://yourdomain.com/api/
```

---

## Response Format

All responses are JSON:

```json
{
  "data": [...],
  "total": 100,
  "current_page": 1,
  "last_page": 5
}
```

---

## Error Handling

Errors return appropriate HTTP status codes:

- **200** - Success
- **400** - Bad request
- **401** - Unauthorized
- **403** - Forbidden (demo mode)
- **404** - Not found
- **422** - Validation error
- **500** - Server error

---

## Rate Limiting

- 100 requests per minute per IP
- Configurable in `.env`

---

See [Detailed API Reference](api/endpoints.md)

[← Back to Documentation](../README.md)
