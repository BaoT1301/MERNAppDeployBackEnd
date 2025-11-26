# Workout Tracker Backend

A MERN stack workout tracking application backend, ready for Vercel deployment.

## Project Structure

```
backend/
├── server.js              # Main server file
├── vercel.json           # Vercel configuration
├── package.json          # Dependencies
├── .env.example          # Environment variables template
├── .gitignore           # Git ignore file
├── models/
│   └── WorkoutModel.js   # Workout data model
├── controllers/
│   └── workoutController.js  # Workout route handlers
└── routes/
    └── workouts.js       # Workout API routes
```

## Environment Variables

Create a `.env` file in the root directory with:

```
MONGO_URI=your_mongodb_connection_string
PORT=4000
NODE_ENV=development
```

**Note:** The original code used `MONG_URL` but it should be `MONGO_URI` for consistency.

## Local Development

1. Install dependencies:
```bash
npm install
```

2. Run development server:
```bash
npm run dev
```

3. Run production server:
```bash
npm start
```

## API Endpoints

- `GET /api/workouts` - Get all workouts
- `GET /api/workouts/:id` - Get single workout
- `POST /api/workouts` - Create new workout
- `DELETE /api/workouts/:id` - Delete workout
- `PATCH /api/workouts/:id` - Update workout

## Deploying to Vercel

### Prerequisites
- MongoDB Atlas account (free tier works)
- Vercel account
- Git repository

### Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Import Project"
   - Select your repository
   - Configure environment variables in Vercel:
     - `MONGO_URI` = Your MongoDB connection string
     - `NODE_ENV` = production

3. **Set up MongoDB Atlas**
   - Create a cluster on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
   - Get your connection string
   - Whitelist Vercel's IP addresses (or use 0.0.0.0/0 for all IPs)

4. **Update Frontend**
   - Update your frontend API calls to point to your Vercel URL
   - Example: `https://your-app.vercel.app/api/workouts`

## Common Issues

### CORS Errors
The server now includes CORS middleware. If you need specific origins:
```javascript
app.use(cors({
  origin: 'https://your-frontend-domain.com'
}))
```

### MongoDB Connection
Make sure your MongoDB Atlas cluster:
- Has a user with proper permissions
- Allows connections from anywhere (0.0.0.0/0) or specific IPs
- Uses the correct connection string format

### Environment Variables
Double-check that `MONGO_URI` is set correctly in Vercel's environment variables section.

## Files Needed for Deployment

Minimum files required (no `node_modules` or `package-lock.json` needed in repo):
- ✅ server.js
- ✅ vercel.json
- ✅ package.json
- ✅ models/WorkoutModel.js
- ✅ controllers/workoutController.js
- ✅ routes/workouts.js
- ✅ .gitignore
- ✅ .env.example (for reference)

## Notes

- Vercel will automatically install dependencies from `package.json`
- The `vercel.json` file configures Vercel to use the Node.js runtime
- Don't commit `.env` file (it's in `.gitignore`)
- The server exports the Express app for Vercel's serverless functions
