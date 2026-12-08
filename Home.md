Welcome to the HelioNav wiki!

# HelioNav — Project Overview & Roadmap

## 1. About the Project
**HelioNav** is an open-source Python autopilot for interplanetary travel. The goal is to find the best flight path from one planet (like Earth) to another (like Mars) using the least amount of fuel, while steering around asteroids and space debris.

Built entirely with free NASA data and open-source Python tools.

### Tools Used
* **`NumPy`:** Handles 3D coordinates `(x, y, z)` and math grids without needing manual calculus.
* **`poliastro` & `astroquery`:** Free space-math libraries that simulate gravity and orbits, and download planet locations straight from NASA.
* **`Matplotlib`:** Draws 2D and 3D charts of planets, asteroids, and spaceship paths.
* **AI (`Gymnasium` / Genetic Algorithms):** A trial-and-error learning system that tests thousands of flight paths to find the safest, lowest-fuel route.

---

## 2. Step-by-Step Roadmap

### Step 1: Planet Position Tracking (Weeks 1–2)
* **Goal:** Pull real planet locations from NASA and store them in Python (`lists`, `dictionaries`, and `NumPy` arrays).
* **Tasks:**
  * Set up the Python workspace and install the space libraries.
  * Fetch current and future positions for Earth and Mars from NASA's database.
  * Draw a simple 2D dot-plot showing the Sun, Earth, and Mars in space.

### Step 2: Basic Flight Path Calculation (Weeks 3–4)
* **Goal:** Connect the dots between two moving planets without using AI yet.
* **Tasks:**
  * Simulate Earth and Mars orbiting the Sun over several months.
  * Calculate a curved flight path that leaves Earth and meets Mars where it will be when the ship arrives.
  * Measure how much fuel (speed change) the trip takes and draw the flight curve on the chart.

### Step 3: Asteroids & Space Debris (Weeks 5–6)
* **Goal:** Add real space obstacles to the map so the ship has hazards to dodge.
* **Tasks:**
  * Load a free catalog of real asteroids from the Minor Planet Center.
  * Add a distance check to flag when a flight path gets too close to an asteroid.

### Step 4: AI Navigation & Obstacle Avoidance (Weeks 7+)
* **Goal:** Teach an AI pilot to automatically adjust the flight path around hazards while saving fuel.
* **Tasks:**
  * Turn the solar system map into a scoring environment (rewarding safe arrivals with leftover fuel, and penalizing close calls with asteroids).
  * Train the AI over thousands of simulated trips to fire small thruster nudges that steer around danger.

---

## 3. Folder Structure & Setup

### How Folders Are Organized
```text
HelioNav/
├── data/               # Downloaded NASA & asteroid files (kept off GitHub so the repo stays small)
├── notebooks/          # Scratchpad files for testing ideas and making charts
├── src/                # Main Python code:
│   ├── planets.py      # Gets planet positions from NASA
│   ├── flight_path.py  # Calculates the curved trip between planets
│   ├── hazards.py      # Loads asteroids and checks for crashes
│   └── ai_pilot.py     # The AI that learns to dodge obstacles
├── requirements.txt    # List of Python libraries this project needs
└── README.md           # Front-page summary of the project