# Problem Statement 

There are a few problems regarding the design of the user tables and their keys: 

1. The customer table does not contain the `zipcode` field. 

2. Right now, there is only a user table that represents the employees, volunteers, and admins. Should this stay the same going forward, or should a separate table be made for volunteers and employees?  

3. The use of a foreign key in the rides table for `customerID` and `driverID` and is controversial because using a foreign key would simplify the retrieval of related data, such as the `name`, `number`, and `address` from the user table (admin, employee, and volunteer tables), making it more efficient to fetch this information when needed. However, the current approach avoids using a foreign key, which also works well for now, as the amount of data being stored is relatively small and manageable without the need for complex relationships. 

# Pros and Cons 

## Single User Table  

### Pros 

- Simple schema makes it easier to manage a single table for all user types. 

- Easier Role Management because all of users would be stored in one table making it easier to assign roles. 

- Simple queries because of the single table structure. 

### Cons 

- Scalability would be a problem because when more data points are added it would make it difficult and inefficient to search through the singular table. 

- Volunteers and Employees would have the same level of permissions (though could possibly be offset by having a field marking whether the user has admin/employee permissions, a role key). 

- If we want to change the schema of just employees or volunteers, we will have to change the entire table  

- Users with different roles may have fields irrelevant to them (e.g., an Admin might have fields meant for a Volunteer). 

## Split Tables for Admin, Employee, and Volunteer 

### Pros 

- Each table can have role-specific fields. 

- Role-specific queries will be more straightforward since they work on their dedicated tables. 

- Would separate permissions for Admin, Employee, and Volunteer  

- Better Scalability 

### Cons 

- May break database into multiple tables unnecessarily. 

- May add necessity for multiple foreign keys inside of other tables in the future. 

## Foreign Key Usage  

### Pros 

- Easier and more efficient data retrieval because the foreign key columns are indexed so getting to an index is much faster than having to traverse through all the columns. 

- Better structure/organization. 

### Cons 

- Requiring foreign keys will make the schema more complex especially if we have to split the tables into 3. 

- Increased complexity in adding rows to the database as having foreign keys will require us to fetch rows from other tables.  

# Proposed Solution 

We will keep the foreign key structures as well as the Customer table.  
 
1. The foreign key allows for more forms of data aggregation, such as pulling all rides for a certain customer using foreign keys. 

2. It will be easier to remove the customer table in the future if it is not needed than adding it the future. 

# New Stories

1. Restructure the ride APIs to use foreign keys.

2. Reformat any add forms to have the proper fields matching the changed class models.

3. Change the routes of the ride APIs to be stored unanimously under a /rides/* route.

4. Add `zipcode` field to the customer table.

5. Add volunteers, employees, admin table and remove users table. Make sure user authentication does not break because of this.


Created by: Rithwik Chittineni

Contributors: Arif Nizami, Calvin Van, Atreya Ghosh, Aaryaa Moharir