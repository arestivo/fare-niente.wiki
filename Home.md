# Fare Niente

A simple todo list in vanilla PHP.

## Mockups

![Mockup](https://raw.githubusercontent.com/arestivo/fare-niente-php/master/documentation/mockups.png)

## Navigation

![Navigation](https://raw.githubusercontent.com/arestivo/fare-niente-php/master/documentation/navigation.png)

## Database

![Database](https://raw.githubusercontent.com/arestivo/fare-niente-php/master/documentation/database.png)

## Steps

The code has been carefully added in small steps to allow students to understand each topic in an incremental fashion:

### 1. Documentation 
[View](https://github.com/arestivo/fare-niente/tree/1-documentation) | [Changes](https://github.com/arestivo/fare-niente/commit/d867cb53e22fd5745869cf4cba3bc9331d9bc10c)

* Added example mockups for most important pages (what pages should look like).
* Added and example navigation diagram (how pages connect to each other).
* Added a database schema diagram (relational model).

### 2. HTML and CSS 
[View](https://github.com/arestivo/fare-niente/tree/2-html-css) | [Changes](https://github.com/arestivo/fare-niente/commit/8dce9154078a60379399260e432f39a3c24d035c)

* Pages in plain HTML and CSS were created.
* Some dummy PHP action scripts were created so that the non-functional prototype behaves similarly to the final product. 

### 3. Templates 
[View](https://github.com/arestivo/fare-niente/tree/3-templates) | [Changes](https://github.com/arestivo/fare-niente/commit/e5716c2327433e9e7df94570f01c5ce52147b4fe)

* HTML code was separated into templates.
* Templates reside in the _templates_ folder.
* To use a template, a page must first include the correct template file and them call the desired template function.
* Templates can receive parameters.
* A mock array representing list data was created for the page _list.php_.

### 4. Database 
[View](https://github.com/arestivo/fare-niente/tree/4-database) | [Changes](https://github.com/arestivo/fare-niente/commit/c6597836df2fad94be792d976a558849d977742f)

* Database SQL code and SQLite database was created.
* Functions to retrieve data were created in the _database_ folder.
* A singleton that allows easy database access was created in _includes/database.php_.
* The mock array in _list.php_ was replaced with a call to get _getUserLists()_. 

### 5. Folders 
[View](https://github.com/arestivo/fare-niente/tree/5-folders) | [Changes](https://github.com/arestivo/fare-niente/commit/804df219a0a0fcb23e777f4c2895f4fa0213e454)

* Code was organized into folders; specifically, pages and actions were separated into their own folders. 
* Most includes had to be changed as a result.
* An _index.php_ page with a single redirect to the *login* page was added.

### 6. Login and logout 
[View](https://github.com/arestivo/fare-niente/tree/6-login-logout) | [Changes](https://github.com/arestivo/fare-niente/commit/698a89bace659e9e964bfb5bb2329bd65fc099ff)

* Authentication was added.
* Actions for login and logout were implemented.
* Code to verify if user is logged in and to get only lists belonging to the logged in user was added.

### 7. Modifify Data 
[View](https://github.com/arestivo/fare-niente/tree/7-modify) | [Changes](https://github.com/arestivo/fare-niente/commit/8909b0b1e448070bb1b61784a92513f3047d08ee)

* Features that allow the modification of the database were added.
* It is now possible to add lists, add and delete items, and signup.
* New functions that modify data in the database were added in the _database_ folder.

### 8. Ajax 
[View](https://github.com/arestivo/fare-niente/tree/8-ajax | [Changes](https://github.com/arestivo/fare-niente/commit/4d9973c88ff026e8b131ffe6c52d2f4e60ce4ebc)

* An _api_ folder was added for Ajax requests.
* A _js_ folder was created to store Javascript code.
* It is now possible to toggle an item state via Ajax.

### 9. Messages 

[View](https://github.com/arestivo/fare-niente/tree/9-messages | [Changes](https://github.com/arestivo/fare-niente/commit/cde20916d89b203ee7938eabca744aa182b216d5)

* The _header_ template now outputs messages stored in the session.
* Actions store messages in the session.
* CSS was added to style the messages.

### 10. Messages 

[View](https://github.com/arestivo/fare-niente/tree/10-security

* Added XSS protection [Changes](https://github.com/arestivo/fare-niente/commit/2a0275b4da2f99e9e12360efae47fd4570757746)
* Random salt in passwords [Changes](https://github.com/arestivo/fare-niente/commit/528e5002c160aade62f4841629ad926faff79ece)
* Added CSRF protection in action_delete_item [Changes](https://github.com/arestivo/fare-niente/commit/64558cc8bcf2277c5591a39e0f6d1253458c1ae6)
