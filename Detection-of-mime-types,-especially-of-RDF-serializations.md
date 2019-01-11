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

**Work Flow**

The flow begins with building a finite state machine. Finite State Machine Factory is responsible for building independent respective automata's. The first finite state machine built is for RDF serialization type RDF/XML. RDF/XML automata has 6 states. First 5 states have 2 Boolean variables called isFinal and isError which are set to false. The sixth state which is one of the final state has the same Boolean variables but isFinal is set to true and isError is set to false. The error state has both the values set to true.

![rdfxml_finitestate_automata](https://user-images.githubusercontent.com/38499532/51035657-f9bc4680-15aa-11e9-9cc9-11103ef80a14.PNG)

Next step is to set the rules for transitions which is done by RtTransition function. In the same way, the further automata’s are built with their respective number of states and the set of transition rules. So, the transitions contain the initial/present state and its respective transition rule. Transitions also contain the next state which will be transitioned to if the rule satisfies and 2 Boolean variables set to false.

The first character from the file is read to string c. Then transit method is responsible to perform the finite state automata logic. The Stream() function is used to get the functional programming to the code. It contains a source which is followed by a set of intermediate states and then the terminal operations. It is used to reduce the number of values based on the Lambda expression and it puts the rules in form of a stream. The intermediate-state filter has a Lambda expression                        t  t.isPossible(C) where t is the transition rule and c is the character read from the file. The isPossible method compares the rule with the character and returns true if it matches or else false. The rule for which the isPossible function returns true, its respective state does a transition that is basically the mapping of transition and state which is done by map() function. Findany() function is used to return an element that satisfies the condition in the same way Findany() returns the transition which is true or if the matching fails then the flow will go to get() function. Next file is passed along with the expected mime type and then it's respective automata is built by Finite State Machine Factory.
