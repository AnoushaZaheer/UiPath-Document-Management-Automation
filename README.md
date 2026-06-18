# UiPath Document Management Automation

## Overview

This UiPath automation processes client documentation received in ZIP format. The workflow validates the input file, extracts its contents, renames documents according to business rules, classifies files by document type, organizes them into dedicated folders, and archives processed inputs.

The solution demonstrates end-to-end document intake and file management automation commonly used in enterprise environments.

## Features

* Validate ZIP file availability
* Extract compressed client documentation
* Process multiple client folders
* Rename files using client-based naming conventions
* Classify Contract documents
* Classify Invoice documents
* Create destination folders dynamically
* Move documents to designated locations
* Archive processed ZIP files
* Log workflow execution details

## Technologies Used

* UiPath Studio 2024.10
* System Activities
* Compression Activities
* File and Folder Activities
* Conditional Logic
* Looping Activities
* Logging Activities

## Process Flow

1. Verify the input ZIP file exists.
2. Extract the contents of the ZIP archive.
3. Iterate through client folders.
4. Iterate through files within each folder.
5. Rename files using the client folder name.
6. Identify document type based on filename.
7. Create Contracts and Invoices folders when required.
8. Move Contract documents to the Contracts folder.
9. Move Invoice documents to the Invoices folder.
10. Archive the processed ZIP file.
11. Log execution results.

## Business Rules

### Contract Documents

Files containing the keyword **"Contract"** are:

* Renamed using the client naming convention
* Moved to the Contracts folder

### Invoice Documents

Files containing the keyword **"Invoice"** are:

* Renamed using the client naming convention
* Moved to the Invoices folder

### Processed Files

After successful processing:

* The original ZIP file is moved to a Processed folder
* The archive is retained for audit and traceability purposes

## Skills Demonstrated

* ZIP File Processing
* File Management Automation
* Document Classification
* Dynamic Folder Creation
* File Renaming
* Directory Operations
* Business Rule Implementation
* Process Archiving
* Logging and Monitoring
* End-to-End Workflow Automation

## Project Structure

Input/
├── Client Documentation.zip

Processing/
├── Extract Documents
├── Rename Files
├── Classify Documents

Output/
├── Contracts/
├── Invoices/
└── Processed/

Main.xaml
project.json
README.md

## Course Information

This project was developed as part of the UiPath Automation Developer Professional Training (v2024.10). It demonstrates practical implementation of document intake automation, file classification, folder management, and business process automation using UiPath.

## Author

Anousha

UiPath Developer | RPA Enthusiast
