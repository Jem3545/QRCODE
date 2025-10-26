# QR Visitor Logbook System

A modern, cyberpunk-themed visitor registration system with QR code access.

## 🚀 Quick Start

### For GitHub Pages (Full Working Version) ⭐

This repository includes a **fully working version** that works on GitHub Pages with data saving capability!

1. Push to GitHub
2. Go to Settings → Pages
3. Select your branch and `/ (root)` folder
4. Your fully working app will be live at `https://yourusername.github.io/qr-logbook/`

**Features:**
- ✅ Saves data automatically in browser (localStorage)
- ✅ View all saved visitors
- ✅ Download data as TXT file
- ✅ Download data as CSV file
- ✅ Beautiful cyberpunk UI
- ✅ QR code generation

### For Full PHP Version (Production)

To deploy the full version with database functionality:

#### Option 1: Railway (Recommended)
1. Sign up at [railway.app](https://railway.app)
2. Connect your GitHub repository
3. Railway auto-detects PHP projects
4. Add MySQL database from Railway's marketplace
5. Update `db_config.php` with Railway's database credentials

#### Option 2: Render
1. Sign up at [render.com](https://render.com)
2. Create new Web Service
3. Connect GitHub repository
4. Add PostgreSQL database (free tier available)
5. Update database configuration

#### Option 3: Local Development
1. Install XAMPP/WAMP/MAMP
2. Clone repository to `htdocs` folder
3. Create MySQL database:
   ```sql
   CREATE DATABASE qr_logbook;
   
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
       username VARCHAR(255) NOT NULL,
       password VARCHAR(255) NOT NULL
   );
   
   INSERT INTO admin_users (username, password) VALUES 
   ('admin', '$2y$10$...'); -- Use password_hash('yourpassword', PASSWORD_DEFAULT)
   ```
4. Update `db_config.php` with your database credentials
5. Access at `http://localhost/qr-logbook/`

## 📁 Project Structure

```
qr-logbook/
├── index.html          # Demo version for GitHub Pages
├── visitor_form.php    # Main visitor form (PHP)
├── submit_visitor.php  # Form handler (PHP)
├── admin_login.php     # Admin authentication
├── admin_dashboard.php # Admin dashboard
├── qr_display.php      # QR code display
├── db_config.php       # Database configuration
├── assets/
│   └── styles.css      # Cyberpunk-themed styles
├── fpdf/               # PDF generation library
└── README.md          # This file
```

## ✨ Features

- 🎨 Modern cyberpunk UI design
- 💾 Automatic data saving (browser localStorage)
- 📋 View all saved visitors on the page
- 📥 Download data as TXT file
- 📊 Download data as CSV file
- 👥 Visitor registration with categories (Student/Teacher/Visitor)
- 📱 QR code generation and scanning
- 🔍 Search and filter functionality (PHP version)
- 🗑️ Clear all data option
- 📱 Fully responsive design

## 🎯 How It Works

1. **Visitors** scan QR code to access the form
2. Fill out visitor information
3. Submit form (saved to database)
4. **Admins** log in to view all visitors
5. Filter by category or date
6. Export data as CSV or PDF

## 🔧 Configuration

### Database Setup (PHP Version)

Edit `db_config.php`:
```php
$host = "localhost";
$user = "root";
$password = "";
$database = "qr_logbook";
```

### Default Admin Account

After setting up the database, create an admin account:

```php
// Run this once in your database
INSERT INTO admin_users (username, password) VALUES 
('admin', PASSWORD('yourpassword'));
```

## 📝 Version Comparison

| Feature | GitHub Pages (LocalStorage) | PHP Server (Database) |
|---------|-----------------------------|-----------------------|
| UI Display | ✅ | ✅ |
| Form Validation | ✅ | ✅ |
| QR Code Display | ✅ | ✅ |
| Data Storage | ✅ (localStorage) | ✅ (MySQL) |
| View Saved Data | ✅ | ✅ |
| Download TXT | ✅ | ✅ |
| Download CSV | ✅ | ✅ |
| Admin Dashboard | ❌ | ✅ |
| PDF Export | ❌ | ✅ |
| Filter by Date | ❌ | ✅ |

## 🛠️ Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** PHP 7.4+
- **Database:** MySQL
- **PDF:** FPDF
- **Fonts:** Google Fonts (Orbitron, Rajdhani)

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 💡 Tips for Deployment

### For Students/Instructors:
- **GitHub Pages:** Use this for showcasing the UI and design
- **PHP Hosting:** Use for fully functional applications
- **Netlify/Vercel:** Don't work with PHP - use Railway or Render instead

### Security Notes:
- Change default admin password
- Use HTTPS in production
- Validate and sanitize all inputs
- Implement rate limiting
- Regular database backups

## 🆘 Troubleshooting

**"Database connection failed"**
- Check `db_config.php` credentials
- Ensure MySQL is running
- Verify database name exists

**"Admin login not working"**
- Check if admin user exists in database
- Verify password hashing
- Check session storage

**"Form not submitting"**
- Check PHP error logs
- Verify database table structure
- Check file permissions

## 📞 Support

For issues or questions:
- Open an issue on GitHub
- Check the troubleshooting section above
- Review PHP/MySQL logs

---

Made with 💜 using modern web technologies

