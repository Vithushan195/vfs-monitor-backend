# VFS Monitor Backend API

Backend API for VFS appointment slot monitoring mobile app.

## Quick Start
```powershell
# Install dependencies
npm install

# Configure environment
# Edit .env with your values

# Run development server
npm run dev

# Run production server
npm start
```

## API Endpoints

### Authentication
- POST /api/auth/register - Register new user
- POST /api/auth/login - Login user

### Monitoring
- POST /api/monitoring/start - Start monitoring
- POST /api/monitoring/stop - Stop monitoring
- GET /api/monitoring/status - Get monitoring status
- GET /api/monitoring/history - Get check history

## Requirements

- Node.js >= 18.0.0
- MongoDB
- Firebase Admin SDK credentials

## Environment Variables

See `.env.example` for all required environment variables.
