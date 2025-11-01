# Weather App Setup

## API Key Setup
1. Go to [OpenWeatherMap](https://openweathermap.org/api) and create a free account
2. Get your API key from the dashboard
3. Replace `YOUR_API_KEY` in `app/(tabs)/index.tsx` with your actual API key

## Installation
```bash
npm install
```

## Run the app
```bash
npx expo start
```

## Features Implemented
✅ GPS location detection  
✅ Real-time weather data from OpenWeatherMap API  
✅ Temperature, humidity, wind speed display  
✅ Weather condition with description  
✅ Clean, responsive UI for Android and iOS  

## Permissions
The app will automatically request location permissions when launched.