# CodeIgniter-3-Learning-Journey
th Semester Web Technologies | Learning CodeIgniter 3, XAMPP Installation, Configuration and Project Setup.

# CodeIgniter 3 Learning Journey

## About This Repository

This repository documents my learning journey of CodeIgniter 3 as part of my 5th Semester Web Technologies course.

Here, I will document the installation, configuration, project setup, database connection, and practical implementation of CodeIgniter 3 using XAMPP.

## Learning Objectives

- Understanding XAMPP and its setup.
- Installing and configuring CodeIgniter 3.
- Understanding the MVC architecture.
- Learning Controllers, Models, and Views.
- Connecting MySQL database with CodeIgniter.
- Building a practical web development project.

**Note:** This repository is created for learning and educational purposes.
## 1. Introduction to XAMPP
XAMPP is a free and open-source software package that provides a local web server environment for web development.

It includes:

- **Apache:** Web server that handles HTTP requests.
- **MySQL/MariaDB:** Database management system.
- **PHP:** Server-side scripting language.
- **phpMyAdmin:** Web-based tool for managing databases.

### Why I Used XAMPP

I used XAMPP to create a local development environment for running and testing my CodeIgniter 3 project on my computer.

## 2. Downloading and Installing XAMPP

I downloaded XAMPP from its official website.

**Official Website:** https://www.apachefriends.org/

### Installation Steps

1. Open the official XAMPP website.
2. Select the Windows version.
3. Download the XAMPP installer.
4. Run the downloaded installer.
5. Follow the installation wizard.
6. Select the required components.
7. Choose the installation directory.
8. Complete the installation process.

### Installation Directory

XAMPP was installed on my Windows computer.

The default installation directory is:

`C:\xampp`

## 3. Starting XAMPP Services

After installing XAMPP, I opened the XAMPP Control Panel to start the required services.

### Services Used

**1. Apache**

Apache is used as a web server to run PHP-based web applications locally.

**2. MySQL**

MySQL is used to manage the database for the project.

### Steps

1. Open XAMPP Control Panel.
2. Click the Start button next to Apache.
3. Click the Start button next to MySQL.
4. Both services should show a running status.

These services provide the local environment required to run my CodeIgniter 3 project.


## 4. Introduction to CodeIgniter 3

CodeIgniter 3 is a lightweight PHP framework used for developing dynamic web applications.

It follows the MVC (Model-View-Controller) architecture, which helps organize application code into separate components.

### Main Features

- Lightweight and fast.
- MVC architecture.
- Easy to configure.
- Database support.
- Reusable libraries and helpers.

### Why I Used CodeIgniter 3

I used CodeIgniter 3 for my Web Technologies practical project to understand PHP framework development and learn how to build dynamic websites using MVC architecture.
## 5. Downloading CodeIgniter 3

I downloaded CodeIgniter 3 from its official GitHub repository.

**Official Repository:** https://github.com/bcit-ci/CodeIgniter

### Steps

1. Open the CodeIgniter 3 GitHub repository.
2. Click the Code button.
3. Select Download ZIP.
4. Extract the downloaded ZIP file.
5. Rename the extracted folder according to your project name.

### Project Name

`myportfolio`

### Next Step

The extracted CodeIgniter 3 files were placed inside the XAMPP `htdocs` directory for local development.
## 6. Setting Up the Project Folder

After downloading and extracting CodeIgniter 3, I created my project folder inside the XAMPP `htdocs` directory.

### Project Location

`C:\xampp\htdocs\myportfolio`

### Steps

1. Open the XAMPP installation directory.
2. Open the `htdocs` folder.
3. Create a new folder named `myportfolio`.
4. Copy the extracted CodeIgniter 3 files into this folder.
5. Make sure that `application`, `system`, and `index.php` are inside the project folder.

### Running the Project

After starting Apache in XAMPP, I opened the project in my browser using:

`http://localhost/myportfolio/`

This URL runs the CodeIgniter 3 project locally.
## 7. Understanding CodeIgniter 3 Folder Structure

CodeIgniter 3 contains different folders and files that help organize the web application.

### Important Folders and Files

**1. application/**

Contains the main application code, including controllers, models, views, configuration, and other application files.

**2. system/**

Contains the core CodeIgniter framework files and libraries.

**3. index.php**

The main entry point of the CodeIgniter application. It loads the framework and starts the application.

**4. application/controllers/**

Contains controllers that handle user requests and manage application flow.

**5. application/models/**

Contains models that handle database operations and data management.

**6. application/views/**

Contains the user interface files displayed in the browser.

**7. application/config/**

Contains configuration files for the application, including database and URL settings.

### MVC Architecture

CodeIgniter follows the Model-View-Controller architecture:

- **Model:** Handles data and database operations.
- **View:** Displays the user interface.
- **Controller:** Connects the Model and View and handles application requests.
- ## 8. Configuring CodeIgniter 3

After setting up the project folder, I configured the main CodeIgniter configuration files.

### 1. Base URL Configuration

File location:

`application/config/config.php`

I configured the base URL to run my project locally.

```php
$config['base_url'] = 'http://localhost/myportfolio/';
```

### 2. Database Configuration

File location:

`application/config/database.php`

I configured the database connection settings.

```php
'hostname' => 'localhost',
'username' => 'root',
'password' => '',
'database' => 'portfolio_db',
'dbdriver' => 'mysqli',
```

These settings allow CodeIgniter to connect with the MySQL database through XAMPP.
