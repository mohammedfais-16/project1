# 🔧 Backend Troubleshooting Guide

Complete guide to diagnose and fix backend startup issues.

## 🚨 Common Issues and Solutions

### Issue 1: "Cannot find module" or Missing Dependencies

**Error Message:**
```
Error: Cannot find module 'express'
Error: Cannot find module './config/database'
```

**Solution:**

```bash
# Navigate to backend directory
cd ~/movieticket/backend

# Check if node_modules exists
ls -la node_modules

# If missing or incomplete, install dependencies
rm -rf node_modules package-lock.json
npm install

# Verify installation
npm list --depth=0
```

### Issue 2: Missing .env File

**Error Message:**
```
Error: ENOENT: no such file or directory, open '.env'
MONGODB_URI is not defined
```

**Solution:**

```bash
cd ~/movieticket/backend

# Check if .env exists
ls -la .env

# If missing, create from example
cp env.example .env

# Edit .env file
nano .env
```

**Required .env variables:**
```env
PORT=3000
NODE_ENV=production
MONGODB_URI=mongodb://localhost:27017/movieticket
JWT_SECRET=your-secret-key-here
JWT_EXPIRE=7d
CORS_ORIGIN=http://localhost:8080
```

### Issue 3: MongoDB Connection Failed

**Error Message:**
```
MongoServerError: connect ECONNREFUSED 127.0.0.1:27017
MongooseServerSelectionError: connect ECONNREFUSED
Failed to connect to database
```

**Solution:**

#### Check MongoDB Status

```bash
# Check if MongoDB is running
sudo systemctl status mongod

# If not running, start it
sudo systemctl start mongod

# Enable auto-start on boot
sudo systemctl enable mongod

# Check MongoDB logs
sudo tail -f /var/log/mongodb/mongod.log
```

#### Test MongoDB Connection

```bash
# Try connecting via mongosh
mongosh

# Or test connection string
mongosh "mongodb://localhost:27017/movieticket"

# If using MongoDB Atlas, test connection string
mongosh "your-atlas-connection-string"
```

#### Fix MongoDB Connection String

Edit `.env` file:

```bash
nano ~/movieticket/backend/.env
```

**For local MongoDB:**
```env
MONGODB_URI=mongodb://localhost:27017/movieticket
```

**For MongoDB Atlas:**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/movieticket
```

**For MongoDB with authentication:**
```env
MONGODB_URI=mongodb://username:password@localhost:27017/movieticket
```

### Issue 4: Port Already in Use

**Error Message:**
```
Error: listen EADDRINUSE: address already in use :::3000
```

**Common Causes:**
- Docker Compose is running (most common)
- Another Node.js process is running
- PM2 process is still running

**Solution:**

#### Check What's Using Port 3000

```bash
# Find process using port 3000
sudo lsof -i :3000
# Or
sudo netstat -tlnp | grep 3000

# Check Docker containers
docker compose ps

# Check PM2 processes
pm2 list
```

#### Solution A: Stop Docker Compose (If Using Docker)

```bash
# Navigate to project root
cd ~/Movie-booking  # or ~/movieticket

# Stop Docker Compose
docker compose down

# Verify port is free
sudo lsof -i :3000  # Should return nothing

# Now start backend directly
cd backend
node server.js
```

#### Solution B: Stop PM2 Process

```bash
# List PM2 processes
pm2 list

# Stop specific process
pm2 stop movieticket-api

# Delete process
pm2 delete movieticket-api

# Or stop all
pm2 stop all
```

#### Solution C: Kill Process Directly

```bash
# Find PID
PID=$(sudo lsof -t -i:3000)

# Kill process
sudo kill -9 $PID

# Verify
sudo lsof -i :3000  # Should return nothing
```

#### Solution D: Use Different Port

```bash
# Edit .env file
nano ~/Movie-booking/backend/.env

# Change port
PORT=3001

# Also update frontend API URL if needed
```

**Note:** If you see Docker using port 3000, you have two options:
1. **Use Docker Compose** (recommended) - everything is already set up
2. **Stop Docker** and run directly - `docker compose down` first

See [Backend Running Options Guide](BACKEND_RUNNING_OPTIONS.md) for details.

### Issue 5: Permission Denied Errors

**Error Message:**
```
Error: EACCES: permission denied
```

**Solution:**

```bash
# Fix file permissions
cd ~/movieticket
sudo chown -R $USER:$USER .
chmod -R 755 backend

# Check ownership
ls -la backend/
```

### Issue 6: Node.js Version Too Old

**Error Message:**
```
SyntaxError: Unexpected token
```

**Solution:**

```bash
# Check Node.js version
node --version

# Should be v18.0.0 or higher
# If not, update Node.js:

curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify
node --version
npm --version
```

### Issue 7: Missing Files or Directory Structure

**Error Message:**
```
Error: Cannot find module './config/database'
Error: Cannot find module './models/User'
```

**Solution:**

```bash
# Check directory structure
cd ~/movieticket/backend
ls -la

# Should have these directories:
# - config/
# - models/
# - routes/
# - middleware/
# - scripts/

# Verify all files exist
ls config/
ls models/
ls routes/
ls middleware/

# If missing, re-upload files from repository
```

## 🔍 Diagnostic Steps

### Step 1: Verify File Structure

```bash
cd ~/movieticket/backend

# Check if all required files exist
test -f server.js && echo "✓ server.js exists" || echo "✗ server.js missing"
test -f package.json && echo "✓ package.json exists" || echo "✗ package.json missing"
test -f .env && echo "✓ .env exists" || echo "✗ .env missing"
test -d node_modules && echo "✓ node_modules exists" || echo "✗ node_modules missing"
test -d config && echo "✓ config/ exists" || echo "✗ config/ missing"
test -d models && echo "✓ models/ exists" || echo "✗ models/ missing"
test -d routes && echo "✓ routes/ exists" || echo "✗ routes/ missing"
```

### Step 2: Check Dependencies

```bash
cd ~/movieticket/backend

# Check if dependencies are installed
npm list express
npm list mongoose
npm list dotenv

# If any missing, reinstall
npm install
```

### Step 3: Verify Environment Variables

```bash
cd ~/movieticket/backend

# Check .env file exists and has content
cat .env

# Test loading environment variables
node -e "require('dotenv').config(); console.log('PORT:', process.env.PORT); console.log('MONGODB_URI:', process.env.MONGODB_URI ? 'Set' : 'Missing');"
```

### Step 4: Test MongoDB Connection

```bash
# Test local MongoDB
mongosh --eval "db.adminCommand('ping')"

# Test connection from Node.js
cd ~/movieticket/backend
node -e "
require('dotenv').config();
const mongoose = require('mongoose');
mongoose.connect(process.env.MONGODB_URI)
  .then(() => { console.log('✓ MongoDB connected'); process.exit(0); })
  .catch(err => { console.error('✗ MongoDB connection failed:', err.message); process.exit(1); });
"
```

### Step 5: Check Port Availability

```bash
# Check if port 3000 is free
sudo lsof -i :3000

# Test if you can bind to the port
node -e "require('http').createServer().listen(3000, () => { console.log('✓ Port 3000 available'); process.exit(0); }).on('error', (e) => { console.error('✗ Port 3000 in use:', e.message); process.exit(1); });"
```

## 🛠️ Quick Fix Script

Run this diagnostic script to identify issues:

```bash
cd ~/movieticket/backend

# Create diagnostic script
cat > check-backend.sh << 'EOF'
#!/bin/bash

echo "========================================="
echo "  Backend Diagnostic Check"
echo "========================================="
echo ""

# Check Node.js
echo "[1] Checking Node.js..."
if command -v node &> /dev/null; then
    NODE_VERSION=$(node --version)
    echo "✓ Node.js: $NODE_VERSION"
else
    echo "✗ Node.js not installed"
    exit 1
fi

# Check npm
echo "[2] Checking npm..."
if command -v npm &> /dev/null; then
    NPM_VERSION=$(npm --version)
    echo "✓ npm: $NPM_VERSION"
else
    echo "✗ npm not installed"
    exit 1
fi

# Check directory
echo "[3] Checking directory structure..."
if [ ! -f "server.js" ]; then
    echo "✗ server.js not found"
    exit 1
fi
echo "✓ server.js exists"

if [ ! -f "package.json" ]; then
    echo "✗ package.json not found"
    exit 1
fi
echo "✓ package.json exists"

# Check .env file
echo "[4] Checking .env file..."
if [ ! -f ".env" ]; then
    echo "✗ .env file not found"
    echo "  Run: cp env.example .env"
    exit 1
fi
echo "✓ .env file exists"

# Check node_modules
echo "[5] Checking dependencies..."
if [ ! -d "node_modules" ]; then
    echo "✗ node_modules not found"
    echo "  Run: npm install"
    exit 1
fi
echo "✓ node_modules exists"

# Check MongoDB
echo "[6] Checking MongoDB..."
if systemctl is-active --quiet mongod 2>/dev/null; then
    echo "✓ MongoDB service is running"
else
    echo "⚠ MongoDB service not running"
    echo "  Run: sudo systemctl start mongod"
fi

# Check port
echo "[7] Checking port 3000..."
if sudo lsof -i :3000 &> /dev/null; then
    echo "⚠ Port 3000 is already in use"
    echo "  Run: sudo lsof -i :3000 to see which process"
else
    echo "✓ Port 3000 is available"
fi

# Test MongoDB connection
echo "[8] Testing MongoDB connection..."
node -e "
require('dotenv').config();
const mongoose = require('mongoose');
const uri = process.env.MONGODB_URI || 'mongodb://localhost:27017/movieticket';
mongoose.connect(uri, { serverSelectionTimeoutMS: 3000 })
  .then(() => { console.log('✓ MongoDB connection successful'); process.exit(0); })
  .catch(err => { console.log('✗ MongoDB connection failed:', err.message); process.exit(1); });
" 2>&1

echo ""
echo "========================================="
echo "  Diagnostic Complete"
echo "========================================="
EOF

chmod +x check-backend.sh
./check-backend.sh
```

## 🚀 Step-by-Step Fix Procedure

If backend won't start, follow these steps in order:

### Step 1: Install Dependencies

```bash
cd ~/movieticket/backend

# Remove old installation
rm -rf node_modules package-lock.json

# Fresh install
npm install --production

# Verify
npm list --depth=0
```

### Step 2: Configure Environment

```bash
cd ~/movieticket/backend

# Create .env if missing
if [ ! -f ".env" ]; then
    cp env.example .env
    echo "Created .env file. Please edit it now."
fi

# Edit .env
nano .env
```

**Minimum required in .env:**
```env
PORT=3000
NODE_ENV=production
MONGODB_URI=mongodb://localhost:27017/movieticket
JWT_SECRET=$(openssl rand -base64 32)
JWT_EXPIRE=7d
```

### Step 3: Start MongoDB

```bash
# Check status
sudo systemctl status mongod

# Start if not running
sudo systemctl start mongod

# Enable on boot
sudo systemctl enable mongod

# Test connection
mongosh --eval "db.adminCommand('ping')"
```

### Step 4: Free Up Port

```bash
# Find what's using port 3000
sudo lsof -i :3000

# Kill the process (replace PID)
sudo kill -9 PID

# Or use different port
# Edit .env and change PORT=3000 to PORT=3001
```

### Step 5: Test Start

```bash
cd ~/movieticket/backend

# Test start (will show errors)
node server.js

# If successful, you'll see:
# "MongoDB connected successfully"
# "Server running on port 3000..."
```

### Step 6: Start with PM2

```bash
cd ~/movieticket/backend

# Start with PM2
pm2 start server.js --name movieticket-api

# Check status
pm2 status

# View logs
pm2 logs movieticket-api

# Save PM2 config
pm2 save
```

## 📝 Common Error Messages and Fixes

### "Error: listen EADDRINUSE"
```bash
# Port is already in use
sudo lsof -i :3000
sudo kill -9 PID
```

### "MongoServerError: connect ECONNREFUSED"
```bash
# MongoDB is not running
sudo systemctl start mongod
```

### "Error: Cannot find module"
```bash
# Missing dependencies
npm install
```

### "Error: ENOENT: no such file or directory"
```bash
# Missing .env file
cp env.example .env
nano .env
```

### "SyntaxError: Unexpected token"
```bash
# Node.js version too old
# Update to Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

## 🔄 Complete Reset Procedure

If nothing works, do a complete reset:

```bash
cd ~/movieticket/backend

# 1. Stop any running processes
pm2 stop movieticket-api || true
pm2 delete movieticket-api || true
pkill -f "node server.js" || true

# 2. Remove node_modules
rm -rf node_modules package-lock.json

# 3. Verify .env exists
if [ ! -f ".env" ]; then
    cp env.example .env
    echo "Edit .env file with your configuration"
    nano .env
fi

# 4. Reinstall dependencies
npm install --production

# 5. Ensure MongoDB is running
sudo systemctl start mongod

# 6. Test connection
mongosh --eval "db.adminCommand('ping')"

# 7. Start server
node server.js

# If successful, start with PM2
pm2 start server.js --name movieticket-api
pm2 save
```

## 📞 Still Having Issues?

1. **Check logs:**
   ```bash
   pm2 logs movieticket-api --lines 50
   ```

2. **Run diagnostic script:**
   ```bash
   cd ~/movieticket/backend
   ./check-backend.sh
   ```

3. **Verify all steps:**
   - Node.js installed (v18+)
   - Dependencies installed
   - .env file configured
   - MongoDB running
   - Port 3000 available

4. **Check system resources:**
   ```bash
   df -h  # Disk space
   free -h  # Memory
   ```

---

**Most common issue:** Missing `.env` file or MongoDB not running. Check those first!

