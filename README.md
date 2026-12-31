# FindMeSpot

**FindMeSpot** is a web application designed to assist music enthusiasts in finding optimal meeting venues based on their locations, preferences, and minimal commute times. By inputting starting points and selecting preferences, users can discover centrally located spots such as music-themed cafes, bars, or parks.

## Features

- **Midpoint Calculation**: Determines the central point between two locations to suggest convenient meeting spots.
- **Venue Suggestions**: Recommends venues like music-themed cafes, bars, and parks based on user preferences.
- **Interactive Map**: Utilizes Leaflet and OpenStreetMap to display the midpoint and nearby venues on an interactive map.
- **User-Friendly Interface**: Designed with HTML and CSS to provide an intuitive and responsive user experience.

## Technologies Used

- **Frontend**: HTML, CSS, JavaScript, Leaflet.js
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Mapping Service**: OpenStreetMap via Leaflet.js

## Author

* **Mukul Yadav** - [@Mukulyadav13](https://github.com/Mukulyadav13)

## Installation

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/Mukulyadav13/FindMeSpot.git
   ```

2. **Navigate to the Project Directory**:

   ```bash
   cd FindMeSpot
   ```

3. **Backend Setup**:
   * Ensure you have [Node.js](https://nodejs.org/en) and MongoDB installed.
   * Navigate to the backend directory, copy `backend/.env.example` to `backend/.env`, install dependencies, and start the server:
     ```bash
     cd backend
     cp .env.example .env
     npm install
     npm start
     ```

4. **Frontend Setup**:
   * Open `frontend/index.html` in your browser (or serve the `frontend/` directory with a local static server).

## Usage
1. Open the application in your browser.
2. Enter the starting locations for both users.
3. View the calculated midpoint and explore nearby venues.
