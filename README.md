# Dad Clock 🕰️

A simple, beautiful single-page web application that displays:
- ⏰ Real-time clock
- 📅 Current date
- 📆 Day of the week
- 🌤️ Live weather information (temperature, humidity, wind speed)
- 🖼️ Random background image that changes every hour

## Features

- **Real-time Clock**: Updates every second with precise time
- **Date Display**: Shows the current date in a readable format (e.g., "November 22, 2025")
- **Day of Week**: Displays the current day (Monday, Tuesday, etc.)
- **Weather Information**: 
  - Automatically detects your location using geolocation
  - Shows current temperature, weather conditions, humidity, and wind speed
  - Uses the free Open-Meteo API (no API key required)
  - Weather updates every 10 minutes
- **Dynamic Background**: Rotates through beautiful nature images from Unsplash every hour
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Beautiful UI**: Modern glassmorphism design with gradient backgrounds

## Usage

Simply open `index.html` in your web browser:

1. **Direct Open**: Double-click the `index.html` file, or right-click and select "Open with Browser"
2. **Via HTTP Server**: For best results (especially for weather features), serve via HTTP:
   ```bash
   # Using Python 3
   python3 -m http.server 8080
   
   # Using Python 2
   python -m SimpleHTTPServer 8080
   
   # Using Node.js http-server
   npx http-server -p 8080
   ```
   Then visit `http://localhost:8080` in your browser.

3. **Grant Location Permission**: When prompted, allow location access to enable weather features.

## Technical Details

- **Pure HTML/CSS/JavaScript**: No build process or dependencies required
- **Weather API**: Uses [Open-Meteo](https://open-meteo.com/) - free and open-source weather API
- **Geolocation**: Uses [BigDataCloud](https://www.bigdatacloud.com/) reverse geocoding for city names
- **Images**: Beautiful nature photographs from [Unsplash](https://unsplash.com/)
- **No API Keys Required**: All services used are free and don't require registration

## Browser Compatibility

Works in all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

Note: Geolocation features require HTTPS in production or localhost for development.

## License

This project is open source and available for personal use.
