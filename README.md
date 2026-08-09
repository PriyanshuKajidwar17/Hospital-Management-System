# Hospital Management System

Hospital Management System is a Java based console application developed to manage basic hospital operations. The project demonstrates the use of Core Java and Object Oriented Programming concepts for managing doctors and patients.

## Features

Patient management

Doctor management

Add and view patient details

Add and view doctor details

Basic hospital record management

CRUD operations

MySQL database integration

Console based user interaction

## Technology Stack

Java

Core Java

Object Oriented Programming

Collections

MySQL

JDBC

Git and GitHub

## Project Structure

Hospital-Management-System
|
|-- src
|   |-- HospitalManagementSystem
|   |-- Doctor.java
|   |-- Patient.java
|
|-- out
|-- Hospital-Management-System.iml
|-- README.md


## Prerequisites

Before running the project, make sure the following software is installed

Java Development Kit JDK 8 or higher

MySQL Server

MySQL Workbench

IntelliJ IDEA or Eclipse

Git

## Installation

Clone the repository using Git.

git clone https://github.com/your-username/Hospital-Management-System.git

Open the project in IntelliJ IDEA or Eclipse.

Configure the Java Development Kit.

Install and configure MySQL Server.

Create a database for the application.

Import or execute the provided SQL database script.

Update the database connection details in the Java configuration.

Example database configuration

String url = "jdbc:mysql://localhost:3306/hospital_management";
String username = "root";
String password = "your_password";

Make sure the MySQL JDBC driver is available in the project.

Build and run the application.

Database Configuration

Create the database using the following command.

CREATE DATABASE hospital_management;

Select the database.

USE hospital_management;

Create the required tables according to the SQL script provided with the project.

Update the username and password according to your local MySQL configuration.

## How to Run

Install Java JDK and MySQL.

Create the hospital_management database in MySQL.

Configure the MySQL username, password, and database details in the project.

Open the project in IntelliJ IDEA or Eclipse.

Run the Main.java file.

## Concepts Used

Classes and Objects

Encapsulation

Object Oriented Programming

Methods and Constructors

Collections

Conditional Statements

Exception Handling

JDBC connectivity

CRUD operations

MySQL database management

Exception handling

## Future Enhancements

Add database integration

Add role based login

Add appointment management

Add billing management

Add GUI or web interface

## Author

Priyanshu Kajidwar

Developed for academic and learning purposes.
