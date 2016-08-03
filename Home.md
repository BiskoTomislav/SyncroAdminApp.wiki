Welcome to the SyncroAdminApp wiki!

# Syncro DB admin app

Developed as non-profit project for the Croatian organization - Centar za osobni i profesionalni razvoj Syncro (eng. Center for personal and professional development).

Application helps with managing and tracking company's users, partners and projects.

## Development

Developed with Spring Boot, Thymleaf, Bootstrap, jQuery and MongoDb. 

Deployed on Ubuntu server and Tomcat application web server.

## Usage

Application tracks company's users and partners and partnerships, projects they participated.

Application user can do CRUD operations on all entities (User, Partner, Partnership, Project) and connect users/partners with partnership/projects they participated in.

Additionally, admin user can add new application users.

## Screens

### Login was made with Spring security.

![login](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/login.PNG?raw=true)

![bad login](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/loginbad.PNG?raw=true)

### Basic table view, with more detailed view after click on row.

![Table view](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/usersTable.PNG?raw=true)

![Details view](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/details.PNG?raw=true)

### Search

Tabular view has option for a search. Search is done on against all collumns.

![search](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/search.PNG?raw=true)

### Add/Edit views as forms with input fields.

![Edit](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/userEdit.PNG?raw=true)

![Add project to an user](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/addProject.PNG)

### Admin users can add new application users

![Administration](https://github.com/BiskoTomislav/SyncroAdminApp/blob/master/administration.PNG)
 