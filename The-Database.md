# Concepts
The base version of Projtrack utilizes a database consisting of:
## Projects
The heart of the system, projects are records of individual tasks that Users have undertaken. These projects group the other models into coherent data that can be collected and analyzed as necessary.
## Clients

Clients are groups of information identifying the faculty/staff/student associated with the project. The current version requires a first name, a last name, an email address, and a department.

## Departments

This is an attribute of `Client` used for identifying which department projects are associated with.

## Semesters
## Types
## Users

This model is used for associating developers with projects, as well as backing the login system.