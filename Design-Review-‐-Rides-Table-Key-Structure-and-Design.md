# Problem Statement

There are a few problems regarding the design of the user tables and their keys:

1. The customer table does not contain the `zipcode` field.

2. Right now there is only a user table that represents the employees volunteers, and admins. Should this stay the same going forward, or should a separate table be made for volunteers and employees? 

3. The usage of the foreign key in the rides table is controversial because using one will make it easier to fetch data from the tables but not using one right is good as well because we do not have that much data to store at the present moment.