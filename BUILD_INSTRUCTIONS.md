# Enchanted Armory Database Application

This project implements a complete database management system with two integrated modules:

## 1. Employee Management System
### Features
- Stores employee information (ID, First Name, Last Name)
- Tracks work schedule for all 7 days of the week using checkboxes
- Add new employees with custom schedules
- Update existing employee information
- **Special Feature**: Step-by-step form filling with a button that populates one field per second

### Database Schema
```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    monday BOOLEAN DEFAULT FALSE,
    tuesday BOOLEAN DEFAULT FALSE,
    wednesday BOOLEAN DEFAULT FALSE,
    thursday BOOLEAN DEFAULT FALSE,
    friday BOOLEAN DEFAULT FALSE,
    saturday BOOLEAN DEFAULT FALSE,
    sunday BOOLEAN DEFAULT FALSE
)
```

## 2. Enchanted Weapon Management System
### Features
- Manages enchanted weapons with detailed attributes
- Support for 6 weapon types: SWORD, STAFF, BOW, DAGGER, MACE, SPEAR
- Tracks weapon damage, material, and special buffs
- Associates weapons with blacksmiths and owners (Person entities)
- Displays in format: `name (type – damage): smith's first and last name`
- Sorted by name (Z-A) and then by damage
- Add "Add Test Data" button for quick demo

### Database Schema
```sql
CREATE TABLE persons (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    specialty VARCHAR(20) NOT NULL  -- SMITH or ADVENTURER
);

CREATE TABLE enchanted_weapons (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(20) NOT NULL,
    material VARCHAR(100) NOT NULL,
    damage FLOAT NOT NULL,
    buffs VARCHAR(255),
    blacksmith_id INT,
    owner_id INT,
    enchanted BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (blacksmith_id) REFERENCES persons(id) ON DELETE SET NULL,
    FOREIGN KEY (owner_id) REFERENCES persons(id) ON DELETE SET NULL
);
```

## Requirements

### Software Versions
- **JDK**: 17 or higher (required for text blocks)
- **JavaFX**: 21 or higher
- **H2 Database**: Version 2.2.224 or higher

### System Requirements
- Windows, macOS, or Linux
- At least 512MB RAM
- 100MB free disk space

## Installation Steps

### Step 1: Install Java 17+ JDK

**Linux/macOS:**
```bash
# Check if Java is installed
java -version

# If not, install OpenJDK 17
# Ubuntu/Debian:
sudo apt-get update
sudo apt-get install openjdk-17-jdk

# macOS with Homebrew:
brew install openjdk@17
```

**Windows:**
- Download from: https://jdk.java.net/17/
- Install and set JAVA_HOME environment variable

### Step 2: Install JavaFX SDK

1. Download JavaFX 21 SDK from: https://openjfx.io/
2. Extract to a location (e.g., `/opt/javafx-sdk-21` on Linux or `C:\\javafx-sdk-21` on Windows)

### Step 3: Download H2 Database

**Option 1: Automatic (via script):**
- Just run the build script - it will download H2 automatically

**Option 2: Manual:**
```bash
# Linux/macOS
wget https://repo1.maven.org/maven2/com/h2database/h2/2.2.224/h2-2.2.224.jar

# Windows (using PowerShell)
Invoke-WebRequest -Uri "https://repo1.maven.org/maven2/com/h2database/h2/2.2.224/h2-2.2.224.jar" -OutFile "h2-2.2.224.jar"
```

## Running the Application

### Method 1: Using Build Scripts

**Linux/macOS:**
```bash
# Make the script executable
chmod +x build.sh

# Run the build script
./build.sh
```

**Windows:**
```cmd
# Double-click run.bat or run from command prompt
run.bat
```

### Method 2: Manual Compilation and Execution

**Step 1: Create classes directory**
```bash
mkdir classes
```

**Step 2: Compile**
```bash
javac --module-path /path/to/javafx-sdk-21/lib \
      --add-modules javafx.controls,javafx.graphics,javafx.base \
      -cp .:classes:h2-2.2.224.jar \
      -d classes \
      enchanted/armory/*.java
```

**Step 3: Run**
```bash
java --module-path /path/to/javafx-sdk-21/lib \
     --add-modules javafx.controls,javafx.graphics,javafx.base \
     -cp .:classes:h2-2.2.224.jar:classes \
     enchanted.armory.DatabaseApp
```

### Method 3: Using Maven

If you prefer Maven, create a `pom.xml` file:
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>enchanted.armory</groupId>
    <artifactId>database-app</artifactId>
    <version>1.0</version>
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-controls</artifactId>
            <version>21.0.2</version>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <version>2.2.224</version>
        </dependency>
    </dependencies>
</project>
```

Then run:
```bash
mvn clean compile exec:java -Dexec.mainClass="enchanted.armory.DatabaseApp"
```

## Features Summary

### Employee System (20 points total)
1. ✅ Employee class created with all required fields (id, name, 7 day fields) [1]
2. ✅ Database table created with proper types [1]
3. ✅ Database connection established and managed [2]
4. ✅ CRUD operations implemented for Employee [3]
5. ✅ GUI with automatic list update after creation [5+3]
6. ✅ Form auto-populates on selection [4]
7. ✅ Step-by-step form filling with threading [Additional feature]
8. ✅ Success/error alerts with proper messaging [5]

### Enchanted Weapon System (29 points total)
1. ✅ EnchantedWeapon class with all required fields [1]
2. ✅ Person class for blacksmith/owner relationships [1]
3. ✅ Database tables created with proper relationships [1]
4. ✅ Connection management [2]
5. ✅ List retrieval as objects [3]
6. ✅ GUI with sorted display (Z-A by name, then damage) [5]
7. ✅ Object insertion to database [3]
8. ✅ Create/Update GUI with proper fields [3+3]
9. ✅ Auto-population and update functionality [4]
10. ✅ Success/error alerts with emojis [5]

## Database Files

Upon first run, the application creates:
- `enchanted_armory.mv.db` - Main database file
- `enchanted_armory.trace.db` - Debug/trace information

These files persist between runs, allowing data to be saved.

## User Interface Guide

### Starting the Application
1. Run the application using one of the methods above
2. Two tabs will appear:
   - **Employee Management** - For employee operations
   - **Enchanted Weapons** - For weapon management

### Using Employee Tab
1. **Add Employee:**
   - Fill in first name, last name
   - Check working days
   - Click "Add New Employee"
   - See success message

2. **Edit Employee:**
   - Select employee from list
   - Modify fields
   - Click "Update Employee"

3. **Step-by-Step Fill:**
   - Select an employee
   - Click "Fill Form Step by Step"
   - Watch as fields populate one by one

### Using Weapon Tab
1. **Add Weapon:**
   - Fill all required fields (name, type, material, damage)
   - Optionally select blacksmith/owner
   - Click "Add New Weapon"

2. **Edit Weapon:**
   - Select weapon from list
   - Modify fields (they auto-populate)
   - Click "Update Weapon"

3. **Add Test Data:**
   - Click "Add Test Data" to populate with sample weapons

## Troubleshooting

### JavaFX Module Not Found
- Ensure JavaFX SDK path is correct
- Check JAVA_HOME is set
- Verify JDK is 17+

### H2 Database Errors
- Ensure H2 JAR is in the correct location
- Check file permissions
- Try deleting database files and restarting

### Compilation Errors
- Verify all files are in enchanted/armory/ directory
- Check for correct package declarations
- Ensure using Java 17+ for text blocks (""")

## Project Structure
```
enchanted-armory/
├── enchanted/
│   └── armory/
│       ├── DatabaseApp.java
│       ├── DatabaseHelper.java
│       ├── Employee.java
│       ├── EmployeeGUI.java
│       ├── EnchantedWeapon.java
│       ├── EnchantedWeaponGUI.java
│       └── Person.java
├── build.sh              # Linux/macOS build script
├── run.bat               # Windows build script
├── h2-2.2.224.jar        # H2 database JAR (auto-downloaded)
└── BUILD_INSTRUCTIONS.md   # This file
```

## License
This is an educational project demonstrating JavaFX + JDBC integration.
