# Database Design and ER Diagram for Rideshare Application

This documentation provides a comprehensive overview of the database design for the Rideshare Application, including key tables, relationships, and primary and foreign key constraints. The database is structured to facilitate efficient management of admins, employees, volunteers, customers, and rides, supporting seamless operation and data integrity across the platform.

The **Entity-Relationship (ER) Diagram** included here visually represents the relationships between tables, showing how the core entities interact with each other. Key tables include `Admin`, `Employee`, `Volunteers`, `Customers`, and `Rides`, each with designated primary keys and relationships to ensure consistency in data handling, volunteer scheduling, and ride management.

This page is organized as follows:
1. **Admin Table** – Manages admin details and their handled employees.
2. **Employee Table** – Manages employee data and assigned volunteers.
3. **Volunteers Table** – Tracks volunteer availability and assigned rides.
4. **Customers Table** – Contains customer information and requested rides.
5. **Rides Table** – Stores ride details, linking volunteers with customers.

The database structure supports easy scalability, allowing additional features to be integrated into the application without significant redesign. Each table's structure, key fields, and references are detailed below for clarity and further development.




## Admin Table
| Column          | Description                                                                   |
|-----------------|-------------------------------------------------------------------------------|
| **AdminID**     | Primary Key                                                                  |
| **Email**       | Admin email address                                                          |
| **firstName**   | Admin first name                                                             |
| **lastName**    | Admin last name                                                              |
| **Phone**       | Admin phone number                                                           |
| **employeeHandled** | Array of Employee IDs (references `EmployeeTable.EmployeeID`)            |

## Employee Table
| Column             | Description                                                               |
|--------------------|---------------------------------------------------------------------------|
| **EmployeeID**     | Primary Key                                                              |
| **Email**          | Employee email address                                                   |
| **firstName**      | Employee first name                                                      |
| **lastName**       | Employee last name                                                       |
| **Phone**          | Employee phone number                                                    |
| **VolunteerIDArray** | Array of Volunteer IDs (references `VolunteersTable.VolunteerID`)      |

## Volunteers Table
| Column            | Description                                                                |
|-------------------|----------------------------------------------------------------------------|
| **VolunteerID**   | Primary Key                                                               |
| **Email**         | Volunteer email address                                                   |
| **firstName**     | Volunteer first name                                                      |
| **lastName**      | Volunteer last name                                                       |
| **Phone**         | Volunteer phone number                                                    |
| **RideIDArray**   | Array of Ride IDs (references rides taken from `Rides Table`)             |

## Customers Table
| Column            | Description                                                                |
|-------------------|----------------------------------------------------------------------------|
| **CustomerID**    | Primary Key                                                               |
| **Email**         | Customer email address                                                    |
| **firstName**     | Customer first name                                                       |
| **lastName**      | Customer last name                                                        |
| **Phone**         | Customer phone number                                                     |
| **zipCode**       | Customer zip code                                                         |
| **RideIDArray**   | Array of Ride IDs (references rides requested from `Rides Table`)         |
## Rides Table
| Column           | Description                                                            |
|------------------|------------------------------------------------------------------------|
| **rideID**       | Primary Key                                                           |
| **volunteerID**  | Foreign Key (references `VolunteersTable.VolunteerID`)                |
| **startLocation**| Starting location of the ride                                         |
| **endLocation**  | Ending location of the ride                                           |
| **dateCreated**  | Date the ride was created                                             |
| **rideID**       | Foreign Key (references `Rides Table.rideID` for related rides)       |

![image](https://github.com/user-attachments/assets/0ef90285-4eca-40b5-9ec4-1b3d99293c35)


[View File on Google Drive](https://drive.google.com/file/d/11job_5jSgcdyhUyrML29euhwMmAsOyYK/view?usp=sharing)
