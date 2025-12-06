# Introduction:

This document reviews the initial design challenges and documents the final architectural decisions made regarding the database structure, user management, and key relationships in the Rideshare Application. This analysis focuses on ensuring the implemented schema is scalable, efficient, and accurately reflects the application's user roles and data relationships.

# Current Implemented Solution Overview

## During development, we adopted a hybrid approach that resolved many of the design conflicts presented below:

- **User Management**: We maintained a single User model for all platform users (Admin, Employee, Volunteer), using a separate VolunteerInfo model for role-specific data. This simplifies authentication while providing the necessary structure for volunteer data.

- **Key Relationships**: We implemented Foreign Keys for all relationships via Prisma ORM (e.g., customerID on the Ride model), which ensures data integrity and simplifies retrieval.

- **Address/Location**: We utilize a separate Address model to normalize location data, preventing redundancy.

# Problem Statement & Resolution

We initially faced three core design problems; here is how the implemented Prisma schema addresses them:

## User Model
| Initial Problem| Design Conflict Review| Final Resolution (Implemented) |
|---------------------------|---------------------------|---------------------------------|
| **User Table Structure (Single vs. Split Tables)**|Should all roles (Admin, Employee, Volunteer) be in one table, or split into separate tables?| Single User Model with VolunteerInfo Model. This approach provides a simple authentication base (User model) while separating volunteer-specific data (status, hours) into the 1:1 linked VolunteerInfo model, providing role-specific fields without splitting the core user base.|
| **Foreign Key Usage (Retrieval vs. Complexity)**| Should we use Foreign Keys for relationships like customerID on the Ride model? |Yes, Foreign Keys are used. We utilize Prisma's ORM to manage these relationships. This guarantees data integrity, simplifies efficient querying, and supports data aggregation (e.g., pulling all rides for a specific customer).|
| **Customer Data Completeness**| The original design lacked crucial address fields like zipCode.|Resolved by Address Model. We introduced a separate Address model linked to the Customer model, allowing us to store complete location data (street, city, postalCode).|

# Rationale for Final Decisions

The final implemented structure offers the following benefits, which outweighed the complexity of the old design:

| Implemented Feature| Description                                                               |
|--------------------|---------------------------------------------------------------------------|
| **Single User Model**             | Simplicity & Role Management: Authentication using Auth0 is clean, and assigning roles (role field) is straightforward.|
| **Dedicated VolunteerInfo Model**         | Role-Specific Fields: Provides a clean way to add volunteer-only fields (e.g., status) without adding irrelevant fields to Admin/Employee records. |
| **Prisma/Foreign Keys**         | Efficient Data Retrieval: Using Foreign Keys via Prisma makes queries for related data (e.g., fetching a customer's name and address linked to a ride) fast and reliable. |

Created by: Rithwik Chittineni, Deethya Janjanam

Contributors: Arif Nizami, Calvin Van, Atreya Ghosh, Aaryaa Moharir