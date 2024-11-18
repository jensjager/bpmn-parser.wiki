# Use Case UC1 ~ Define BPMN Elements Using Human-Readable Language

### Related Requirements:
* As a user, I want to define BPMN elements using a predefined human-readable language so that I can easily create process diagrams.
* As a user, I want to define Start Events, End Events, Tasks, Gateways, Pools, Lanes, Data Objects, and other BPMN elements in my input language.
* As a user, I want to define optional attributes such as descriptions, timeouts, and error handlers.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to define BPMN process elements using a predefined human-readable language to create process diagrams effortlessly.

### Participating Actors:
* None

### Value:
* I want to define BPMN elements using a predefined human-readable language so that I can easily create process diagrams.

### Preconditions:
The user has access to the predefined DSL format, meaning:

* The user knows the syntax rules and structure of the DSL.
* The user has access to the documentation or guidelines that describe how to use the DSL to define BPMN elements (e.g., how to define start events, tasks, gateways, pools, lanes, data objects, and end events in the DSL).
* The user understands how to define optional attributes such as descriptions, conditions, or timeouts.

### Postconditions:
* The user's BPMN process definition is saved in the system and ready for parsing.
* The system acknowledges receipt of the input.

### Flows of Events for Main Success Scenario:
1. The user is on the "Create New Process Diagram" page.
2. The system displays an editor where the user can write the BPMN process using the predefined DSL syntax.
3. The user enters the BPMN process definition in the editor using the human-readable DSL.
4. The user includes any basic attributes (e.g., IDs, descriptions) as needed.
5. [Extension Point: The user needs to represent roles or participants in the process; see UC2 - Manage Pools and Lanes in BPMN Definitions.]
6. [Extension Point: The user needs to represent data flow and storage; see UC3 - Handle Data Objects and Data Stores.]
7. [Extension Point: The user needs to add advanced event types; see UC4 - Add Support for Additional BPMN Events.]
8. [Extension Point: The user needs to model complex flows; see UC5 - Manage Complex BPMN Flows.]
9. The user clicks the "Submit" button to save the process definition through the system.
10. The system validates the input:
    * The system validates that the input is not empty.
    * The system validates the formatting and syntax of the input according to the predefined DSL rules.
    * The system checks that the BPMN process follows BPMN rules and verifies that the elements are correctly connected and structured to form a valid process.
11. If validation succeeds, the system stores the process definition and proceeds with further actions, such as generating the BPMN diagram (covered in UC2).
12. The system displays a confirmation message to the user.

### Alternative Flows:
* **3a.** The user selects a predefined template to assist in writing the process definition.
  * The system populates the input area with the template content.
  * The user modifies the template as needed and proceeds to step 3.

* **3b.** The user requests help with the syntax.
  * The user clicks on the "Help" or "Syntax Guide" link.
  * The system displays a guide or documentation on how to use the human-readable language.
  * The user returns to the input interface and proceeds to step 2.

### Exceptional Flows:
* **10a.** The user submits an empty or incomplete process definition.
  * The system displays an error message indicating that the input cannot be empty and prompts the user to enter the process definition.
  * The user revises the input and returns to step 3.

* **10b.** The user enters invalid syntax in the process definition.
  * The system performs a preliminary validation and highlights syntax errors.
  * An error message explains the nature of the syntax errors.
  * The user corrects the errors and returns to step 3.

* **10c.** If the system encounters an unexpected error (e.g., server or internal error), an error message is displayed, and the process definition is not saved.

---

# Use Case UC2 ~ Generate BPMN Diagram

### Related Requirements:
* As a user, I want the system to parse my human-readable input into BPMN elements accurately.
* As a user, I want the system to generate BPMN diagrams based on my parsed input.
* As a user, I want the system to provide meaningful error messages and feedback for incorrect inputs.

### Initiating Actor:
* System

### Actor's Goal:
* To parse the user's human-readable input and generate an accurate BPMN diagram.

### Participating Actors:
* User

### Value:
* The system parses the human-readable input into BPMN elements and generates a BPMN diagram based on the parsed input.

### Preconditions:
* The user has submitted a process definition using the predefined human-readable language.
* The process definition is saved and ready for parsing.

### Postconditions:
* A BPMN diagram is generated and displayed to the user.
* Any errors found during parsing are communicated to the user with meaningful feedback.

### Flows of Events for Main Success Scenario:
1. The system retrieves the user's submitted process definition.
2. The system, through parsing of the DSL input, identifies all BPMN elements (e.g., tasks, events, gateways, pools, lanes, data objects) defined by the user.
3. The system processes the sequence flows and relationships between BPMN elements (e.g., Task → Gateway, Gateway → EndEvent).
4. The system validates the syntax and semantics of the parsed elements:
   * Checks for proper sequencing and connections between BPMN elements.
   * Checks optional attributes like conditions, descriptions, or error handlers.
5. If validation succeeds, the system generates an intermediate BPMN structure, which includes:
   * The identified BPMN elements (with their attributes such as IDs, labels, types).
   * The sequence and conditional flows connecting these elements.
   * Additional properties or custom attributes if provided (like pools, lanes, or data objects).
6. The system organizes the structure into a formal BPMN hierarchy.
7. The system stores the intermediate BPMN representation for further actions, such as generating layout annotations or converting to BPMN XML.
8. The system provides a confirmation message to the user, stating that the intermediate BPMN structure has been successfully generated and stored.
   * Example message: "Intermediate BPMN structure successfully generated and saved."

### Alternative Flows:
**3a.** Minor syntax warnings are detected during parsing.
   * The system completes parsing but highlights warnings in the diagram.
   * The user is informed of the warnings and can choose to proceed or edit the input.

### Exceptional Flows:
**3b.** Critical syntax errors are detected during parsing.
   * The system stops the parsing process.
   * An error message is displayed to the user, indicating the location and nature of the errors.
   * The user is prompted to correct the errors.
   * The user corrects the input and resubmits, returning to step 1.

**5a.** The BPMN diagram cannot be generated due to unresolved semantic issues.
   * The system informs the user of the specific issues.
   * Suggestions for resolving the issues are provided.
   * The user edits the process definition and resubmits, returning to step 1.

---

# Use Case UC3 ~ Manage Pools and Lanes in BPMN Definitions

### Extension of:
* UC1 - Define BPMN Elements Using Human-Readable Language

### Related Requirements:
* As a user, I want to define Pools and Lanes to represent different participants and roles within the process model.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to represent roles or participants in the process by defining Pools and Lanes.

### Participating Actors:
* None

### Value:
* Allows modeling of processes involving multiple participants or organizational units.

### Preconditions:
The user is in the process of defining BPMN elements (from UC1):

* The user has opened the BPMN definition interface.
* The user is familiar with defining BPMN elements using the DSL.

### Postconditions:
* Pools and Lanes are added to the BPMN process definition.
* The process definition includes participant and role information.

### Flows of Events for Main Success Scenario:
1. The user decides to include Pools and Lanes in the BPMN definition.
2. The user defines Pools using the DSL syntax, assigning names and descriptions.
3. The user defines Lanes within Pools, specifying roles or departments.
4. The user assigns BPMN elements (Tasks, Events) to specific Lanes.
5. The user includes any necessary attributes for Pools and Lanes.
6. The user continues with the BPMN process definition.
7. The user submits the BPMN process definition.
8. The system validates the input:
   * The system validates that the Pools and Lanes are correctly defined according to the DSL syntax.
   * The system checks that BPMN elements are properly assigned to existing Lanes.
   * The system ensures that there are no conflicts or overlaps between Lanes.
9. If validation succeeds, the system incorporates Pools and Lanes into the process definition.
10. The system proceeds with further actions, such as generating the BPMN diagram (covered in UC2).
11. The system displays a confirmation message to the user.

### Alternative Flows:
* **4a.** The user assigns an element to a non-existent Lane.
  * The system displays an error indicating that the Lane does not exist.
  * The user corrects the Lane assignment or creates the missing Lane.
  * The user returns to step 4.

### Exceptional Flows:
* **8a.** Overlapping Lanes are detected.
  * The system warns the user about overlapping Lanes.
  * The user adjusts the Lane definitions to resolve overlaps.
  * The user returns to step 3.

* **8b.** Syntax errors in Pools and Lanes definitions.
  * The system highlights syntax errors and provides explanatory messages.
  * The user corrects the errors and returns to step 2.

---

# Use Case UC4 ~ Handle Data Objects and Data Stores

### Extension of:
* UC1 - Define BPMN Elements Using Human-Readable Language

### Related Requirements:
* As a user, I want to define Data Objects and Data Stores to represent data flow and storage within the BPMN model.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to represent data flow and storage in the process model.

### Participating Actors:
* None

### Value:
* Enables modeling of how data is used and stored throughout the process.

### Preconditions:
The user is in the process of defining BPMN elements (from UC1):

* The user has opened the BPMN definition interface.
* The user is familiar with defining BPMN elements using the DSL.

### Postconditions:
* Data Objects and Data Stores are added to the BPMN process definition.
* The process definition includes data flow and storage information.

### Flows of Events for Main Success Scenario:
1. The user decides to include Data Objects and Data Stores in the BPMN definition.
2. The user defines Data Objects using the DSL, specifying names, types, and any relevant attributes.
3. The user defines Data Stores if persistent storage is required, specifying necessary details.
4. The user associates Data Objects with BPMN elements (e.g., Tasks that read or write data).
5. The user includes any necessary attributes for Data Objects and Data Stores.
6. The user continues with the BPMN process definition.
7. The user submits the BPMN process definition.
8. The system validates the input:
   * The system validates that Data Objects and Data Stores are correctly defined according to the DSL syntax.
   * The system checks that Data Objects are properly associated with BPMN elements.
   * The system ensures that all data flows are valid and consistent.
9. If validation succeeds, the system incorporates Data Objects and Data Stores into the process definition.
10. The system displays a confirmation message to the user.

### Alternative Flows:
* **2a.** The user defines a Data Object without specifying a type.
  * The system prompts the user to specify the data type.
  * The user adds the missing information and returns to step 2.

### Exceptional Flows:
* **8a.** Data Objects are associated with invalid BPMN elements.
  * The system displays an error message indicating invalid associations.
  * The user corrects the associations and returns to step 4.

* **8b.** Syntax errors in Data Objects or Data Stores definitions.
  * The system highlights syntax errors and provides explanatory messages.
  * The user corrects the errors and returns to step 2.

---

# Use Case UC5 ~ Add Support for Additional BPMN Events

### Extension of:
* UC1 - Define BPMN Elements Using Human-Readable Language

### Related Requirements:
* As a user, I want to add advanced event types like Timer, Signal, and Error Events for modeling more complex workflows.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to incorporate advanced BPMN event types into the process definition.

### Participating Actors:
* None

### Value:
* Allows modeling of complex scenarios involving time constraints, signals, and error handling.

### Preconditions:
The user is in the process of defining BPMN elements (from UC1):

* The user has opened the BPMN definition interface.
* The user is familiar with defining BPMN elements using the DSL.

### Postconditions:
* Advanced BPMN events are added to the process definition.
* The process definition includes complex event handling.

### Flows of Events for Main Success Scenario:
1. The user decides to include advanced BPMN events in the process definition.
2. The user defines Timer Events, specifying timing conditions and any necessary attributes.
3. The user defines Signal Events, specifying signals to be caught or thrown.
4. The user defines Error Events, specifying error handling mechanisms and associated actions.
5. The user includes these events appropriately in the process flow.
6. The user continues with the BPMN process definition.
7. The user submits the BPMN process definition.
8. The system validates the input:
   * The system validates that advanced events are correctly defined according to the DSL syntax.
   * The system checks that events are placed correctly in the process flow.
   * The system ensures that all event attributes and conditions are valid.
9. If validation succeeds, the system incorporates the advanced events into the process definition.
10. The system displays a confirmation message to the user.

### Alternative Flows:
* **2a.** The user defines a Timer Event without a timing condition.
  * The system prompts the user to specify the timing condition.
  * The user provides the required information and returns to step 2.

### Exceptional Flows:
* **8a.** An Error Event is not connected to any boundary or flow.
  * The system displays an error indicating improper placement of the Error Event.
  * The user adjusts the placement and returns to step 5.

* **8b.** Syntax errors in advanced events definitions.
  * The system highlights syntax errors and provides explanatory messages.
  * The user corrects the errors and returns to step 2.

---

# Use Case UC6 ~ Manage Complex BPMN Flows

### Extension of:
* UC1 - Define BPMN Elements Using Human-Readable Language

### Related Requirements:
* As a user, I want to model complex flow structures, including subprocesses and parallel tasks, for more sophisticated process modeling.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to create complex BPMN flows involving subprocesses and parallel execution.

### Participating Actors:
* None

### Value:
* Enables detailed modeling of complex business processes.

### Preconditions:
The user is in the process of defining BPMN elements (from UC1):

* The user has opened the BPMN definition interface.
* The user is familiar with defining BPMN elements using the DSL.

### Postconditions:
* Complex flow elements are added to the process definition.
* The process definition includes subprocesses and parallel flows.

### Flows of Events for Main Success Scenario:
1. The user decides to include complex flow structures in the BPMN definition.
2. The user defines subprocesses using the DSL, detailing their internal flows and boundaries.
3. The user defines parallel tasks using gateways (e.g., Parallel Gateway) and specifies synchronization points.
4. The user integrates subprocesses and parallel tasks with the main process flow.
5. The user includes any necessary attributes and conditions for complex flows.
6. The user continues with the BPMN process definition.
7. The user submits the BPMN process definition.
8. The system validates the input:
   * The system validates that subprocesses and parallel flows are correctly defined according to the DSL syntax.
   * The system checks for proper use of gateways and synchronization points.
   * The system ensures that flows are correctly sequenced and there are no deadlocks or infinite loops.
9. If validation succeeds, the system incorporates the complex flows into the process definition.
10. The system displays a confirmation message to the user.

### Alternative Flows:
* **2a.** The user defines a subprocess without an end event.
  * The system warns the user about the missing end event.
  * The user adds the necessary end event and returns to step 2.

### Exceptional Flows:
* **8a.** Deadlocks are detected in parallel flows.
  * The system alerts the user to the potential deadlock and provides details.
  * The user revises the flow to resolve the issue and returns to step 3.

* **8b.** Syntax errors in complex flow definitions.
  * The system highlights syntax errors and provides explanatory messages.
  * The user corrects the errors and returns to step 2.

---

# Use Case UC7 ~ Export BPMN Diagram in Visual Format

### Related Requirements:
* As a user, I want to export the BPMN diagram to a visual format such as SVG, allowing me to view or share the diagram without specialized tools.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to obtain a visual representation of the BPMN diagram for viewing or sharing.

### Participating Actors:
* System

### Value:
* Facilitates easy sharing and presentation of the process diagram.

### Preconditions:
* The BPMN diagram has been generated and laid out with coordinates.
* The process definition has been validated and processed successfully.

### Postconditions:
* The user receives the BPMN diagram in the selected visual format.
* The system ensures the exported diagram accurately reflects the process definition.

### Flows of Events for Main Success Scenario:
1. The user selects the option to export the BPMN diagram in a visual format.
2. The system presents available export formats (e.g., SVG, PNG).
3. The user chooses the desired format.
4. The system generates the visual representation of the BPMN diagram in the selected format.
5. The system validates the exported file to ensure it accurately reflects the diagram.
6. If validation succeeds, the system provides the file for the user to download or view.
7. The user downloads or views the exported diagram.

### Alternative Flows:
* **3a.** The user selects multiple formats.
  * The system generates the BPMN diagram in each selected format.
  * The user proceeds to step 5.

### Exceptional Flows:
* **5a.** The system encounters an error during file generation.
  * The system displays an error message indicating the issue.
  * The user may retry the export or contact support.

* **5b.** The exported diagram does not accurately reflect the process definition.
  * The system notifies the user of the inconsistency.
  * The user may revisit the process definition or contact support.

---

# Use Case UC8 ~ Edit BPMN Definitions

### Related Requirements:
* As a user, I want to be able to edit existing BPMN elements (tasks, events, gateways, etc.) in the DSL, so I can make adjustments or corrections to my process definition.
* As a user, I want to modify Pools, Lanes, conditions, and attributes of existing BPMN elements to improve or update my process without redoing it from scratch.

### Initiating Actor:
* User

### Actor's Goal:
* The user wants to update an existing BPMN process definition.

### Participating Actors:
* System

### Value:
* Enhances usability by allowing modifications to existing diagrams.

### Preconditions:
* A BPMN process definition exists in the system.
* The user has access rights to edit the process.
* The user is familiar with the DSL syntax.

### Postconditions:
* The BPMN process definition is updated with the user's changes.
* The system ensures the updated definition is valid.

### Flows of Events for Main Success Scenario:
1. The user opens an existing BPMN process definition for editing.
2. The system displays the current BPMN elements in the editor using the DSL syntax.
3. The user edits BPMN elements:
   * Modifies existing elements (Tasks, Events, Gateways).
   * Updates Pools, Lanes, Data Objects, and attributes as needed.
   * Adds or removes elements if necessary.
4. The user includes any additional attributes or conditions.
5. The user reviews the changes and submits the updated process definition.
6. The system validates the changes:
   * Checks for syntax correctness according to the DSL rules.
   * Ensures logical consistency in the process flow.
   * Validates that all elements are properly connected and the process is complete.
7. If validation succeeds, the system saves the updated process definition.
8. The system displays a confirmation message to the user.

### Alternative Flows:
* **3a.** The user decides to undo recent changes.
  * The system reverts to the last saved version.
  * The user continues editing or exits.

* **3b.** The user requests to view version history.
  * The system displays previous versions of the process definition.
  * The user may restore a previous version or continue editing.

### Exceptional Flows:
* **6a.** Validation fails due to syntax errors.
  * The system highlights errors and provides explanatory messages.
  * The user corrects the errors and returns to step 5.

* **6b.** Validation fails due to logical inconsistencies (e.g., disconnected elements, cycles).
  * The system provides details on the issues.
  * The user revises the process flow and returns to step 5.

* **6c.** The system encounters an unexpected error (e.g., server error).
  * An error message is displayed.
  * The user's changes are not saved.
  * The user may retry submission after some time.

