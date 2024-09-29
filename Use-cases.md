# Use cases
## Use Case UC1 ~ Define BPMN Elements Using Human-Readable Language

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
* The user is logged into the system.
* The user is on the "Create New Process Diagram" page.
* The user is familiar with the syntax of the predefined human-readable language.

### Postconditions:
* The user's BPMN process definition is saved in the system and ready for parsing.
* The system acknowledges receipt of the input.

### Flows of Events for Main Success Scenario:
1. The user navigates to the "Create New Process Diagram" page.
2. The system displays an input interface for the human-readable language.
3. The user enters the process definition using the predefined human-readable language, including BPMN elements such as:
   * Start Events to represent the beginning of processes.
   * Tasks as individual units of work.
   * Gateways like Exclusive, Parallel, and Inclusive Gateways for controlling the flow.
   * End Events to signify the completion of processes.
4. The user clicks the "Submit" button to save the process definition.
5. The system validates that the input field is not empty.
6. The system confirms that the input has been successfully saved and is ready for parsing.
7. A confirmation message is displayed to the user.

### Alternative Flows:
3a. The user selects a predefined template to assist in writing the process definition.
   * The system populates the input area with the template content.
   * The user modifies the template as needed and proceeds to step 3.
   
3b. The user requests help with the syntax.
   * The user clicks on the "Help" or "Syntax Guide" link.
   * The system displays a guide or documentation on how to use the human-readable language.
   * The user returns to the input interface and proceeds to step 2.

### Exceptional Flows:
3c. The user submits an empty or incomplete process definition.
   * The system displays an error message indicating that the input cannot be empty and prompts the user to enter the process definition.
   * The user revises the input and returns to step 3.

3d. The user enters invalid syntax in the process definition.
   * The system performs a preliminary validation and highlights syntax errors.
   * An error message explains the nature of the syntax errors.
   * The user corrects the errors and returns to step 3.

## Use Case UC2 ~ Parse Input and Generate BPMN Diagram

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
2. The system parses the input, converting the human-readable language into BPMN elements such as:
   * Start Events
   * Tasks
   * Gateways (Exclusive, Parallel, Inclusive)
   * Intermediate Events
   * End Events
3. The system validates the syntax and semantics of the parsed elements.
   * Checks for proper sequencing and connections between BPMN elements.
4. The parsing is successful without any errors.
5. The system proceeds to generate the BPMN diagram.
6. The system generates the BPMN diagram based on the parsed elements.
7. The system displays the generated BPMN diagram to the user.
8. The user can view, edit, or export the diagram.

### Alternative Flows:
3a. Minor syntax warnings are detected during parsing.
   * The system completes parsing but highlights warnings in the diagram.
   * The user is informed of the warnings and can choose to proceed or edit the input.

### Exceptional Flows:
3b. Critical syntax errors are detected during parsing.
   * The system stops the parsing process.
   * An error message is displayed to the user, indicating the location and nature of the errors.
   * The user is prompted to correct the errors.
   * The user corrects the input and resubmits, returning to step 1.

5a. The BPMN diagram cannot be generated due to unresolved semantic issues.
   * The system informs the user of the specific issues.
   * Suggestions for resolving the issues are provided.
   * The user edits the process definition and resubmits, returning to step 1.

