# Satellite Trajectory Analysis GUI

A Python-based graphical application for visualizing and analyzing satellite trajectories using Keplerian orbital elements and TLE (Two-Line Element) data. This project combines orbital mechanics, scientific plotting, and an interactive GUI to simulate satellite motion in 3D.

---

## Features

- Interactive GUI built with Tkinter
- Dark mode UI using `sv_ttk`
- Adjustable orbital parameters using sliders
- 3D satellite orbit visualization
- Altitude vs Time graph plotting
- TLE-based satellite propagation using SGP4
- Export orbital parameters to CSV
- Real-time orbit retracing

---

## Technologies Used

- Python
- Tkinter
- Matplotlib
- NumPy
- PyAstronomy
- SGP4
- CSV Handling

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Satellite-Trajectory-Analysis-GUI.git
cd Satellite-Trajectory-Analysis-GUI
```

Install the required dependencies:

```bash
pip install matplotlib numpy sv-ttk PyAstronomy sgp4
```

---

## Running the Project

Run the Python file:

```bash
python code.py
```

---

## GUI Controls

The application allows users to modify the following Keplerian orbital elements:

| Parameter | Description |
|---|---|
| Semi-Major Axis | Size of the orbit |
| Eccentricity | Shape of the orbit |
| Inclination | Tilt of the orbit |
| RAAN | Right Ascension of Ascending Node |
| Argument of Perigee | Orientation of orbit inside orbital plane |
| Mean Anomaly | Satellite position along orbit |

---

## Orbit Visualization

The application generates:

### 1. Altitude-Time Graph
Displays the satellite altitude variation over 24 hours using SGP4 propagation.

### 2. 3D Orbit Plot
Visualizes:
- Earth
- Satellite trajectory
- Periapsis point

---

## Default TLE Used

```text
1 25544U 98067A   21257.91276829  .00000825  00000-0  24323-4 0  9990
2 25544  51.6461  89.6503 0003031 120.4862 259.0942 15.48881082307117
```

This corresponds to the International Space Station (ISS).

---

## Project Structure

```text
Satellite-Trajectory-Analysis-GUI/
│
├── code.py
├── data.csv
└── README.md
```

---

## CSV Export

The "Download CSV" button exports the current orbital parameters into a CSV file.

Example:

```csv
A,E,I,O,W,V
10000,0.1,90,40,1,1
```

---

## Future Improvements

- Live satellite tracking
- Earth texture rendering
- Real-time animation
- Multiple satellite visualization
- TLE importing
- Velocity and acceleration plots
- Ground track mapping

---

## Screenshots

_Add screenshots of the GUI here._

Example:

```markdown
![GUI Screenshot](images/gui.png)
```

---

## Author

Mashal Asif

---

## License

This project is open-source and available under the MIT License.