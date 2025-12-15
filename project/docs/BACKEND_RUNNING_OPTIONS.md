# 🚀 Backend Running Options Guide

You have **two ways** to run the MovieTicket backend. Choose one approach:

## Option 1: Docker Compose (Recommended) ✅

**Current Status:** Your application is running via Docker Compose!

### Check Status

```bash
docker compose ps
# Should show all containers running
```

### Manage Docker Compose

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f api

# Restart a service
docker compose restart api

# Check status
docker compose ps
```

### Access Application

- **Frontend:** http://your-ec2-ip:8080
- **API:** http://your-ec2-ip:3000
- **Health Check:** http://your-ec2-ip:3000/health

### Seed Database (Docker)

```bash
# Seed database in Docker container
docker compose exec api npm run seed
```

### View Logs

```bash
# All services
docker compose logs -f

# Just API
docker compose logs -f api

# Just MongoDB
docker compose logs -f mongo

# Just Frontend
docker compose logs -f frontend
```

## Option 2: Direct Node.js (Without Docker)

If you want to run the backend directly (without Docker), you need to **stop Docker first**.

### Step 1: Stop Docker Compose

```bash
cd ~/Movie-booking
docker compose down
```

### Step 2: Start MongoDB (if not using Atlas)

```bash
sudo systemctl start mongod
sudo systemctl enable mongod
```

### Step 3: Start Backend

```bash
cd ~/Movie-booking/backend

# Test start
node server.js

# Or start with PM2 (recommended)
pm2 start server.js --name movieticket-api
pm2 save
```

### Step 4: Serve Frontend Separately

```bash
# Option A: Python
cd ~/Movie-booking/frontend
python3 -m http.server 8080

# Option B: PM2
cd ~/Movie-booking/frontend
pm2 serve . 8080 --name movieticket-frontend --spa
pm2 save
```

## 🚨 Port Conflict Issue

If you see this error:
```
Error: listen EADDRINUSE: address already in use :::3000
```

This means port 3000 is already in use, usually by Docker.

### Solution 1: Use Docker Compose (Easier)

Just use Docker Compose - it handles everything:

```bash
cd ~/Movie-booking
docker compose up -d
```

### Solution 2: Stop Docker and Run Directly

```bash
# Stop Docker
docker compose down

# Verify port is free
sudo lsof -i :3000  # Should return nothing

# Now start backend directly
cd ~/Movie-booking/backend
node server.js
```

## 🔍 Which Option Should You Use?

### Use Docker Compose If:
- ✅ You want easy management
- ✅ You want all services in one place
- ✅ You want isolated environments
- ✅ You're deploying to production
- ✅ You want easy scaling

### Use Direct Node.js If:
- ✅ You're debugging/developing
- ✅ You need to modify code frequently
- ✅ You want to use PM2 for process management
- ✅ You prefer direct control

## 📊 Current Status Check

### Check What's Running

```bash
# Check Docker containers
docker compose ps

# Check direct Node.js processes
pm2 list

# Check what's using port 3000
sudo lsof -i :3000
```

## 🔄 Switching Between Options

### From Docker to Direct:

```bash
# 1. Stop Docker
cd ~/Movie-booking
docker compose down

# 2. Start MongoDB
sudo systemctl start mongod

# 3. Start backend
cd ~/Movie-booking/backend
pm2 start server.js --name movieticket-api
pm2 save

# 4. Start frontend
cd ~/Movie-booking/frontend
pm2 serve . 8080 --name movieticket-frontend --spa
pm2 save
```

### From Direct to Docker:

```bash
# 1. Stop PM2 processes
pm2 stop all
pm2 delete all

# 2. Stop MongoDB (Docker will use its own)
sudo systemctl stop mongod

# 3. Start Docker Compose
cd ~/Movie-booking
docker compose up -d
```

## ✅ Your Current Setup

Based on your output, you're currently running:

```
✅ Docker Compose is active
✅ API container running on port 3000
✅ Frontend container running on port 8080
✅ MongoDB container running on port 27017
```

**This is working perfectly!** You can access your application at:
- Frontend: http://your-ec2-ip:8080
- API: http://your-ec2-ip:3000

## 🎯 Recommended Next Steps

Since Docker Compose is already running:

1. **Test the application:**
   ```bash
   curl http://localhost:3000/health
   ```

2. **Seed the database:**
   ```bash
   docker compose exec api npm run seed
   ```

3. **Access frontend:**
   - Open browser: http://your-ec2-ip:8080

4. **Monitor logs:**
   ```bash
   docker compose logs -f api
   ```

## 🆘 Troubleshooting

### Docker containers not starting

```bash
# Check logs
docker compose logs

# Check container status
docker compose ps

# Restart
docker compose restart
```

### Port conflicts

```bash
# Check what's using ports
sudo lsof -i :3000
sudo lsof -i :8080

# Stop conflicting services
docker compose down
```

---

**Your application is running successfully with Docker Compose!** 🎉

Just access it via the URLs above. No need to run `node server.js` separately - Docker is handling everything.

