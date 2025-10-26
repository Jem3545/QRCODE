# Deployment Guide for QR Logbook

## 🎯 Understanding GitHub Pages

Your instructor asked you to deploy to GitHub. Originally, your project used **PHP and MySQL**.

**GitHub Pages:**
- ✅ Can host HTML, CSS, JavaScript files
- ✅ CAN save data using browser localStorage
- ❌ Cannot run PHP code
- ❌ Cannot connect to MySQL database

**Solution:** I've converted your project to save data using JavaScript localStorage, making it fully functional on GitHub Pages!

## ✅ Solutions

### Solution 1: Full Working Version on GitHub Pages (Best for Assignment Submission) ⭐

I've created an `index.html` file that works on GitHub Pages with **full data saving functionality**!

**Steps:**
1. Push your code to GitHub
2. Go to Repository Settings → Pages
3. Select your branch (usually `main`)
4. Select `/ (root)` as source
5. Click Save
6. Your site will be live at `https://yourusername.github.io/qr-logbook/`

**What works:**
- ✅ Beautiful cyberpunk UI
- ✅ QR code display
- ✅ Form validation
- ✅ **Data saves automatically in browser**
- ✅ **View all saved visitors**
- ✅ **Download data as TXT file**
- ✅ **Download data as CSV file**
- ✅ Interactive animations

### Solution 2: Full Version with PHP Hosting

For a fully functional version, use these platforms:

#### Option A: Railway (Easiest) ⭐
1. Visit [railway.app](https://railway.app)
2. Sign up with GitHub
3. Click "New Project"
4. Select "Deploy from GitHub"
5. Choose your repository
6. Railway auto-detects PHP
7. Add MySQL database from the marketplace
8. Update `db_config.php` with Railway's database credentials
9. Your app is live! (Railway provides a URL)

#### Option B: Render
1. Visit [render.com](https://render.com)
2. Sign up with GitHub
3. Create new "Web Service"
4. Connect your GitHub repo
5. Set build command (auto-detected for PHP)
6. Add PostgreSQL database
7. Update database config
8. Deploy!

#### Option C: 000webhost (Free PHP Hosting)
1. Visit [000webhost.com](https://www.000webhost.com)
2. Create free account
3. Create new website
4. Upload files via File Manager
5. Create MySQL database in control panel
6. Update `db_config.php`
7. Done!

## 📊 Comparison Table

| Platform | Free | PHP Support | MySQL | GitHub Integration | Difficulty |
|----------|------|-------------|-------|---------------------|------------|
| GitHub Pages | ✅ | ❌ | ❌ | ✅ | Easy (Static only) |
| Railway | ✅ | ✅ | ✅ | ✅ | Very Easy |
| Render | ✅ | ✅ | ✅ (PostgreSQL) | ✅ | Easy |
| 000webhost | ✅ | ✅ | ✅ | ❌ | Medium |
| Heroku | ❌ | ✅ | ✅ | ✅ | Medium |

## 🎓 For Your Instructor

**Show your instructor:**

1. **GitHub Pages Demo** - Show the beautiful UI working
2. **Explain the limitation** - GitHub Pages can't run PHP
3. **Show full version** - Deploy using Railway or Render
4. **Demonstrate both** - Show they're the same codebase

**Suggested Response to Instructor:**
> "I've deployed the project to both GitHub Pages (demo version) and Railway (full version with database). GitHub Pages only supports static files, so I created a demo version there. The full PHP version with database functionality is deployed on Railway where I have the necessary server environment."

## 🔧 Database Setup Instructions

If deploying the full version:

### 1. Create Database Tables

Run these SQL commands in your MySQL database:

```sql
CREATE DATABASE qr_logbook;

USE qr_logbook;

CREATE TABLE visitors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    contact_number VARCHAR(11) NOT NULL,
    email VARCHAR(255) NOT NULL,
    purpose TEXT NOT NULL,
    category VARCHAR(50),
    visit_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE admin_users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);
```

### 2. Create Admin User

```sql
INSERT INTO admin_users (username, password) 
VALUES ('admin', '$2y$10$N9qo8uLOickgx2ZMRZoMye/IzFlWbP9X8ZxHpYkKwVVLm5cG/9vQO');
-- Password is: password123
-- Change this! Generate with: password_hash('yourpassword', PASSWORD_DEFAULT)
```

### 3. Update Configuration

Edit `db_config.php`:

```php
$host = "your-database-host";
$user = "your-database-user";
$password = "your-database-password";
$database = "qr_logbook";
```

## 🚀 Quick Deploy Steps (Railway)

1. **Sign up**: railway.app
2. **Connect GitHub**: Authorize Railway
3. **Create Project**: Click "New Project"
4. **Import Repository**: Select your repo
5. **Add Database**: Click "Provision MySQL"
6. **Get Connection Info**: Copy host, user, password
7. **Update Config**: Edit `db_config.php` with Railway's database info
8. **Commit & Push**: Railway auto-deploys!
9. **Done!** Get your URL from Railway dashboard

## 📱 Testing Your Deployment

### GitHub Pages (Demo):
- Visit your GitHub Pages URL
- Try filling out the form
- Notice the demo message
- UI works perfectly!

### Railway/Render (Full):
- Visit your Railway/Render URL
- Fill out visitor form
- Check database (via Railway dashboard) - data is saved!
- Try admin login
- Export data as PDF/CSV

## 💡 Pro Tips

1. **Document both versions** in your README
2. **Include screenshots** of both deployments
3. **Explain the difference** in your presentation
4. **Show the database** working with real data
5. **Demonstrate QR code** scanning functionality

## 🆘 Common Issues

**Issue:** "GitHub Pages shows 404"
- **Fix:** Make sure `index.html` is in the root directory

**Issue:** "Database connection error on Railway"
- **Fix:** Copy database credentials from Railway's variables tab

**Issue:** "Admin login doesn't work"
- **Fix:** Create admin user in database first

**Issue:** "Export buttons don't work"
- **Fix:** These need PHP - ensure you're on Railway/Render, not GitHub Pages

## 📝 Presentation Notes

When presenting to your instructor:

1. **Start with GitHub Pages** - Show the beautiful UI
2. **Explain the limitation** - "GitHub Pages can't run PHP"
3. **Show Railway version** - Demonstrate full functionality
4. **Show database** - Prove data is being saved
5. **Test QR code** - Show real-world usage

## ✅ Checklist

- [ ] Pushed code to GitHub
- [ ] Set up GitHub Pages (demo version)
- [ ] Deployed to Railway/Render (full version)
- [ ] Created database tables
- [ ] Created admin account
- [ ] Updated database credentials
- [ ] Tested all features
- [ ] Documented both versions

## 🎉 You're Ready!

Your project is ready for both submission and demonstration. Good luck! 🚀

