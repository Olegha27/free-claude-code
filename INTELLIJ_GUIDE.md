# IntelliJ IDEA Setup Guide - Enchanted Armory Database Application

## Quick Summary
The project has been configured as a **Maven project** for IntelliJ IDEA. Simply open it and run!

## 📋 Prerequisites
- JDK 17 or higher installed
- IntelliJ IDEA (Ultimate or Community)
- Maven (bundled with IntelliJ is fine)

## 🔧 Open Project in IntelliJ

### Method 1: Direct Open (Recommended)
1. Open IntelliJ IDEA
2. Click **File → Open...**
3. Navigate to: `/Users/olegha27/free-claude-code`
4. Select the directory and click **Open**
5. If prompted, trust the project and enable Maven auto-import

### Method 2: From Command Line
```bash
cd /Users/olegha27/free-claude-code
idea .
```

## 📦 Project Configuration

### Maven (Auto-configured)
The `pom.xml` file includes:
- **JavaFX 21.0.2** (javafx-controls, javafx-fxml)
- **H2 Database 2.2.224**
- Maven Assembly Plugin for creating fat JAR
- Compilation target: Java 17

### Source Structure
```
src/main/java/
└── enchanted/
    └── armory/
        ├── DatabaseApp.java           (Main class)
        ├── DatabaseHelper.java          (Database operations)
        ├── Employee.java                (Employee entity)
        ├── EmployeeGUI.java             (Employee UI)
        ├── EnchantedWeapon.java         (Weapon entity)
        ├── EnchantedWeaponGUI.java      (Weapon UI)
        └── Person.java                  (Person entity)
```

## ▶️ Running the Application

### Option 1: Maven Run (Recommended)
In IntelliJ's terminal (bottom panel):
```bash
mvn javafx:run
```

### Option 2: Run Configuration
1. Right-click on `enchanted/armory/DatabaseApp.java`
2. Select **Run 'DatabaseApp.main()'
3. If prompted, IntelliJ will automatically create run configuration

### Option 3: Create Run Configuration Manually
1. Click **Run → Edit Configurations...**
2. Click **+ → Application**
3. Configure:
   - **Name**: DatabaseApp
   - **Main class**: `enchanted.armory.DatabaseApp`
   - **VM options**: `--add-modules javafx.controls,javafx.graphics,javafx.base`
   - **Working directory**: `$PROJECT_DIR$`
4. Click **Apply → Run**

## 🔨 Building a Standalone JAR
To create a self-contained JAR with all dependencies:
```bash
mvn clean compile package
```

The fat JAR will be created at: `target/database-app-1.0-jar-with-dependencies.jar`

Run it with:
```bash
java -jar target/database-app-1.0-jar-with-dependencies.jar
```

## 🐛 Troubleshooting

### Issue: "JavaFX runtime components are missing"
**Solution**: Ensure Maven auto-import is enabled:
1. Click **File → Settings → Build, Execution, Deployment → Build Tools → Maven**
2. Check **"Import Maven projects automatically"**
3. Click **File → Invalidate Caches / Restart**

### Issue: "Maven home directory not found"
**Solution**: Use bundled Maven:
1. **Settings → Build, Execution, Deployment → Build Tools → Maven**
2. Select **"Use Maven wrapper"** or point to IntelliJ's bundled Maven

### Issue: "Module not found: enchanted.armory"
**Solution**: 
1. Right-click `pom.xml` → **Maven → Reload project**
2. If still fails: **File → Invalidate Caches / Restart**

### Issue: Compilation fails on text blocks (""")
**Solution**: Ensure IntelliJ is using JDK 17+:
1. **File → Project Structure → Project**
2. Set **Project SDK** to JDK 17 (or higher)
3. Set **Project language level** to 17

## ✅ Verify Successful Setup

1. **Project loads**: All Java files recognized (no red errors)
2. **Maven dependencies resolved**: javafx-controls and h2 show in External Libraries
3. **DatabaseApp.java**: Can navigate to class (Ctrl+Click on `DatabaseApp`)
4. **Run successful**: Application window opens with two tabs

## 🎯 Features to Test

### Employee Tab:
1. Add employee: Enter name, check work days, click "Add New Employee"
2. Select employee from list → form auto-populates
3. Click "Fill Form Step by Step" → watch fields fill one by one

### Weapon Tab:
1. Click "Add Test Data" → sample weapons appear
2. Select weapon → details populate in form
3. Edit and click "Update Weapon" → list refreshes

## 📂 Important Files

- **pom.xml**: Maven configuration (DO NOT EDIT manually)
- **src/main/java/enchanted/armory/DatabaseApp.java**: Main entry point
- **BUILD_INSTRUCTIONS.md**: Detailed documentation
- **QUICKSTART.md**: Quick reference guide

## 📚 Additional Resources

- JavaFX Documentation: https://openjfx.io/
- H2 Database: https://www.h2database.com/
- Maven Help: https://maven.apache.org

The project is now ready to run in IntelliJ IDEA!
