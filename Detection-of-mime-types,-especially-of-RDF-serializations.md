**Task Definition**

Previously the detection of mime-types was based on the file extension. But, the current task is to detect the mime-types based on the file content. Given a set of files with different RDF serialization formats and unknown mime-types of their respective files, the task is to detect their Mime-types by parsing through the file content.

**The Approach**

The RDF serialization types which have been considered are RDF/XML, Turtle, N-Triples, JSON-LD, RDF/JSON. As observed each of the RDF serialization formats have a syntactical difference between each other. This is the basic idea for detecting the mime-types. Finite state automata has been introduced to make the approach more efficient.

**Finite State Automata**

Finite state Automata is simply a state machine which can have only one initial state but can have multiple final states, transitions, and transition rules. The FSA can change from one state to another in response to some external inputs.

Any FSA has 5 tuples : 
    
    1. Initial state.
    2. Set of states.
    3. A set of input symbols.
    4. Transition function.
    5. Final state.
![rdfxml_finitestate_automata](https://user-images.githubusercontent.com/38499532/51035657-f9bc4680-15aa-11e9-9cc9-11103ef80a14.PNG)
