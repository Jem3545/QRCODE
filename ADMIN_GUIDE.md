# 🔐 Admin Login Guide

## Default Login Credentials

**Username:** `admin`  
**Password:** `admin123`

⚠️ **Important:** Change these credentials before deploying to production!

## How to Use

### 1. Accessing Admin Panel

1. Go to `index.html` (visitor form)
2. Click the **"🔐 Admin Login"** button
3. Or go directly to `admin.html`

### 2. Logging In

1. Enter username: `admin`
2. Enter password: `admin123`
3. Click "Access System"
4. You'll be redirected to the dashboard

### 3. Admin Dashboard Features

The dashboard shows:
- **Total Visitors** count
- **Students** count
- **Teachers** count
- **Visitors** count
- **Complete table** with all visitor data
- **Export options** (TXT and CSV)
- **Clear all data** option

### 4. Session Management

- Login session lasts for 2 hours
- Automatically logged out after 2 hours
- Session stored in browser (sessionStorage)

### 5. Security Notes

⚠️ **For Production Use:**

This is a client-side demo. For real security:

1. **Change the credentials** in `admin.html`:
   ```javascript
   const ADMIN_CREDENTIALS = {
     username: "YOUR_USERNAME",
     password: "YOUR_PASSWORD"
   };
   ```

2. **Use a backend** for actual production:
   - Server-side authentication
   - Password hashing (bcrypt)
   - Session management
   - Rate limiting
   - SSL/HTTPS

### 6. Features

✅ **Secure Login** - Password-protected access  
✅ **Dashboard View** - See all visitor data in table  
✅ **Statistics** - Total visitors by category  
✅ **Export Data** - Download as TXT or CSV  
✅ **Clear Data** - Delete all visitor records  
✅ **Session Management** - Auto-logout after 2 hours  
✅ **Beautiful UI** - Cyberpunk-themed design  

### 7. Testing

To test the admin system:

1. Fill out visitor form on `index.html`
2. Submit some test data
3. Log into admin panel
4. See your test data on the dashboard
5. Export the data as TXT or CSV
6. Logout and login again to verify session

### 8. Changing Credentials

Edit `admin.html` and change:

```javascript
const ADMIN_CREDENTIALS = {
  username: "new_username",
  password: "new_password"
};
```

Make sure to update the credentials in production!

---

## 📱 Quick Access

- **Visitor Form:** `index.html`
- **Admin Login:** `admin.html`
- **Admin Dashboard:** `dashboard.html`

---

**Note:** This is a demo system using client-side storage. For production, implement proper server-side authentication and database storage.

