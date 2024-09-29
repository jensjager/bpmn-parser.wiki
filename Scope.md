## Iteration 1: Requirements Engineering and DSL Design (2 weeks, total hours estimate: 9999h)

### Goal:
The goal of this iteration is to gather and refine all necessary functional and non-functional requirements and create the Domain-Specific Language (DSL) for BPMN semantics.

### Activities:
1. **Requirement Elicitation**:
   - Conduct meetings and discussions with the client to gather both functional and non-functional requirements for BPMN DSL. 
     - Issues: [Issue 12](https://github.com/jensjager/bpmn-parser/issues/12), [Issue 11](https://github.com/jensjager/bpmn-parser/issues/11), [Issue 9](https://github.com/jensjager/bpmn-parser/issues/9).
   - Review existing solutions and documentation.
     - Issues: [Issue 32](https://github.com/jensjager/bpmn-parser/issues/32).

2. **Documenting Functional Requirements**:
   - Document functional requirements as user stories, which include creating, managing, and representing BPMN elements in a human-readable format (start/end events, tasks, gateways, etc.).
     - Issues: [Issue 26](https://github.com/jensjager/bpmn-parser/issues/26), [Issue 15](https://github.com/jensjager/bpmn-parser/issues/15), [Issue 17](https://github.com/jensjager/bpmn-parser/issues/17).
   - Group these requirements under the general feature of BPMN diagram management.
     - Issues: [Issues 27](https://github.com/jensjager/bpmn-parser/issues/27)

3. **Non-Functional Requirements**:
   - Document performance, scalability, and error-handling requirements.
   - Define memory, processing time, and output format requirements for handling diagrams with large node counts.

4. **DSL Design**:
   - Define the syntax and semantics for representing BPMN elements in a text-based DSL.elements).
   - Ensure the DSL is human-readable and captures all the necessary BPMN elements for the upcoming parser implementation.
5. **Scope and Prioritization**:
   - Prioritize the functional requirements based on importance and technical feasibility.
   - Finalize the scope of features to be implemented in iterations 2, 3, and 4.

### Deliverables:
- Functional requirements document (user stories and detailed use cases).
- Non-functional requirements document.
- DSL syntax and specification.
- Scope and prioritization document.
