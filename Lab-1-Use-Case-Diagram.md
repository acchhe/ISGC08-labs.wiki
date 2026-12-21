# Use Case Diagram – Analysis

## Purpose

The use case diagram illustrates the functional requirements of the text editor from the user's perspective.

Description

The primary actor is the User, who interacts with the Text Editor application.

The application supports the following use cases:

* Edit Text

* Copy Text
<img width="1062" height="552" alt="use_case drawio" src="https://github.com/user-attachments/assets/aae2fd6c-5dba-4cf3-b1c8-f972e2ef61a8" />


* Cut Text

* Paste Text

* Open Existing File

* New File

* Save File

* Save File As

* Exit Program

* Handle Unsaved Changes

The Handle Unsaved Changes use case extends New File, Open Existing File and Exit Program when the current document contains unsaved changes.

Diagram