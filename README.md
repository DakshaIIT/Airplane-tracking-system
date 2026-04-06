# ✈️ European Airports Survey – Python Data Analysis Project

## 📌 Overview
This project is a Python-based data analysis system developed to process and analyze real-world airport departure data from European airports.

The program reads CSV files, validates user input, performs detailed statistical analysis, saves results, and visualizes data using a histogram.

---

## 🎯 Key Features
- 📂 Dynamic file selection using airport code & year
- ✅ Input validation (airport codes, year, airline codes)
- 📊 Data analysis of flight departures
- 📈 Histogram visualization using graphics module
- 💾 Results saved to a text file (`results.txt`)
- 🔁 Loop functionality for multiple dataset analysis
- 🧠 Logical data processing using Python
- 🐞 Error handling and validation messages

---

## 🧑‍💻 My Contribution
- Developed the full Python program based on coursework specification
- Implemented:
  - User input validation system
  - Data processing using nested lists (`data_list`)
  - Statistical calculations (10 key metrics)
  - File handling (append results to text file)
  - Histogram visualization using `graphics.py`
- Structured the program using functions and clear comments

---

## 🛠️ Tech Stack
- Python
- CSV File Handling
- graphics.py (for visualization)

---

## ⚙️ How the Program Works

1. User inputs:
   - Airport code (e.g., CDG)
   - Year (e.g., 2021)

2. Program:
   - Validates input
   - Generates filename (e.g., CDG2021.csv)
   - Loads data into `data_list`

3. Data Processing:
   - Iterates through dataset
   - Converts string values to numeric where required
   - Performs calculations

4. Output:
   - Displays results in console
   - Saves results into `results.txt` (append mode)

5. Visualization:
   - User selects airline
   - Histogram displays flights per hour

6. Loop:
   - User can run program again or exit

---

## 📊 Analysis Performed (10 Key Metrics)
- Total number of departure flights
- Flights from Terminal 2
- Flights under 600 miles
- Total Air France departures
- Flights below 15°C
- Average British Airways departures per hour
- Percentage of British Airways flights
- Percentage of delayed Air France flights
- Total hours of rain (unique hours only)
- Least common destination(s)

---

## 📈 Histogram Feature
- User inputs airline code
- Displays horizontal histogram showing:
  - Number of flights per hour
- Includes:
  - Proper scaling
  - Labels and titles
- Built using `graphics.py`

---

## 📂 Project Structure

---

## 🧪 Testing & Validation
- Tested different user inputs (valid & invalid)
- Verified:
  - Input validation messages
  - Correct calculations
  - File writing (append mode)
  - Histogram accuracy

---

## 📚 What I Learned
- Working with real-world datasets
- Data validation and error handling
- File handling in Python
- Writing modular programs using functions
- Data visualization basics
- Problem-solving using structured logic

---

## 🚧 Challenges Faced
- Converting string data to numeric types
- Implementing multiple validation checks
- Avoiding duplicate counting (rain hours)
- Designing scalable histogram visualization

---

## 🚀 Future Improvements
- Use modern visualization libraries (e.g., Matplotlib)
- Add GUI interface
- Optimize performance
- Implement automated testing

---

## 📌 Project Status
✅ Completed (Coursework Project)

---

## 📌 Author
Daksha Sumanadas
