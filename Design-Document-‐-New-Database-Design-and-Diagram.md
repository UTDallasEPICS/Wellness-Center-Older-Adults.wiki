
<img width="770" height="584" alt="Screenshot 2025-12-06 150342" src="https://github.com/user-attachments/assets/ea2bf8fb-76e3-475f-8b93-1035f59fa55d" />
# Database Design and ER Diagram for Rideshare Application

This documentation provides a comprehensive overview of the current database design for the Rideshare Application, based on the schema.prisma file, including key models, relationships, and primary and foreign key constraints. The database is structured to facilitate efficient management of users, customers, volunteers, and rides, supporting seamless operation and data integrity across the platform. The Entity-Relationship (ER) Diagram visually represents the relationships between models, showing how the core entities interact with each other. Key models include User, Customer, VolunteerInfo, Address, and Ride, each with designated fields and references to ensure consistency in data handling and ride management.

This page is organized as follows:
1.  **User Model** – The single source of truth for all system users (Admins and Employees/Volunteers).
2.  **VolunteerInfo Model** – Stores volunteer-specific data and tracks their status, linked to the `User` model.
3.  **Customer Model** – Contains non-system user (client) information and links them to their primary address.
4.  **Address Model** – Stores location data referenced by both `Customer` and `Ride` models.
5.  **Ride Model** – Stores all operational ride details, linking the assigned volunteer with the customer and pickup/drop-off addresses.

The database structure supports easy scalability, allowing additional features to be integrated into the application without significant redesign. Each table's structure, key fields, and references are detailed below for clarity and further development.



## User Model
| Column                    | Description                                                                   |
|---------------------------|-------------------------------------------------------------------------------|
| **id**                    | Primary Key (Auto-incrementing)                                               |
| **email**                 | Unique user identifier (Used for Auth0)                                       |
| **firstName, lastName**   | User's name                                                                   |
| **phone**                 | User contact number                                                           |
| **role**                  | Defines access: 'ADMIN', 'EMPLOYEE', or 'VOLUNTEER'                           |
| **isAdmin**               | Boolean flag for quick admin access check                                     |
| **isArchived**            | Boolean flag for account deactivation                                         |
| **volunteer**             | Array of Employee IDs (references `EmployeeTable.EmployeeID`)                 |

## VolunteerInfo Model
| Column             | Description                                                               |
|--------------------|---------------------------------------------------------------------------|
| **id**             | Primary Key (Auto-incrementing)                                           |
| **userID**         | Unique Foreign Key linking to the User.id                                 |
| **status**         | Volunteer availability (e.g., 'AVAILABLE', 'UNAVAILABLE')                 |
| **rides**          | Array of Ride models (1:N relationship)                                   |

## Customer Model
| Column                    | Description                                                                |
|---------------------------|----------------------------------------------------------------------------|
| **id**                    | Primary Key (Auto-incrementing)                                            |
| **firstName, lastName**   | Client's name                                                              |
| **customerPhone**         | Client contact number (Unique)                                             |
| **addressID**             | Foreign Key linking to the Address.id                                      |
| **rides**                 | Array of Ride models requested by the customer (1:N relationship)          |

## Address Mode
| Column                   | Description                                                                |
|--------------------------|----------------------------------------------------------------------------|
| **id**                   | Primary Key (Auto-incrementing)                                            |
| **street, city, state**  | Street address components                                                  |
| **postalCode**           | Zip code for location filtering                                            |
| **startRides**           | Array of rides starting at this location                                   |
| **endRides**             | Array of rides ending at this location                                     |

## Ride Model
| Column               | Description                                                            |
|----------------------|------------------------------------------------------------------------|
| **id**               | Primary Key (Auto-incrementing)                                        |
| **customerID**       | Foreign Key (references `VolunteersTable.VolunteerID`)                 |
| **volunteerID**      | Foreign Key referencing VolunteerInfo.id (Set to Null on deletion)     |
| **startAddressID**   | Foreign Key referencing Address.id (Pickup Location)                   |
| **endAddressID**     | Foreign Key referencing Address.id (Drop-off Location)                 |
| **date, pickupTime** | Schedule details for the ride                                          |
| **status**           | Ride status (e.g., 'AVAILABLE', 'RESERVED', 'COMPLETED')               |


![image](https://github.com/user-attachments/assets/0ef90285-4eca-40b5-9ec4-1b3d99293c35)

Created by: Anish Kothuri, Aaryaa Moharir
