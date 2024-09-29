# Must-haves

1. **Process BPMN Diagram Input within 100ms for Diagrams with up to 100 Nodes**
   - *The parser must process a BPMN diagram text input and generate a valid BPMN representation within 100ms for diagrams with up to 100 nodes.*
   - Issue: [#24](https://github.com/jensjager/bpmn-parser/issues/24)

2. **Implement Parser as a No-Std Rust Crate and Compile to WebAssembly**
   - *The parser shall be implemented as a “no_std” Rust crate and shall compile to WebAssembly (WASM), running correctly in a web browser.*
   - Issue: [#26](https://github.com/jensjager/bpmn-parser/issues/26)

3. **Handle Diagrams with up to 1000 Nodes with Minimal Performance Degradation**
   - *The language and parser should handle diagrams with up to 1000 nodes without significant degradation in performance (no more than a 10% increase in processing time per 100 additional nodes).*
   - Issue: [#25](https://github.com/jensjager/bpmn-parser/issues/25)

4. **Memory Usage Under 10MB for Diagrams with up to 100 Nodes**
   - *The parser must use no more than 10MB of memory when processing a BPMN diagram with up to 100 nodes. Memory usage should increase linearly with diagram size, ensuring scalability.*
   - Issue: [#28](https://github.com/jensjager/bpmn-parser/issues/28)

5. **Provide Detailed Error Messages for Incorrect Input**
   - *The parser must provide detailed error messages, including the line and column where the error occurred.*
   - Issue: [#29](https://github.com/jensjager/bpmn-parser/issues/29)

6. **Handle Invalid or Malicious Input Without Crashing**
   - *The parser shall handle invalid or malicious input without crashing or exhibiting undefined behavior. It should successfully pass at least 99% of fuzz testing cases.*
   - Issue: [#31](https://github.com/jensjager/bpmn-parser/issues/31)

# Should-haves

1. **Ensure Compatibility with BPMN 2.0 and External Tools**
   - *The language must be compatible with existing BPMN 2.0 specifications and able to integrate with external layout engines and diagram visualization tools, ensuring seamless transition from text-based to visual BPMN representations.*
   - Issue: [#32](https://github.com/jensjager/bpmn-parser/issues/32)


