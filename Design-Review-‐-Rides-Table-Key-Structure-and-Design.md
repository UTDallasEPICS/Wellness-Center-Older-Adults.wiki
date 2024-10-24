# Problem Statement

There are a few problems regarding the design of the user tables and their keys:

1. The customer table does not contain the `zipcode` field.
2. Right now there is only a user table that represents the employees volunteers, and admins. Should this stay the same going forward, or should a separate table be made for volunteers and employees? 
3. The use of a foreign key in the rides table for `customerID` and `driverID` and is controversial because using a foreign key would simplify the retrieval of related data, such as the `name`, `number`, and `address` from the user table (admin, customer, and volunteer tables), making it more efficient to fetch this information when needed. However, the current approach avoids using a foreign key, which also works well for now, as the amount of data being stored is relatively small and manageable without the need for complex relationships.



# Single User Table Pros and Cons
## Pros