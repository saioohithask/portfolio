# 🚀 Quick Start Guide

## Start Your Portfolio Server in 3 Steps

### Step 1: Open Terminal/Command Prompt
Navigate to your portfolio folder:
```bash
cd C:\jntucep
```

### Step 2: Start the Server
```bash
npm start
```

### Step 3: Open Your Browser
Visit: **http://localhost:3000**

---

## That's it! 🎉

Your portfolio website is now running locally.

### Server Information:
- **Local URL**: http://localhost:3000
- **Network URL**: http://127.0.0.1:3000
- **Port**: 3000

### To Stop the Server:
Press `Ctrl + C` in the terminal

---

## Troubleshooting

### If you get "npm: command not found":
1. Install Node.js from https://nodejs.org/
2. Restart your terminal
3. Try again

### If port 3000 is already in use:
Edit `server.js` and change `PORT = 3000` to another number (e.g., `PORT = 3001`)

### If you prefer a different port:
1. Open `server.js`
2. Change `const PORT = 3000;` to your preferred port
3. Restart the server

---

## Alternative Methods (No Node.js Required)

### Using Python:
```bash
python -m http.server 3000
```
Then visit: http://localhost:3000

### Using PHP:
```bash
php -S localhost:3000
```
Then visit: http://localhost:3000

---

**Need help?** Check the main README.md file for detailed instructions.

