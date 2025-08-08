# CarbonEmmissionCalculator
DBMS PROJECT

Carbon Emissions Calculator
A Carbon Emissions Calculator Database helps individuals and organizations calculate their carbon footprint based on their activities like travel, energy consumption, and waste production. It tracks emission factors and generates reports based on user input, helping users identify areas for reducing carbon emissions. The database stores historical data for comparison and supports sustainability initiatives.
# Let's create the SQL script for Arpita's Carbon Emissions Calculator database


-- Create users table with additional attributes
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(100),
    location VARCHAR(100),
    age_group ENUM('teen', 'adult', 'senior'),
    user_role ENUM('individual', 'organization', 'researcher') DEFAULT 'individual',
    goal_emissions FLOAT DEFAULT NULL,
    account_created DATE DEFAULT CURRENT_DATE
);

-- Create emission_factors table with hardcoded ENUM activity names
CREATE TABLE emission_factors (
    activity_name ENUM(
        'walk', 'cycle', 'bus', 'carpool', 'car',
        'used_natural_light', 'turned_off_ac',
        'plant_based_meal', 'avoided_food_waste', 'local_food',
        'recycled', 'avoided_disposables',
        'short_shower', 'tap_off',
        'limited_streaming', 'deleted_files',
        'reused_item', 'avoided_buying'
    ) PRIMARY KEY,
    factor_value FLOAT NOT NULL,
    unit VARCHAR(20)
);

-- Create activities table linking to users and emission_factors
CREATE TABLE activities (
    activity_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    activity_name ENUM(
        'walk', 'cycle', 'bus', 'carpool', 'car',
        'used_natural_light', 'turned_off_ac',
        'plant_based_meal', 'avoided_food_waste', 'local_food',
        'recycled', 'avoided_disposables',
        'short_shower', 'tap_off',
        'limited_streaming', 'deleted_files',
        'reused_item', 'avoided_buying'
    ),
    category ENUM('transport', 'electricity', 'food', 'waste', 'water', 'digital', 'consumption'),
    value INT DEFAULT 1,
    date DATE,
    carbon_emission FLOAT,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (activity_name) REFERENCES emission_factors(activity_name)
);

-- Create reports table
CREATE TABLE reports (
    report_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    month VARCHAR(7),
    total_emissions FLOAT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
"""

Generate an Entity-Relationship Diagram (ERD) for a Carbon Emissions Calculator project. The system allows users to log daily eco-friendly activities, and it calculates carbon emissions (or savings) automatically using predefined emission factors.

Entities and Attributes:

1. **users**
   - user_id (Primary Key)
   - name
   - email (unique)
   - password

2. **activities**
   - activity_id (Primary Key)
   - user_id (Foreign Key → users.user_id)
   - activity_name (ENUM: 'walk', 'cycle', 'bus', 'carpool', 'car', 'used_natural_light', 'turned_off_ac', 'plant_based_meal', 'avoided_food_waste', 'local_food', 'recycled', 'avoided_disposables', 'short_shower', 'tap_off', 'limited_streaming', 'deleted_files', 'reused_item', 'avoided_buying')
   - category (ENUM: 'transport', 'electricity', 'food', 'waste', 'water', 'digital', 'consumption')
   - value (integer, default 1) – number of times user did the activity
   - date
   - carbon_emission (float) – auto-calculated from emission_factors

3. **emission_factors**
   - activity_name (Primary Key, same ENUM as above)
   - factor_value (float, in kg CO2 per unit)
   - unit (e.g., 'per_km', 'per_day', 'per_meal')

4. **reports**
   - report_id (Primary Key)
   - user_id (Foreign Key → users.user_id)
   - month (e.g., '2025-08')
   - total_emissions (float)

Relationships:
- One user can perform many activities (users → activities is One-to-Many).
- Each activity refers to one emission factor via activity_name (activities → emission_factors is Many-to-One).
- One user can have many monthly reports (users → reports is One-to-Many).

Note:
- Use ENUMs for controlled values in activity_name and category.
- The activities table uses emission_factors to compute carbon_emission automatically.
- The ERD should clearly show relationships with crow’s foot notation or appropriate arrows.




#####connection code######
// Source code is decompiled from a .class file using FernFlower decompiler.
import java.sql.Connection;
import java.sql.DriverManager;

public class Main {
   public Main() {
   }

   public static void main(String[] var0) {
      String var1 = "jdbc:mysql://localhost:3306/CarbonEmmissionCalculator";
      String var2 = "root";
      String var3 = "root";

      try {
         Class.forName("com.mysql.cj.jdbc.Driver");
         Connection var4 = DriverManager.getConnection(var1, var2, var3);
         System.out.println("Connected!");
         var4.close();
      } catch (Exception var5) {
         System.out.println("Connection failed!");
         var5.printStackTrace();
      }

   }
}









########FUNCTIONALITIES#######


COMMAND TO RUN
javac -cp .;mysql-connector-j-9.4.0.jar Main.java
java -cp .;mysql-connector-j-9.4.0.jar Main

Main Menu Functionalities:
Register New User / Login

Stores user details for tracking individual emissions.

(If you want multi-user support or personalized history)

Add Emission Activity

🚗 Travel (e.g., car, bike, public transport, flight)

🔌 Energy Usage (e.g., electricity, AC, heater usage)

🗑️ Waste Generation (e.g., food waste, plastic use)

➕ You can also add: Water usage, Digital habits, etc.

View Emission History

Show past records (filtered by date, category, etc.)

Helps users track their emissions over time.

Generate Emissions Report

Show total emissions for current month/year

Display category-wise breakdown

Can also include average, min/max, tips to reduce

Compare with Previous Periods

Compare current month vs last month/year.

Useful for seeing improvement.

Update/Delete an Activity Record

Allow correcting any data entry errors

Emission Reduction Tips

Show suggestions based on their habits (e.g., "Carpool to reduce car emissions")

Exit

 Welcome to Carbon Emissions Calculator

    1. Register / Login
    2. Add Emission Activity
    3. View Emission History
    4. Generate Emissions Report
    5. Compare with Previous Records
    6. Update or Delete an Activity
    7. Get Emission Reduction Tips
    8. Exit
    Enter your choice: 






