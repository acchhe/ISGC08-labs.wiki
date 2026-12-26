Class Diagram – Analysis

Purpose

The analysis class diagram identifies the main domain classes of the text editor, their responsibilities, attributes, operations and relationships.

Description

The analysis model consists of two main classes: Document and TextFile.

Document

The Document class represents the text document currently being edited by the user.

Its responsibilities are:

Storing the text content.

Updating the text content.

Providing access to the text content.

Keeping track of unsaved changes.

Marking the document as saved.

TextFile

The TextFile class represents a text file in the file system.

Its responsibilities are:

Storing file information.

Opening existing text files.

Saving text content to an existing file.

Saving text content to a new file location.
<img width="672" height="351" alt="analysis_class_diagram drawio" src="https://github.com/user-attachments/assets/b8422ab7-3422-4c30-9040-187b702e6fde" />


Relationship

The Document and TextFile classes have an association with a multiplicity of 0..1 at both ends.

A Document may exist without an associated TextFile, for example when the user creates a new document that has not yet been saved. A TextFile may also exist without being associated with the currently edited Document.

Diagram