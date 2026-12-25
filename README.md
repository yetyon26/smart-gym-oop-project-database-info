# projectOOP - Smart Gym System (Simple Beginner Version)

A simple Java Swing + MySQL project for BITP3113.
7 small files only - no packages, no MVC layering - easy for a beginner to read.

## Files (in src)

| File              | What it does                                              | Lecture concept             |
|-------------------|-----------------------------------------------------------|-----------------------------|
| `Main.java`       | Entry point - opens the login window                      | -                           |
| `LoginFrame.java` | Login window (admin or member)                            | Week 11 GUI, Week 12 events |
| `AdminFrame.java` | Admin: view members, register, deactivate                 | Week 11 GUI, Week 12 events |
| `MemberFrame.java`| Member: my points/streak/tier, check in, view history     | Week 11 GUI, Week 12 events |
| `Member.java`     | Member class with private fields + getters/setters        | Week 1d Encapsulation       |
| `PremiumMember.java` | `extends Member`                                       | Week 1b/5 Inheritance       |
| `GymService.java` | All database work in one class (JDBC)                     | JDBC, Week 13 ArrayList     |
| `DatabaseConnection.java` | One method that connects to MySQL                 | JDBC                        |

## How to run in Eclipse

1. Create a Java Project named `projectOOP` and copy the `src` folder in.
2. Right-click the project -> Build Path -> Configure Build Path ->
   Libraries -> Classpath -> Add JARs -> choose `lib/mysql-connector-j-8.4.0.jar`.
3. Start MySQL in XAMPP (`C:\xampp_new`).
4. Run `Main.java`.

## Logins

- Admin: `admin@gym.com` / `admin123`
- Register a member through the admin window, then log in as the member.

## What the system does

- FR01 login (admin + member)
- FR02 admin registers members (duplicate email blocked)
- FR05 admin deactivates members (soft delete - status becomes INACTIVE)
- FR07 member checks in - one check-in per day only (BR03)
- FR08 10 points per check-in (BR02)
- FR09 streak +1 for consecutive days, resets after a missed day (BR04/BR05)
- FR10 tier from points: Bronze <500, Silver <500-999, Gold 1000-1999, Platinum 2000+ (BR07)
- FR14 view attendance history
- BR06 +50 bonus points on every 7-day streak

## Note

The database `smart_gym_db` already exists in your XAMPP MySQL
(the tables were created earlier). If you ever need to recreate it,
use phpMyAdmin (http://localhost/phpmyadmin) or ask me for the SQL script.
