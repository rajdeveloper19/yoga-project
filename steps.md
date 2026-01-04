Laravel Setup Journey — Step-by-Step Summary

This document summarizes all the important steps, issues, and solutions covered while setting up a Laravel development environment on Windows.

1. Installed Required Tools

The following tools were installed and configured:

PHP

Composer

MySQL Server

Git

Laravel Installer

PATH Configuration

Tool

PATH Type

Reason

PHP

System PATH

System-wide tool

Git

System PATH

Used by many apps

MySQL

System PATH

System service

Composer global bin

User PATH

Per-user packages

Laravel installer

User PATH

Installed via Composer

2. Created the First Laravel Project

A new Laravel project was created using:

laravel new yogaproject

Initially, the vendor folder was missing because Composer dependencies did not install correctly.

3. Fixed Missing Vendor Folder

Running composer install initially failed due to missing PHP extensions. The following extensions were enabled in php.ini:

extension=fileinfo

extension=pdo_mysql

extension=mysqli

extension=pdo

After enabling these, Composer successfully installed all dependencies.

4. Fixed 500 Server Error

Laravel returned a 500 error due to:

Missing .env file

Missing APP_KEY

Defaulting to SQLite instead of MySQL

Fixes Applied

copy .env.example .env
php artisan key:generate

Updated .env to use MySQL:

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=yogadb
DB_USERNAME=youruser
DB_PASSWORD=yourpassword

Cleared config cache:

php artisan config:clear

5. Created MySQL Database

A new database was created manually:

CREATE DATABASE yogadb;

Laravel creates tables, not databases, so this step was required.

6. Fixed "could not find driver" Error

This error occurred because pdo_mysql was disabled. Enabling it in php.ini resolved the issue.

7. Fixed Missing Sessions Table

Laravel was using:

SESSION_DRIVER=database

But the sessions table did not exist. It was created using:

php artisan session:table
php artisan migrate

Current Progress

Laravel is now:

Fully installed

Connected to MySQL

Configured with all required PHP extensions

Able to run migrations

Ready for creating custom tables, models, and controllers

Next Steps

Possible next steps include:

Creating custom migrations

Building models and controllers

Designing database structure

Implementing CRUD features

Developing application features such as authentication or booking systems