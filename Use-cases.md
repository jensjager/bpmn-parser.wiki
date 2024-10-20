# USE CASES
# Use Case UC1 ~ Define BPMN Elements Using Human-Readable Language

### Related Requirements:
* As a user, I want to define BPMN elements using a predefined human-readable language so that I can easily create process diagrams.
* As a user, I want to define Start Events, End Events, Tasks, Gateways, and other BPMN elements in my input language.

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
* The user has access to the documentation or guidelines that describe how to use the DSL to define BPMN elements (e.g., how to define start events, tasks, gateways, and end events in the DSL).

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

## Related Requirements:
* As a user, I want the system to parse my human-readable input into BPMN elements accurately.
* As a user, I want the system to generate BPMN diagrams based on my parsed input.
* As a user, I want the system to provide meaningful error messages and feedback for incorrect inputs.

## Initiating Actor:
* System

## Actor's Goal:
* To parse the user's human-readable input and generate an accurate BPMN diagram.

## Participating Actors:
* User

## Value:
* The system parses the human-readable input into BPMN elements and generates a BPMN diagram based on the parsed input.

## Preconditions:
* The user has submitted a process definition using the predefined human-readable language.
* The process definition is saved and ready for parsing.

## Postconditions:
* A BPMN diagram is generated and displayed to the user.
* Any errors found during parsing are communicated to the user with meaningful feedback.

## Flows of Events for Main Success Scenario:
1. The system retrieves the user's submitted process definition.
2. The system, through parsing of the DSL input, identifies all BPMN elements (e.g., tasks, events, gateways) defined by the user.
3. The system processes the sequence flows and relationships between BPMN elements (e.g., Task → Gateway, Gateway → EndEvent).
4. The system validates the syntax and semantics of the parsed elements:
   * Checks for proper sequencing and connections between BPMN elements.
5. If validation succeeds, the system generates an intermediate BPMN structure, which includes:
   * The identified BPMN elements (with their attributes such as IDs, labels, types).
   * The sequence and conditional flows connecting these elements.
   * Additional properties or custom attributes if provided (like pools, lanes, or data objects).
6. The system organizes the structure into a formal BPMN hierarchy.
7. The system stores the intermediate BPMN representation for further actions, such as generating layout annotations or converting to BPMN XML.
8. The system provides a confirmation message to the user, stating that the intermediate BPMN structure has been successfully generated and stored.
   * Example message: "Intermediate BPMN structure successfully generated and saved."

## Alternative Flows:
**3a.** Minor syntax warnings are detected during parsing.
   * The system completes parsing but highlights warnings in the diagram.
   * The user is informed of the warnings and can choose to proceed or edit the input.

## Exceptional Flows:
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
