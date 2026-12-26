# MVC Architecture – Design

## 1. Purpose

The text editor is designed using the Model-View-Controller (MVC) architectural pattern.

The purpose of this architecture is to separate the responsibilities of the application into independent components, improving maintainability, testability and flexibility.

## 2. Model-View-Controller (MVC)

### Model

The Model is responsible for managing application data, document state and file operations.

The Model consists of:

- `Model` – Interface defining the operations available to the Controller.
- `EditorModel` – Coordinates document management and file operations.
- `Document` – Manages text content and tracks unsaved changes.
- `TextFile` – Handles file operations and stores the file path.

The Model is independent of the graphical user interface.

### View

The View is responsible for presenting information and receiving user interactions.

The View consists of:

- `View` – Interface defining the operations available to the Controller.
- `EditorView` – Manages the graphical user interface using Java Swing.

The View displays text, provides file selection dialogs, displays error messages and forwards user actions to the Controller.

### Controller

The Controller coordinates interactions between the Model and the View.

The Controller consists of:

- `Controller` – Interface defining the available user actions.
- `EditorController` – Coordinates application operations.

The Controller receives user actions from the View, invokes the appropriate Model operations and updates the View when necessary.

## 3. Design Principles

### Separation of Concerns (SoC)

Each architectural component has a clearly defined responsibility.

- The Model manages application data and file operations.
- The View manages presentation and user interaction.
- The Controller coordinates application behaviour.

This separation reduces unnecessary dependencies between components and makes the application easier to maintain.

### Loose Coupling

The MVC components communicate through defined interfaces rather than depending directly on concrete implementations.

The interfaces used are:

- `Model`
- `View`
- `Controller`

This allows implementations to be modified or replaced with fewer changes to other components.

### Dependency Inversion Principle (DIP)

The application applies the Dependency Inversion Principle by allowing the MVC components to depend on abstractions rather than concrete implementations.

For example, `EditorController` depends on the `Model` and `View` interfaces instead of directly depending on `EditorModel` and `EditorView`.

### Dependency Injection

Dependencies are supplied externally rather than created directly by the dependent MVC components.

Two forms of Dependency Injection are used:

**Constructor Injection**

The `EditorController` receives its Model and View dependencies through its constructor.

**Setter Injection**

The `EditorView` receives its Controller dependency through the `setController()` method.

Setter Injection allows the View and Controller to be connected after their creation, avoiding a circular constructor dependency.

### Encapsulation

Internal attributes and implementation details are protected through private access modifiers and exposed through defined operations.

For example, the Controller does not directly access the text content or modification state stored inside the Document. Instead, it communicates through the Model interface.

This protects internal application state and provides controlled access to application data.

## 4. Facade Pattern

The `EditorModel` acts as a facade for the underlying `Document` and `TextFile` classes.

It provides a unified interface through which the Controller can perform document and file operations without interacting directly with the underlying classes.

The benefits of this approach include:

- Reduced coupling between the Controller and internal Model classes.
- Simplified communication between architectural components.
- Improved encapsulation of Model operations.
- Centralised coordination of document and file management.

## 5. Application Initialisation

The `Main` class is responsible for creating and connecting the architectural components.

The initialisation process consists of the following steps:

1. Create an instance of `EditorModel`.
2. Create an instance of `EditorView`.
3. Create an instance of `EditorController` and inject the Model and View dependencies.
4. Inject the Controller dependency into `EditorView` using `setController()`.

The `Main` class acts as the Composition Root of the application, where the main architectural components are created and connected.

## 6. Summary

The application architecture combines the MVC architectural pattern with established object-oriented design principles.

By separating responsibilities, defining interfaces, encapsulating internal state and injecting dependencies, the design aims to achieve:

- Maintainability
- Modularity
- Testability
- Flexibility
- Loose coupling

The architecture provides a structured foundation for the future implementation of the text editor using Java Swing.