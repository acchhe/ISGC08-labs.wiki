Sequence Diagrams – Design

Purpose

The design sequence diagrams describe the interactions between the objects within the Model-View-Controller (MVC) architecture.

The diagrams illustrate how the responsibilities identified during the analysis phase are distributed between the architectural components.

They focus primarily on successful execution scenarios, with a separate diagram describing the handling of unsaved changes.

1. Open Existing File

Description

The User selects the Open option in the graphical user interface.

EditorView forwards the request to EditorController, which requests a file path through the View interface.

EditorModel coordinates the file operation through TextFile and updates the Document with the retrieved text content. The Document is then marked as saved.

EditorController retrieves the text content from the Model and instructs the View to display it.

Diagram



2. Save File

Description

The User selects the Save option.

EditorController checks whether the current Document has an associated TextFile.

When an associated file exists, EditorModel retrieves the text content from Document and delegates the file operation to TextFile.

After a successful save operation, the Document is marked as saved.

Diagram



3. Save File As

Description

The User selects the Save As option.

EditorController requests a new file path through the View interface.

EditorModel retrieves the current text content from Document and delegates the save operation to TextFile using the selected file path.

After a successful save operation, the Document is marked as saved.

Diagram



4. Edit Text

Description

The User modifies the text content in the graphical user interface.

EditorView notifies EditorController about the modification.

EditorController retrieves the updated text content from the View and forwards it to the Model.

EditorModel delegates the update operation to Document, which manages the text content and modification state.

Diagram



5. New File

Description

The User selects the New option.

EditorController requests the creation of a new Document through the Model interface.

EditorModel creates a new Document and removes the association with the previous TextFile.

EditorController retrieves the empty text content from the Model and instructs the View to display it.

Diagram



6. Exit Application

Description

The User selects the Exit option.

EditorController checks whether the current Document contains unsaved changes through the Model interface.

When no unsaved changes exist, EditorController instructs the View to close the application window.

Diagram



7. Handle Unsaved Changes

Description

EditorController checks the modification state of the current Document through the Model interface.

When unsaved changes exist, EditorController requests the View to display a confirmation dialog.

The User is presented with three alternatives:

Save the changes.

Continue without saving the changes.

Cancel the current operation.

The sequence diagram uses an alternative combined fragment to represent the different decisions based on the User's selection.

Diagram



Summary

The design sequence diagrams illustrate how the Model, View and Controller collaborate to perform the main application operations.

The diagrams demonstrate the distribution of responsibilities, communication through defined interfaces and coordination of document and file operations.

Together with the design class diagram, they provide a foundation for the future implementation of the text editor.

Related Documentation

[Sequence Diagrams – Analysis](https://github.com/acchhe/ISGC08-labs/wiki/Lab-1-Sequence-Diagrams-Analysis)

[Class Diagram – Design](https://github.com/acchhe/ISGC08-labs/wiki/Lab-1-Class-Diagram-Design)

[MVC Architecture](https://github.com/acchhe/ISGC08-labs/wiki/Lab-1-MVC-Architecture)
<img width="712" height="603" alt="Edit Text – Design drawio" src="https://github.com/user-attachments/assets/ff45ae9b-842a-42c5-bfbc-e2f2785f7754" />
<img width="742" height="603" alt="Exit Application – Design drawio" src="https://github.com/user-attachments/assets/1bb9c71c-6208-4345-b42f-3fc2f04e6f06" />
<img width="992" height="617" alt="Handle Unsaved Changes – Design drawio" src="https://github.com/user-attachments/assets/5cb7ee59-cb68-465e-86d8-fbb4a174d581" />
<img width="759" height="603" alt="New File – Design drawio" src="https://github.com/user-attachments/assets/c95c4b0d-75df-470e-a9d2-fd11870223b7" />
<img width="882" height="603" alt="Open Existing File – Design drawio" src="https://github.com/user-attachments/assets/cdd66e90-e589-4ed1-a408-9420f83b99b0" />
<img width="882" height="603" alt="save file - design drawio" src="https://github.com/user-attachments/assets/995d833b-a6a2-4b61-a78f-6ac5c195e982" />
<img width="882" height="603" alt="Save File As – Design drawio" src="https://github.com/user-attachments/assets/e4887f1a-94da-4e29-a4e9-f1383949b782" />
