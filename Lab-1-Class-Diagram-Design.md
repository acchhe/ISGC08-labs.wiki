
<img width="1493" height="1043" alt="class_diagram - Design drawio" src="https://github.com/user-attachments/assets/708ee705-bee6-4e61-8746-f7926847c617" />
Class Diagram – Design

Purpose

The design class diagram describes the detailed object-oriented structure of the text editor based on the Model-View-Controller (MVC) architectural pattern.

The diagram defines the classes, interfaces, attributes, method signatures and relationships required for the future implementation of the application.

Classes and Interfaces

Component

Responsibility

Model

Defines the Model operations.

EditorModel

Coordinates document management and file operations.

Document

Manages text content and modification state.

TextFile

Handles file operations and stores the file path.

View

Defines the View operations.

EditorView

Manages the graphical user interface using Java Swing.

Controller

Defines the available user actions.

EditorController

Coordinates interactions between the Model and View.

Main

Creates and connects the architectural components.

Relationships

Realisation

The concrete MVC classes implement their corresponding interfaces:

EditorModel implements Model.

EditorView implements View.

EditorController implements Controller.

Association

The MVC components communicate through interface references:

EditorController is associated with Model.

EditorController is associated with View.

EditorView is associated with Controller.

These associations support loose coupling between the architectural components.

Composition

EditorModel manages the internal Document and TextFile objects.

EditorModel contains one Document.

EditorModel contains zero or one TextFile.

The optional TextFile allows a Document to exist before it has been saved to a file.

Dependency

The Main class depends on EditorModel, EditorView and EditorController because it is responsible for creating and connecting these components.

Diagram



Related Documentation

For a detailed explanation of the architectural decisions and design principles, see [MVC Architecture](https://github.com/acchhe/ISGC08-labs/wiki/Lab-1-MVC-Architecture).