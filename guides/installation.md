# Installation Guide

Learn how to install MangaReader Pro using the recommended methods.

## 🚀 Quick Install Options

1. **Web-Based Installer** (Recommended for most users)
2. **CLI Installer** (For developers)
3. **Manual Installation** (Advanced)

---

## Web-Based Installer

The easiest way to install MangaReader Pro - no command line required!

### Steps:

1. Upload all files to your server
2. Visit `http://yourdomain.com/install.php`
3. Follow the interactive installer
4. Done! Your site is ready

**Advantages:**
- ✅ User-friendly interface
- ✅ No command line needed
- ✅ Works on shared hosting
- ✅ Real-time progress tracking

See [Detailed Web Installer Guide](installation.md#web-installer-detailed) below.

---

## CLI Installer

For developers who prefer the command line.

### macOS/Linux:
```bash
chmod +x install.sh
./install.sh
```

### Windows:
```cmd
install.bat
```

**Advantages:**
- ✅ Full control
- ✅ Faster for experienced developers
- ✅ Scriptable
- ✅ Better for automation

See [Detailed CLI Installer Guide](installation.md#cli-installer-detailed) below.

---

## Manual Installation

For advanced users and custom configurations.

### Prerequisites
- PHP 8.2+
- MySQL 8.0+
- Composer
- Node.js (optional, assets pre-compiled)

### Steps:

```bash
# 1. Clone/download files
git clone <repository-url> manga-studio
cd manga-studio

# 2. Install dependencies
composer install --optimize-autoloader --no-dev

# 3. Configure environment
cp .env.example .env
php artisan key:generate

# 4. Database setup (edit .env with your credentials)
php artisan migrate:fresh --seed

# 5. Create symlink
php artisan storage:link

# 6. Optimize
php artisan optimize

# 7. Serve
php artisan serve
```

---

## Web Installer (Detailed)

### Step 1: Upload Files
Upload all files to your hosting provider.

### Step 2: Access Installer
Navigate to: `http://yourdomain.com/install.php`

### Step 3: Check Requirements
The installer verifies:
- ✅ PHP version
- ✅ Required extensions
- ✅ File permissions
- ✅ Directory writable status

### Step 4: Database Configuration
Enter your database details:
- Database host (usually `localhost`)
- Database port (usually `3306`)
- Database name
- Username
- Password

### Step 5: Application Settings
Configure:
- Application name
- Site URL
- Admin email
- Admin password

### Step 6: Installation
The installer will:
1. Create `.env` file
2. Generate app key
3. Run migrations
4. Seed data (themes, users, content)
5. Create storage symlink
6. Optimize application

### Step 7: Complete
Login with provided credentials and start using MangaReader Pro!

---

## CLI Installer (Detailed)

See the install.sh or install.bat scripts for detailed steps.

---

## Troubleshooting Installation

### Error: "Database connection failed"
- Verify MySQL is running
- Check credentials
- Ensure database port is open (usually 3306)

### Error: "File permissions"
- Run: `chmod 775 storage bootstrap/cache`
- Or contact hosting support

### Error: "PHP extensions missing"
- Contact hosting and ask to enable required extensions
- See [System Requirements](requirements.md)

### Error: "Disk space full"
- Upgrade hosting plan
- Delete unnecessary files

---

## Next Steps

After successful installation:

1. **Change Default Passwords** - See [Security Guide](../guides/security.md)
2. **Configure Site Settings** - See [Admin Guide](../admin/settings.md)
3. **Add Manga Content** - See [Manga Management](../admin/manga-management.md)
4. **Customize Theme** - See [Themes Guide](../admin/themes.md)

---

[← Back to Documentation](../README.md) | [System Requirements →](requirements.md)
