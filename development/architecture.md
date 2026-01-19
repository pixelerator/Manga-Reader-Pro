# Development Guide

Get started with MangaReader Pro development.

## Technology Stack

- **Backend**: Laravel 11
- **Frontend**: Vue.js 3
- **Database**: MySQL 8.0
- **Styling**: Tailwind CSS
- **Build**: Vite

---

## Setting Up Development

### Prerequisites
- PHP 8.2+
- MySQL 8.0+
- Node.js 18+
- Composer
- Git

### Clone & Setup

```bash
git clone <repo-url> manga-studio
cd manga-studio

# Install dependencies
composer install
npm install

# Setup environment
cp .env.example .env
php artisan key:generate

# Database
php artisan migrate:fresh --seed

# Build assets
npm run build
```

### Development Server

```bash
php artisan serve
```

Visit: http://localhost:8000

---

## File Structure

```
app/
├── Http/Controllers/    # Controller classes
├── Models/              # Eloquent models
└── Services/            # Business logic

resources/
├── js/                  # Vue.js components
├── views/               # Blade templates
└── css/                 # Stylesheets

database/
├── migrations/          # Schema changes
└── seeders/             # Sample data
```

---

## Contributing

See [Contributing Guide](development/contributing.md)

---

[← Back to Documentation](../README.md)
