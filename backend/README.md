# Favres Backend

Node.js/Express API for managing restaurant data and location-based searches.

## Installation

```bash
cd backend
npm install
```

## Configuration

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Update the following values:
   - Database credentials
   - JWT secret
   - Google Maps API key
   - Frontend URL for CORS

## Running the Server

```bash
# Development
npm run dev

# Production
npm start
```

Server will run on `http://localhost:5000`

## API Endpoints

### Health Check
```
GET /api/health
```

### Search Nearby Restaurants
```
POST /api/restaurants/nearby
Body: {
  lat: number,
  lng: number,
  cuisine?: string,
  rating?: number,
  distance?: number (km)
}
```

## Database

See `database/README.md` for setup instructions.
