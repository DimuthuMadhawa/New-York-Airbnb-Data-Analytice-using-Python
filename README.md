### New York Airbnb Data Analytics using Python

---

## Project Overview
This project performs **Exploratory Data Analysis (EDA) and Data Visualization** on 2024 New York Airbnb listings data to uncover pricing trends, borough-level patterns, and relationships between listing features. It uses **Pandas, Numpy, Matplotlib, and Seaborn** for data cleaning, feature engineering, and visualization.

![New York City Brooklyn Bridge](New-York-City-Brooklyn-Bridge-Panorama-Juergen-Roth-2.jpg)

---

## Objective
The goal of this project is to:
1. Explore and clean a real-world Airbnb dataset.
2. Analyze **price distribution**, **room types**, and **borough (neighbourhood group)** trends.
3. Engineer new features such as **price per bed**.
4. Study relationships between **price, reviews, availability, and location** through univariate and bivariate analysis.
5. Visualize the **geographical distribution** of listings across New York City.

---

## Dataset
The dataset (`datasets.csv`) contains **20,770 entries and 22 features**, including:
- **id**: Unique identifier for each listing
- **name**: Title of the Airbnb listing (includes rating and room details)
- **host_id / host_name**: Host identifier and name
- **neighbourhood_group**: Borough where the listing is located (e.g., Manhattan, Brooklyn)
- **neighbourhood**: Specific neighbourhood within the borough
- **latitude / longitude**: Geolocation of the listing
- **room_type**: Type of accommodation (e.g., Entire home/apt, Private room)
- **price**: Nightly rental price
- **minimum_nights**: Minimum nights required for booking
- **number_of_reviews / number_of_reviews_ltm**: Total and last-12-months review counts
- **last_review**: Date of the most recent review
- **reviews_per_month**: Average monthly reviews for the listing
- **calculated_host_listings_count**: Number of listings managed by the host
- **availability_365**: Number of available days in the year
- **license**: Licensing status of the listing
- **rating**: Guest rating
- **bedrooms / beds / baths**: Room configuration details

---

## Steps and Workflow
(See `NewYork.ipynb` for the full notebook)

### 1. Importing Dependencies
Loaded **pandas**, **numpy**, **matplotlib**, and **seaborn** for analysis and visualization.

### 2. Loading the Dataset
Read the CSV file into a Pandas DataFrame for exploration.

### 3. Initial Exploration
- Inspected the data with `head()`, `tail()`, `shape`, `info()`, and `describe()` to understand structure and statistics.

### 4. Data Cleaning
- **Missing values**: Checked null counts across columns (notably in `neighbourhood`, `latitude`, `longitude`, `room_type`, `price`, and review-related fields) and dropped rows with missing data.
- **Duplicates**: Checked for and removed duplicate rows.
- **Type casting**: Converted `id` and `host_id` to object type for correct handling as identifiers rather than numeric values.

### 5. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Filtered listings priced below $1,500 to reduce the impact of extreme outliers.
- Used a **boxplot** to identify outliers in `price`.
- Used a **histogram** to visualize the overall **price distribution**.
- Used a **histogram** to visualize the distribution of `availability_365`.
- Computed **average price by borough** (`neighbourhood_group`).

**Feature Engineering**
- Created a new feature, **price per bed**, and analyzed average price per bed by borough.

**Bivariate Analysis**
- Used a **bar plot** to compare price across boroughs, split by room type.
- Used a **scatter plot** to explore the relationship between number of reviews and price, colored by borough.
- Used a **pair plot** to visualize relationships among `price`, `minimum_nights`, `number_of_reviews`, and `availability_365`, grouped by room type.
- Plotted the **geographical distribution** of listings using latitude/longitude, colored by room type.
- Generated a **correlation heatmap** across key numerical features (`latitude`, `longitude`, `price`, `minimum_nights`, `number_of_reviews`, `reviews_per_month`, `availability_365`, `beds`).

---

## Repository Contents
- `NewYork.ipynb` — Main Jupyter notebook containing the full EDA and visualization workflow.
- `datasets.csv` — Raw Airbnb listings dataset for New York (2024).
- `New-York-City-Brooklyn-Bridge-Panorama-Juergen-Roth-2.jpg` — Cover image used in this README.
- `README.md` — Project documentation (this file).

---

## How to Run This Project
1. Clone the repository:
   ```bash
   git clone https://github.com/DimuthuMadhawa/New-York-Airbnb-Data-Analytice-using-Python.git
   ```
2. Navigate into the project folder:
   ```bash
   cd New-York-Airbnb-Data-Analytice-using-Python
   ```
3. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
4. Launch the Jupyter notebook:
   ```bash
   jupyter notebook NewYork.ipynb
   ```

---

## Future Work
- Use **machine learning** to predict listing prices based on room type, location, and amenities.
- Perform **sentiment analysis** on reviews to better understand guest experiences.
- Build an **interactive dashboard** (e.g., with Plotly or Tableau) for live exploration of the dataset.

---

## Conclusion
This project offers a hands-on exploratory analysis of the New York Airbnb market, covering data cleaning, feature engineering, and univariate/bivariate visualization. It highlights pricing trends across boroughs and room types and lays the groundwork for further predictive analysis.

---

## License
This project is open-source and licensed under the [MIT License](https://opensource.org/licenses/MIT). Feel free to use and modify the code.

---

## Contact
For any queries, feel free to reach out:
- **GitHub**: [DimuthuMadhawa](https://github.com/DimuthuMadhawa)
