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
4. The user clicks the "Submit" button to save the process definition through the system.
5. The system validates the input:
      * The system validates that the input is not empty.
      * The system validates the formatting and syntax of the input according to the predefined DSL rules.
      * The system checks that the BPMN process follows BPMN rules and verifies that the elements are correctly connected and structured to form a valid process.
6. If validation succeeds, the system stores the process definition and proceeds with further actions, such as generating the BPMN diagram (covered in UC2).
7. The system displays a confirmation message to the user.

### Alternative Flows:
3a. The user selects a predefined template to assist in writing the process definition.
   * The system populates the input area with the template content.
   * The user modifies the template as needed and proceeds to step 3.
   
3b. The user requests help with the syntax.
   * The user clicks on the "Help" or "Syntax Guide" link.
   * The system displays a guide or documentation on how to use the human-readable language.
   * The user returns to the input interface and proceeds to step 2.

5b. If the system encounters an unexpected error (e.g., server or internal error), an error message is displayed, and the process definition is not saved.


### Exceptional Flows:
3c. The user submits an empty or incomplete process definition.
   * The system displays an error message indicating that the input cannot be empty and prompts the user to enter the process definition.
   * The user revises the input and returns to step 3.

3d. The user enters invalid syntax in the process definition.
   * The system performs a preliminary validation and highlights syntax errors.
   * An error message explains the nature of the syntax errors.
   * The user corrects the errors and returns to step 3.

5b. If the system encounters an unexpected error (e.g., server or internal error), an error message is displayed, and the process definition is not saved.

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

# Use Case UC3 ~ Layout BPMN Elements

### Related Requirements:
* As a system, I want to assign X-Y coordinates to each BPMN element so that the diagram layout is clear and comprehensible.
* As a system, I want to minimize crossing lines between elements in the diagram to improve diagram readability.

### Initiating Actor:
* System

### Actor's Goal:
* To layout the parsed BPMN elements and assign X-Y coordinates for diagram generation.

### Participating Actors:
* User (indirect)

### Value:
* The system generates a clear and organized diagram by positioning the BPMN elements.

### Preconditions:
* The BPMN elements are parsed and organized into an intermediate BPMN structure.

### Postconditions:
* The system generates a clear layout with X-Y coordinates assigned to each element.
* The diagram is stored and ready for export or display.

### Flows of Events for Main Success Scenario:
1. The system retrieves the intermediate BPMN representation.
2. The system assigns X-Y coordinates to BPMN elements based on the hierarchy and relationships.
3. The system performs back-edge elimination to ensure correct flow direction.
4. The system minimizes crossing lines between elements for better readability.
5. The system assigns coordinates to edge-bend points to control flow connectors between elements.
6. The system stores the layout with X-Y coordinates.
7. The system informs the user that the layout is completed and saved.

### Alternative Flows:
**3a.** Minor layout issues are detected (e.g., slight overlaps).
   * The system generates the layout but provides a warning that minor adjustments may be needed.
   * The user can choose to manually adjust the layout or proceed.

### Exceptional Flows:
**3b.** Significant layout issues (e.g., major overlaps or ambiguous flows).
   * The system stops the layout process.
   * An error message informs the user of the layout issue.
   * The user is prompted to adjust the BPMN process definition and resubmit.

---

# Use Case UC4 ~ Export BPMN Diagram

### Related Requirements:
* As a user, I want to export the BPMN diagram to a visual format like SVG.
* As a system, I want to ensure that the BPMN XML conforms to official BPMN 2.0 standards.

### Initiating Actor:
* User

### Actor's Goal:
* To export the BPMN diagram in a standard format for further use or visualization.

### Participating Actors:
* System

### Value:
* The user can export the BPMN diagram in a format suitable for visualizing or importing into other BPMN tools.

### Preconditions:
* The BPMN diagram has been generated and laid out with coordinates.

### Postconditions:
* The system generates BPMN XML and exports the diagram to a visual format like SVG or another format.

### Flows of Events for Main Success Scenario:
1. The user selects the option to export the BPMN diagram.
2. The system converts the intermediate BPMN representation into BPMN XML.
3. The system ensures that the generated BPMN XML conforms to BPMN 2.0 standards.
4. The system converts the BPMN XML into a visual format such as SVG.
5. The system exports the diagram and provides a download link to the user.

### Alternative Flows:
**3a.** Minor compatibility issues with BPMN 2.0 standards.
   * The system generates the BPMN XML but informs the user that some elements may not be fully compliant.
   * The user can proceed with the export or edit the diagram.

### Exceptional Flows:
**3b.** Critical BPMN 2.0 compliance issues.
   * The system stops the export process and informs the user of the issue.
   * The user is prompted to correct the BPMN process and resubmit.
