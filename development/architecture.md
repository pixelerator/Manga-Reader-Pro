# For Developers

Information for developers who want to work with MangaReader Pro code.

## Technology Used

MangaReader Pro is built with:

- **Backend** - Laravel (PHP framework)
- **Frontend** - Vue.js (JavaScript)
- **Database** - MySQL
- **Styling** - Tailwind CSS
- **Build Tool** - Vite

---

## Folder Structure

```
app/
  ├── Controllers/     - Handle user actions
  ├── Models/          - Database tables
  └── Services/        - Business logic

resources/
  ├── js/              - Vue.js pages
  ├── views/           - HTML templates
  └── css/             - Styles

database/
  ├── migrations/      - Database changes
  └── seeders/         - Sample data
```

---

## Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/yourusername/mangareader-pro.git
   cd mangareader-pro
   ```

2. **Install dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Setup environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Setup database**
   ```bash
   php artisan migrate:fresh --seed
   ```

5. **Run development server**
   ```bash
   php artisan serve
   ```

Visit: http://localhost:8000

---

## Common Commands

```bash
# Run tests
php artisan test

# Build for production
npm run build

# Check code style
composer lint
```

---

## Contributing

Found a bug? Want to add a feature?

1. Fork the repo
2. Create a branch
3. Make your changes
4. Submit a pull request

---

[← Back to Documentation](../README.md)
